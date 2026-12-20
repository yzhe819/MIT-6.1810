# Lab 9 Report

[English](./lab9-xv6-mmap-solution.md) · [中文](./lab9-xv6-mmap-solution-zh.md)

**Overview:** Implement lazy file-backed memory mapping (`mmap`/`munmap`) in xv6, including VMA tracking, page-fault-driven allocation and file loading, write-back for shared mappings, and mapping handling across `fork`/`exit`.

**Difficulty:** `mmap/munmap` (hard) · `VMA + page-fault path` (hard)

## `mmap` (hard)

These are my implementation notes for [MIT 6.1810 Lab: mmap](https://pdos.csail.mit.edu/6.1810/2025/labs/mmap.html). The lab has only a single exercise, but it is a classic—from MIT 6.828 to 6.S081 and now 6.1810, `mmap`/`munmap` has always been the capstone lab.

The goal is to add the `mmap` and `munmap` system calls to xv6 with a focus on memory-mapped files. Once a file is mapped into a process's address space, the process can read and write that address range directly like regular memory while the kernel handles transferring data between memory and disk behind the scenes, without explicit `read`/`write` calls.

Key details to keep in mind:

- **Lazy allocation:** Calling `mmap` does not allocate physical memory or read the file right away—it only reserves a range in the process's virtual address space. Physical page allocation and file loading happen on demand, triggered by a page fault on the first access.
- **Unmapping and write-back in `munmap`:** `munmap` tears down the mapping and frees its physical pages. If the mapping is `MAP_SHARED` and its pages have been modified, those changes must also be written back to the underlying file on disk.
- **Handling mappings across `fork` and `exit`:** A child created by `fork` must inherit its parent's mappings. When a process exits, it must tear down all of its active VMAs just as if `munmap` had been called—writing back `MAP_SHARED` mappings to disk, and unmapping pages and closing file references for both `MAP_SHARED` and `MAP_PRIVATE` mappings.

### System call registration

Start by wiring up the `mmap` and `munmap` system calls in xv6. The plumbing is the same as in earlier labs: add the syscall numbers in `kernel/syscall.h`, register them in the dispatch table in `kernel/syscall.c`, and expose them to user space via `user/user.h` and `user/usys.pl` (the starter `Makefile` already includes `$U/_mmaptest` under `ifeq ($(LAB),mmap)`, so no `Makefile` edit is needed). Leave `sys_mmap` and `sys_munmap` as stubs that simply return `-1` for now so `user/mmaptest.c` compiles and runs—at this point, running `mmaptest` will fail right on the first `mmap` call.

### VMA data structure

Next, define a `vma` (virtual memory area) structure. Because a process can map multiple files at the same time, each process needs an array to track its active mappings and their metadata.

First, define the per-process VMA limit in `kernel/param.h`:

> Up to 16 active mappings per process—this is the size recommended in the lab hints and is plenty for `mmaptest`.

```c
#define MAXPATH      128   // maximum file path name
#define USERSTACK    1     // user stack pages
#define NVMA         16
```

Next, define `struct vma` in `kernel/proc.h`:

```c
// vma state
struct vma {
  int valid; // this vma is be using or not
  uint64 addr; // the va start of this mapping
  size_t len;
  int prot; // the prot_read / prot_write premission record
  int flags; // use to record map_shared or map_private
  struct file *file;
  off_t offset; // usually is 0, just the placeholder here
};
```

Then add the `vma` array and `mmapend` to `struct proc` in `kernel/proc.h`:

```c
// Per-process state
struct proc {
  struct spinlock lock;

  // p->lock must be held when using these:
  enum procstate state;        // Process state
  void *chan;                  // If non-zero, sleeping on chan
  int killed;                  // If non-zero, have been killed
  int xstate;                  // Exit status to be returned to parent's wait
  int pid;                     // Process ID

  // wait_lock must be held when using this:
  struct proc *parent;         // Parent process

  // these are private to the process, so p->lock need not be held.
  uint64 kstack;               // Virtual address of kernel stack
  uint64 sz;                   // Size of process memory (bytes)
  pagetable_t pagetable;       // User page table
  struct trapframe *trapframe; // data page for trampoline.S
  struct context context;      // swtch() here to run process
  struct file *ofile[NOFILE];  // Open files
  struct inode *cwd;           // Current directory
  char name[16];               // Process name (debugging)

  // add vma support array
  struct vma vmas[NVMA];
  // the top address
  uint64 mmapend;
};
```

The new `mmapend` field in `struct proc` tracks the current lower boundary of the `mmap` region, which grows **downward from `TRAPFRAME`** toward lower addresses—each new mapping decrements it via `p->mmapend -= PGROUNDUP(len)` and carves space below `mmapend`.

> `kernel/proc.h` uses `size_t` and `off_t` without including the header that defines them.
> Add `#include "defs.h"` at the top of the file.

### Initialization and cleanup in `allocproc` and `freeproc`

With the data structures defined, we need to initialize and clear these fields on process creation and teardown in `allocproc` and `freeproc` (`kernel/proc.c`).

```c
static struct proc*
allocproc(void)
{
  struct proc *p;

  for(p = proc; p < &proc[NPROC]; p++) {
    acquire(&p->lock);
    if(p->state == UNUSED) {
      goto found;
    } else {
      release(&p->lock);
    }
  }
  return 0;

found:
  p->pid = allocpid();
  p->state = USED;
  p->mmapend = TRAPFRAME;

  // Allocate a trapframe page.
  if((p->trapframe = (struct trapframe *)kalloc()) == 0){
    freeproc(p);
    release(&p->lock);
    return 0;
  }

  // An empty user page table.
  p->pagetable = proc_pagetable(p);
  if(p->pagetable == 0){
    freeproc(p);
    release(&p->lock);
    return 0;
  }

  // Set up new context to start executing at forkret,
  // which returns to user space.
  memset(&p->context, 0, sizeof(p->context));
  p->context.ra = (uint64)forkret;
  p->context.sp = p->kstack + PGSIZE;

  // init all the vma space
  for(int i = 0; i < NVMA; i++) {
    memset(&p->vmas[i], 0, sizeof(p->vmas[i]));
  }

  return p;
}

// free a proc structure and the data hanging from it,
// including user pages.
// p->lock must be held.
static void
freeproc(struct proc *p)
{
  if(p->trapframe)
    kfree((void*)p->trapframe);
  p->trapframe = 0;
  if(p->pagetable)
    proc_freepagetable(p->pagetable, p->sz);
  for(int i = 0; i < NVMA; i++) {
    memset(&p->vmas[i], 0, sizeof(p->vmas[i]));
  }
  p->pagetable = 0;
  p->sz = 0;
  p->pid = 0;
  p->parent = 0;
  p->name[0] = 0;
  p->chan = 0;
  p->killed = 0;
  p->xstate = 0;
  p->state = UNUSED;
  p->mmapend = 0;
}
```

Two additions in `allocproc`: initialize `p->mmapend` to `TRAPFRAME` as the upper starting boundary from which the process's `mmap` region grows downward, and zero out the `vmas` array at the end so every newly allocated process starts with clean VMA slots. `freeproc` resets both fields on teardown.

### `sys_mmap`

Now we can implement `sys_mmap`. I moved `sys_mmap` and `sys_munmap` from `kernel/sysproc.c` to `kernel/sysfile.c` for two reasons: first, memory-mapped I/O is closely tied to the file subsystem; second, `argfd()` is declared `static` in `kernel/sysfile.c`, making it visible only within that translation unit. Since `sys_mmap` needs `argfd()` to resolve the user-supplied `fd` into a `struct file *`, putting it in the same file avoids a link error.

The implementation reads the user arguments and records the mapping in the first free VMA slot:

```c
uint64
sys_mmap(void)
{
  uint64 addr;
  int len, prot, flags, offset;
  struct file* f;

  argaddr(0, &addr);
  argint(1, &len);
  argint(2, &prot);
  argint(3, &flags);
  if(argfd(4, 0, &f) < 0)
    return -1;
  argint(5, &offset);

  // get the current proc and setup the vma
  struct proc* p = myproc();

  // check read/write prot is match with the premission
  if((prot & PROT_READ) && !f->readable)
    return -1;

  if((prot & PROT_WRITE) && (flags & MAP_SHARED) && !f->writable)
    return -1;

  for(int i = 0; i < NVMA; i++) {
    if(p->vmas[i].valid == 0) {
      p->vmas[i].valid = 1;
      // set the give memory space from begin va
      uint64 end = PGROUNDUP(len);
      p->mmapend -= end;
      uint64 begin = p->mmapend;
      p->vmas[i].addr = begin;
      p->vmas[i].len = len;
      p->vmas[i].prot = prot;
      p->vmas[i].flags = flags;
      p->vmas[i].offset = offset;
      filedup(f);
      p->vmas[i].file = f;
      return p->vmas[i].addr;
    }
  }

  // cannot find the vma slot for this proc
  return -1;
}

uint64
sys_munmap(void)
{
  return -1;
}
```

If you look back at my code, my initial implementation allocated `mmap` addresses starting from `PGROUNDUP(p->sz)` and bumped `p->sz` upward. That exposed a bug in `test munmap prevents access`: after a child unmaps a page and tries to access the same address again, `p->sz` hasn't been rolled back, so the faulting address is still below `p->sz`. As a result, `vmfault` mistakes it for a valid lazy heap allocation and maps a fresh zeroed page instead of rejecting the illegal access and killing the process.

In the final design, `mmap` carves out its own address range completely independent of `p->sz`, growing downward from `TRAPFRAME` in `PGROUNDUP`-aligned chunks. Cleanly separating the heap and `mmap` regions ensures that re-accessing an unmapped address can never be mistaken for a heap fault.

### `vmfault`

Just like in earlier labs, actual allocation happens lazily on the first access to a mapped page when a page fault fires.

The existing `usertrap` code in `kernel/trap.c` already intercepts load and store page faults and dispatches them to `vmfault`:

```c
} else if((r_scause() == 15 || r_scause() == 13) &&
          vmfault(p->pagetable, r_stval(), (r_scause() == 13)? 1 : 0) != 0) {
  // page fault on lazily-allocated page
} else {
```

The actual fault-handling logic lives in `vmfault(pagetable_t pagetable, uint64 va, int read)` inside `kernel/vm.c`:

```c
// allocate and map user memory if process is referencing a page
// that was lazily allocated in sys_sbrk().
// returns 0 if va is invalid or already mapped, or if
// out of physical memory, and physical address if successful.
uint64
vmfault(pagetable_t pagetable, uint64 va, int read)
{
  uint64 mem;
  struct proc* p = myproc();

  va = PGROUNDDOWN(va);

  if(va >= TRAPFRAME)
    return 0;
  
  if(ismapped(pagetable, va)) {
    return 0;
  }

  for(int i = 0; i < NVMA; i++) {
    // check the using vma
    if(p->vmas[i].valid == 1) {
      // this the correct vma
      if(p->vmas[i].addr <= va && va < (p->vmas[i].addr + p->vmas[i].len)) {
        uint64 end = p->vmas[i].addr + p->vmas[i].len;
        int size = PGSIZE;
        if(va + PGSIZE > end)
          size = end - va;

        // init mem
        mem = (uint64)kalloc();
        if(mem == 0)
          return 0;
        memset((void*)mem, 0, PGSIZE);

        // read the file data into the mem
        struct inode* ip = p->vmas[i].file->ip;
        ilock(ip);
        readi(ip, 0, mem, va - p->vmas[i].addr + p->vmas[i].offset, size);
        iunlock(ip);

        // update the prot for this page
        int prot = p->vmas[i].prot;
        int perm = PTE_U;
        if(prot & PROT_READ)
          perm |= PTE_R;
        if(prot & PROT_WRITE)
          perm |= PTE_W;

        if(mappages(p->pagetable, va, size, mem, perm) != 0) {
          kfree((void*)mem);
          return 0;
        }

        return mem;
      }
    }
  }

  // not belongs to any vma -> check the stack allocation
  if(va >= p->sz)
    return 0;

  mem = (uint64)kalloc();
  if(mem == 0)
    return 0;
  memset((void*)mem, 0, PGSIZE);
  if(mappages(p->pagetable, va, PGSIZE, mem, PTE_W | PTE_U | PTE_R) != 0) {
    kfree((void*)mem);
    return 0;
  }
  return mem;
}
```

Notice the guard `if(va >= TRAPFRAME) return 0;` added near the top of `vmfault`.

The test suite deliberately faults on invalid addresses beyond `MAXVA`. Without this bounds check, that address would flow straight into `ismapped()` → `walk()`, causing `walk()` to `panic` on an address above `MAXVA`. Because our `mmap` region grows downward from `TRAPFRAME`, we can't rely on the original `va >= p->sz` check upfront either—doing so would reject valid high-address `mmap` faults.

> `vmfault` dereferences `p->vmas[i].file->ip`, so `kernel/vm.c` needs `#include "file.h"`.
> Similarly, `PROT_READ` and `PROT_WRITE` require `#include "fcntl.h"`.
>
> Pay close attention to the header includes in `kernel/vm.c`.

I added the following headers at the top of `kernel/vm.c` (include order matters here as well; `defs.h` is already included earlier in the file, so the three new dependencies are `fcntl.h`, `sleeplock.h`, and `file.h`):

```c
#include "defs.h"
#include "fcntl.h"
#include "sleeplock.h"
#include "file.h"
```

### `sys_munmap`

Next, return to `kernel/sysfile.c` to implement the unmapping and write-back logic:

```c
uint64
sys_munmap(void)
{
  uint64 addr;

  int len;
  int i = 0;

  argaddr(0, &addr);
  argint(1, &len);

  struct proc* p = myproc();

  for(i = 0; i < NVMA; i++) {
    if(p->vmas[i].valid == 1) {
      if(p->vmas[i].addr <= addr && addr < (p->vmas[i].addr + p->vmas[i].len)) {
        break;
      }
    }
  }

  // not found the related vma, return
  if(i == NVMA) {
    return -1;
  }

  struct vma* vma = &p->vmas[i];

  vmaunmap(p, vma, addr, len);

  if(addr == vma->addr && len == vma->len) {
    fileclose(vma->file);
    vma->valid = 0;
  } else if(addr == vma->addr) {
    vma->addr += len;
    vma->offset += len;
    vma->len -= len;
  } else if((addr + len) == (vma->addr + vma->len)) {
    vma->len -= len;
  }

  return 0;
}

void
vmaunmap(struct proc* p, struct vma* vma, uint64 addr, uint64 len)
{
  uint64 pa;
  for(uint64 va = addr; va < addr + len; va += PGSIZE) {
    if((pa = walkaddr(p->pagetable, va)) != 0) {
      if(vma->flags & MAP_SHARED) {
        uint fileoff = (va - vma->addr) + vma->offset;
        struct inode* ip = vma->file->ip;
        begin_op();
        ilock(ip);
        uint size;
        if(fileoff >= ip->size) {
          size = 0;
        } else if(fileoff + PGSIZE > ip->size) {
          size = ip->size - fileoff;
        } else {
          size = PGSIZE;
        }
        if(size > 0) {
          writei(ip, 0, pa, fileoff, size);
        }
        iunlock(ip);
        end_op();
      }
      uvmunmap(p->pagetable, va, 1, 1);
    } else {
      // not be mapped, skip this page
      continue;
    }
  }
}
```

When writing modified pages back to disk in `vmaunmap`, clamp the write length using `ip->size` rather than `vma->len`. `vma->len` is the requested mapping size passed to `mmap`, whereas `ip->size` is the actual file size, and the two often differ (for example, `mmap(..., PGSIZE*3, ...)` on a file that is only 1.5 pages long). Using `vma->len` to determine the tail page size would cause `writei` to write invalid bytes past the end of the file.

> `dirty read #2` in `test mmap dirty` specifically tests this case.

### `exit` and file write-back

First, expose `vmaunmap` in `kernel/defs.h` so `kernel/proc.c` can call it:

```c
// add vma handle function
struct proc;
struct vma;
void vmaunmap(struct proc *p, struct vma *vma, uint64 addr, uint64 len);
```

> Note: do not `#include "proc.h"` directly here, as that creates a circular header dependency.
> Forward-declaring `struct proc;` and `struct vma;` avoids the cycle since the prototype only takes pointers and does not need the full struct definitions.

Next, update `exit` (`kexit` in `kernel/proc.c`) so that when a process exits, it tears down all active VMAs—writing back `MAP_SHARED` mappings to disk, and unmapping pages and closing file references for both `MAP_SHARED` and `MAP_PRIVATE`:

```c
// Exit the current process.  Does not return.
// An exited process remains in the zombie state
// until its parent calls wait().
void
kexit(int status)
{
  struct proc* p = myproc();

  if(p == initproc)
    panic("init exiting");

  // Close all open files.
  for(int fd = 0; fd < NOFILE; fd++) {
    if(p->ofile[fd]) {
      struct file* f = p->ofile[fd];
      fileclose(f);
      p->ofile[fd] = 0;
    }
  }

  for(int i = 0; i < NVMA; i++) {
    if(p->vmas[i].valid == 1) {
      struct file* f = p->vmas[i].file;
      vmaunmap(p, &p->vmas[i], p->vmas[i].addr, p->vmas[i].len);
      fileclose(f);
      p->vmas[i].file = 0;
      p->vmas[i].valid = 0;
    }
  }

  begin_op();
  iput(p->cwd);
  end_op();
  p->cwd = 0;

  acquire(&wait_lock);

  // Give any children to init.
  reparent(p);

  // Parent might be sleeping in wait().
  wakeup(p->parent);

  acquire(&p->lock);

  p->xstate = status;
  p->state = ZOMBIE;

  release(&wait_lock);

  // Jump into the scheduler, never to return.
  sched();
  panic("zombie exit");
}
```

### Final step: updating `fork`

Update `fork` (`kfork`) so the child inherits the parent's mappings:

```c
// Create a new process, copying the parent.
// Sets up child kernel stack to return as if from fork() system call.
int
kfork(void)
{
  int i, pid;
  struct proc* np;
  struct proc* p = myproc();

  // Allocate process.
  if((np = allocproc()) == 0) {
    return -1;
  }

  // Copy user memory from parent to child.
  if(uvmcopy(p->pagetable, np->pagetable, p->sz) < 0) {
    freeproc(np);
    release(&np->lock);
    return -1;
  }
  np->sz = p->sz;

  // copy saved user registers.
  *(np->trapframe) = *(p->trapframe);

  // Cause fork to return 0 in the child.
  np->trapframe->a0 = 0;

  // increment reference counts on open file descriptors.
  for(i = 0; i < NOFILE; i++)
    if(p->ofile[i])
      np->ofile[i] = filedup(p->ofile[i]);
  np->cwd = idup(p->cwd);

  np->mmapend = p->mmapend;

  // copy the existing vmas list and invoke the fileup
  for(i = 0; i < NVMA; i++) {
    if(p->vmas[i].valid == 1) {
      np->vmas[i] = p->vmas[i];
      filedup(np->vmas[i].file);
    }
  }

  safestrcpy(np->name, p->name, sizeof(p->name));

  pid = np->pid;

  release(&np->lock);

  acquire(&wait_lock);
  np->parent = p;
  release(&wait_lock);

  acquire(&np->lock);
  np->state = RUNNABLE;
  release(&np->lock);

  return pid;
}
```

Once all parts are in place, run `mmaptest` inside xv6 to verify that every test case passes:

![2026-07-19 20.22.40](./2026-07-19%2020.22.40.png)

## Lab 9 Full Test

After finishing all parts, run the full Lab 9 grading suite to verify correctness:

```sh
./grade-lab-mmap
```

![2026-07-19 20.52.21](./2026-07-19%2020.52.21.png)
