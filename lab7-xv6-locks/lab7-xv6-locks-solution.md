# Lab 7 Report

[English](./lab7-xv6-locks-solution.md) · [中文](./lab7-xv6-locks-solution-zh.md)

**Overview:** Redesign the memory allocator to reduce lock contention (per-CPU free lists with stealing for `kalloc`/`kfree`), and implement a writer-priority read-write spinlock in xv6.

**Difficulty:** `memory allocator` (hard) · `read-write lock` (moderate/hard)

Now we get to a classic core topic in operating systems: locks. This is where the really interesting, hardcore part begins.

## Memory Allocator (hard)

xv6's original memory allocator guards a single global free list (`kmem.freelist`) with one global lock. When multiple cores call `kalloc`/`kfree` concurrently, they all compete for that same lock, turning contention into a performance bottleneck that needs a redesign.

The idea is to split the single global list and lock into per-CPU free lists, each with its own lock. Cores operating on their own lists no longer block one another, letting allocation work genuinely spread across CPUs and run in parallel.

To implement this in `kernel/kalloc.c`, turn `kmem` from a single global struct into an array of size `NCPU` (the CPU count constant), and initialize each core's lock one by one:

```c
struct {
  struct spinlock lock;
  struct run *freelist;
} kmem[NCPU];

void
kinit()
{
  for(int i = 0; i < NCPU; i++) {
    char lockname[8];
    snprintf(lockname, sizeof(lockname), "kmem%d", i);
    initlock(&kmem[i].lock, lockname);
  }
  freerange(end, (void *)PHYSTOP);
}
```

Next, update `kfree` to work with the per-CPU array, returning freed pages to the current CPU's free list:

```c
void
kfree(void *pa)
{
  struct run *r;

  if(((uint64)pa % PGSIZE) != 0 || (char *)pa < end || (uint64)pa >= PHYSTOP)
    panic("kfree");

  // Fill with junk to catch dangling refs.
  memset(pa, 1, PGSIZE);

  r = (struct run *)pa;

  push_off();
  int id = cpuid();
  pop_off();

  acquire(&kmem[id].lock);
  r->next = kmem[id].freelist;
  kmem[id].freelist = r;
  release(&kmem[id].lock);
}
```

Note how the CPU ID is retrieved: `cpuid()` is only safe to call with interrupts disabled, so wrap it with `push_off()` and `pop_off()`:

```c
push_off();
int id = cpuid();
pop_off();
```

Now comes the tricky part of memory allocation: how to supply free pages across CPUs.

The solution is straightforward: do not partition memory ahead of time. Because `kinit` calls `freerange` only once on the boot core, all initial free pages end up on CPU 0's free list. This is intentional: the other cores start with empty lists and replenish them by stealing. Whenever an allocation request arrives, the caller looks up its CPU ID and checks its own free list first. If it is empty, it scans the other CPUs, finds the first one with free pages, and steals its entire free list (for simplicity, we steal the whole list at once rather than a single page).

> `kalloc`: if a CPU has no free pages of its own, steal some from a neighboring CPU.

```c
void *
kalloc(void)
{
  struct run *r;
  struct run *steal;

  push_off();
  int id = cpuid();
  pop_off();

  acquire(&kmem[id].lock);
  r = kmem[id].freelist;

  if(r) {
    kmem[id].freelist = r->next;
    release(&kmem[id].lock);
  } else {
    release(&kmem[id].lock);
    for(int i = 0; i < NCPU; i++) {
      if(i == id) {
        continue;
      }

      acquire(&kmem[i].lock);
      if(kmem[i].freelist) {
        steal = kmem[i].freelist;
        kmem[i].freelist = 0;
        release(&kmem[i].lock);

        acquire(&kmem[id].lock);
        kmem[id].freelist = steal;
        r = kmem[id].freelist;
        if(r) {
          kmem[id].freelist = r->next;
          release(&kmem[id].lock);
        }

        break;
      }
      release(&kmem[i].lock);
    }
  }

  if(r)
    memset((char *)r, 5, PGSIZE); // fill with junk
  return (void *)r;
}
```

As before, wrap `cpuid()` in `push_off()`/`pop_off()` when reading the current CPU ID:

```c
push_off();
int id = cpuid();
pop_off();
```

At any point during allocation, a core holds at most one `kmem` lock (never two at once), so there is no risk of deadlock.

That completes the `memory allocator` part. Following the lab instructions, run `kalloctest` and `usertests sbrkmuch` in xv6:

![2026-07-17 23.44.39](./2026-07-17%2023.44.39.png)

![2026-07-17 23.44.49](./2026-07-17%2023.44.49.png)

> **Note:** In the current `origin/lock` snapshot, `char lockname[8]` in `kinit()` is stack-allocated, leaving `lock.name` dangling after `kinit()` returns. Because `statslock()` then fails to match the `"kmem"` prefix, no `kmem*` entries appear under `--- lock kmem stats` and `tot= 0` is reported rather than actual `kmem` lock contention. If patching `origin/lock`, move the lock name into persistent/static storage (e.g., a `char name[8]` field in `kmem[i]`) and re-run `kalloctest`.

Finally, run `usertests` to make sure existing functionality wasn't broken:

![2026-07-17 23.46.41](./2026-07-17%2023.46.41.png)

## Read-Write Lock (moderate/hard)

Next, implement a read-write spinlock. The starter outer wrappers in `kernel/spinlock.c` (`read_acquire`, `read_release`, `write_acquire`, and `write_release`) already handle `push_off()`/`pop_off()`, so we implement `initrwlock` and the four core helper functions (`read_acquire_inner`, `read_release_inner`, `write_acquire_inner`, and `write_release_inner`) with three requirements:

- Multiple readers can hold the lock at the same time.
- Writers get exclusive access (no other readers or writers can hold the lock while a writer does).
- No writer starvation: once a writer is waiting, newly arriving readers must wait behind it instead of cutting ahead and starving it indefinitely.

First, in `kernel/spinlock.h`, add three fields to `struct rwspinlock`: the active reader count, whether a writer currently holds the lock, and the number of waiting writers:

```c
struct rwspinlock {
  // Replace this with your implementation.
  struct spinlock l;
  int readers;
  int writing;
  int waiting; // this means the waiting for write operation
};
```

Next, in `kernel/spinlock.c`, initialize `rwspinlock` by simply setting all three fields to 0:

```c
void
initrwlock(struct rwspinlock *rwlk)
{
  // Replace this with your implementation.
  initlock(&rwlk->l, "rwlk");
  rwlk->readers = 0;
  rwlk->writing = 0;
  rwlk->waiting = 0;
}
```

To acquire a read lock, wrap the check in a `while` loop. A reader can enter only when no writer is waiting and no writer is active. If so, increment `readers` and break out; otherwise, release the inner lock and keep waiting:

```c
static void
read_acquire_inner(struct rwspinlock *rwlk)
{
  while(true) {
    acquire(&rwlk->l);
    if(rwlk->waiting > 0 || rwlk->writing == 1) {
      release(&rwlk->l);
    } else {
      rwlk->readers++;
      release(&rwlk->l);
      break;
    }
  }
}
```

Releasing a read lock is simple: decrement `readers` while holding the underlying spinlock to keep the update atomic:

```c
static void
read_release_inner(struct rwspinlock *rwlk)
{
  acquire(&rwlk->l);
  rwlk->readers--;
  release(&rwlk->l);
}
```

Acquiring a write lock takes a bit more thought: a writer first needs to get in line to block incoming readers, then wait for existing readers to finish.

The key idea is that as soon as a writer arrives, it adds itself to the wait count (`waiting++`), immediately blocking newly arriving readers from cutting ahead. It then waits until no writer is active and no readers remain before actually taking the write lock:

```c
static void
write_acquire_inner(struct rwspinlock *rwlk)
{
  acquire(&rwlk->l);
  rwlk->waiting++;
  release(&rwlk->l);

  while(true) {
    acquire(&rwlk->l);
    if(rwlk->writing == 0 && rwlk->readers == 0) {
      rwlk->waiting--;
      rwlk->writing = 1;
      release(&rwlk->l);
      break;
    } else {
      release(&rwlk->l);
    }
  }
}
```

Separating `waiting++` from the write-readiness check is what prevents starvation: as soon as a writer announces itself, `waiting > 0` blocks any new readers from entering, even while that writer is still waiting for existing readers to finish.

To release a write lock, simply clear the `writing` flag back to `0`:

```c
static void
write_release_inner(struct rwspinlock *rwlk)
{
  acquire(&rwlk->l);
  rwlk->writing = 0;
  release(&rwlk->l);
}
```

Once that is in place, run `rwlktest` to verify the `rwspinlock` implementation. You should see output like this:

![2026-07-18 00.42.05](./2026-07-18%2000.42.05.png)

## Lab 7 Full Test

After completing all exercises, run the full Lab 7 grading suite to verify correctness:

```sh
./grade-lab-lock
```

![2026-07-18 14.02.04](./2026-07-18%2014.02.04.png)
