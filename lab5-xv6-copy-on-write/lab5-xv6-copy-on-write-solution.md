# Lab 5 Report

[English](./lab5-xv6-copy-on-write-solution.md) · [中文](./lab5-xv6-copy-on-write-solution-zh.md)

**Overview:** Implement copy-on-write (COW) `fork()` in xv6 by initially sharing physical pages between parent and child, copying pages on demand when writes occur, and accurately maintaining physical-page reference counts.

**Difficulty:** `implement copy-on-write fork` (hard)

## Implement copy-on-write fork (hard)

In xv6, the `fork()` system call copies all of a parent process's user-space memory into the child. Much of this copying is often wasted: right after `fork()`, the child typically calls `exec()`, which discards the copied address space so that most of those duplicated pages are never used. Copy-on-write (COW) solves this by deferring the allocation and copying of physical memory pages until they are actually needed—if ever.

Before writing any code, it helps to outline the overall design:

1. **Share pages on `fork()`:** Change the step that duplicates memory from parent to child so that instead of copying contents into freshly allocated pages, both processes map the same underlying physical pages.
2. **Protect shared pages:** To prevent the parent and child from overwriting the same physical memory simultaneously, mark those shared pages read-only.
3. **Copy on write:** Only when a process actually writes to a shared page (trapping with a store page fault) do we allocate a new physical page, copy the original contents into it, and update the faulting process's PTE.
4. **Reference-counted reclamation:** Because multiple processes can now share the same physical page, we can no longer reclaim a page immediately on `kfree()`. Instead, we track how many processes reference each physical page and free it only when its reference count drops to zero.

### Page reference counter

Starting with the page reference counter is the simplest entry point: it does not break any existing kernel behavior and provides a clean foundation while we map out the rest of the COW logic. First, add a `counter` array in `kernel/kalloc.c`. Because every physical page needs its own reference count, we compute the total number of pages as `(PHYSTOP - KERNBASE) / PGSIZE` and size the array accordingly:

```c
struct {
  struct spinlock lock;
  struct run *freelist;
} kmem;

// init counter for all page table
// cow will use this
uint8 counter[(PHYSTOP - KERNBASE)/PGSIZE];
```

Next, define a helper macro in `kernel/riscv.h` to convert a physical address into its index in the reference-count array:

```c
#define PA2IDX(pa) (((uint64)(pa) - KERNBASE) / PGSIZE) // find the index of specific page
```

Then add two helper functions in `kernel/kalloc.c` to increment and decrement the reference count of the page containing `pa`, returning the updated count. Both operations must acquire `kmem.lock` to avoid data races under concurrent access:

```c
uint8
increfcnt(void *pa)
{
  uint8 n;
  acquire(&kmem.lock);
  counter[PA2IDX(pa)]++;
  n = counter[PA2IDX(pa)];
  release(&kmem.lock);
  return n;
}

uint8
decrefcnt(void *pa)
{
  uint8 n;
  acquire(&kmem.lock);
  counter[PA2IDX(pa)]--;
  n = counter[PA2IDX(pa)];
  release(&kmem.lock);
  return n;
}
```

Export both functions in `kernel/defs.h`:

```c
void            kfree(void *);
void            kinit(void);
uint8           increfcnt(void *);
uint8           decrefcnt(void *);
```

Update `kfree()` accordingly so that it returns a physical page to the free list only when its reference count reaches zero (meaning no process still uses it):

```c
void
kfree(void *pa)
{
  struct run *r;
  uint8 count;

  if(((uint64)pa % PGSIZE) != 0 || (char*)pa < end || (uint64)pa >= PHYSTOP)
    panic("kfree");

  count = decrefcnt(pa);
  if(count > 0){
    return;
  }

  // Fill with junk to catch dangling refs.
  memset(pa, 1, PGSIZE);

  r = (struct run*)pa;

  acquire(&kmem.lock);
  r->next = kmem.freelist;
  kmem.freelist = r;
  release(&kmem.lock);
}
```

Allocation and initialization require two additional updates. First, whenever `kalloc()` allocates a new page, increment its reference count:

```c
void *
kalloc(void)
{
  struct run *r;

  acquire(&kmem.lock);
  r = kmem.freelist;
  if(r)
    kmem.freelist = r->next;
  release(&kmem.lock);

  if(r){
    increfcnt((void*)r);
    memset((char*)r, 5, PGSIZE); // fill with junk
  }
  return (void*)r;
}
```

Second, during memory initialization in `freerange()`, each page's reference count starts at `0`. Without incrementing the count beforehand, `kfree()` would decrement it from `0` to `-1`, wrapping around to `255` because the counter array uses `uint8`. Calling `increfcnt()` right before `kfree()` avoids this underflow:

```c
void
kinit()
{
  initlock(&kmem.lock, "kmem");
  freerange(end, (void*)PHYSTOP);
}

void
freerange(void *pa_start, void *pa_end)
{
  char *p;
  p = (char*)PGROUNDUP((uint64)pa_start);
  for(; p + PGSIZE <= (char*)pa_end; p += PGSIZE){
    increfcnt(p);
    kfree(p);
  }
}
```

That completes the reference-counting layer. Next, we update `uvmcopy()` to replace eager memory copying with copy-on-write sharing between parent and child.

### Updating `uvmcopy`

First, define a PTE flag bit in `kernel/riscv.h` to mark pages in the COW state:

```c
#define PTE_C (1L << 8)
```

Then update `uvmcopy()` in `kernel/vm.c`:

```c
int
uvmcopy(pagetable_t old, pagetable_t new, uint64 sz)
{
  pte_t *pte;
  uint64 pa, i;
  uint flags;

  for(i = 0; i < sz; i += PGSIZE){
    if((pte = walk(old, i, 0)) == 0)
      continue;   // page table entry hasn't been allocated
    if((*pte & PTE_V) == 0)
      continue;   // physical page hasn't been allocated
    
    pa = PTE2PA(*pte);
    flags = PTE_FLAGS(*pte);

    if(flags & PTE_W){
      flags = (flags & ~PTE_W) | PTE_C;
    }

    // update the flags for parent record
    *pte = PA2PTE(pa) | flags;

    if(mappages(new, i, PGSIZE, pa, flags) != 0){
      goto err;
    }

    increfcnt((void*)pa);
  }
  return 0;

 err:
  // do the free, but it only cause the counter -1
  uvmunmap(new, 0, i / PGSIZE, 1);
  return -1;
}
```

For each valid page in the parent's address space, `uvmcopy()` performs the following steps:

- Reads the physical address `pa` and permission bits `flags` from the parent's PTE.
- If the page is writable (`PTE_W`), clears `PTE_W` and sets `PTE_C` to mark it as copy-on-write.
- Writes the updated flags back into the parent's own PTE (`*pte = PA2PTE(pa) | flags;`) so that subsequent writes by the parent also trigger a store page fault.
- Maps the same physical page `pa` into the child's page table with the updated flags.
- Increments the reference count for `pa`.

### `usertrap` and `vmfault`

In `kernel/trap.c`, `usertrap()` already catches user page faults and dispatches them to `vmfault()`:

```c
} else if((r_scause() == 15 || r_scause() == 13) &&
            vmfault(p->pagetable, r_stval(), (r_scause() == 13)? 1 : 0) != 0) {
    // page fault on lazily-allocated page
```

> `scause == 15` indicates a store page fault, and `scause == 13` indicates a load page fault.

Below is the updated `vmfault()` implementation in `kernel/vm.c`. From the `usertrap()` call above, write faults pass `read == 0`, so on an already-mapped page we immediately return `0` when `read == 1`. All of the COW handling lives inside the `if(ismapped(pagetable, va))` branch:

```c
uint64
vmfault(pagetable_t pagetable, uint64 va, int read)
{
  uint64 pa, mem;
  pte_t *pte;
  uint flags;
  struct proc *p = myproc();

  if (va >= p->sz)
    return 0;
  va = PGROUNDDOWN(va);
  if(ismapped(pagetable, va)) {
    if(read == 1){
      return 0;
    }
    pte = walk(pagetable, va, 0);
    pa = PTE2PA(*pte);
    flags = PTE_FLAGS(*pte);
    if(flags & PTE_C){
      mem = (uint64) kalloc();
      if(mem == 0){
        return 0;
      }
      // remove cow symbol & add the write premisson back
      flags = (flags & ~PTE_C) | PTE_W;
      memmove((char*)mem, (char*)pa, PGSIZE);
      // use this new mem space and flags to build pte
      *pte = PA2PTE(mem) | flags;
      kfree((void*)pa);
      return mem;
    } else {
      return 0;
    }
  }
  mem = (uint64) kalloc();
  if(mem == 0)
    return 0;
  memset((void *) mem, 0, PGSIZE);
  if (mappages(p->pagetable, va, PGSIZE, mem, PTE_W|PTE_U|PTE_R) != 0) {
    kfree((void *)mem);
    return 0;
  }
  return mem;
}
```

The fault-handling logic works as follows: when a process (either the parent or the child) writes to an already-mapped page, `vmfault()` looks up the PTE for `va` and checks whether `PTE_C` is set. Only for COW pages does it allocate a fresh physical page and perform three steps:

1. Update the flags to clear `PTE_C` and restore `PTE_W`, since the newly allocated page is now private and writable.
2. Copy the original page contents into the new page and update the PTE to point to it.
3. Call `kfree()` on the old physical page to decrement its reference count, since the writing process no longer depends on the shared page (releasing it if no other process still references it).

### Updating `copyout`

The final piece of the implementation is updating `copyout()` in `kernel/vm.c`. Before writing to a user page, check its PTE: if the page is marked COW (`PTE_C`), call `vmfault()` to allocate a private copy and refresh `pa0`, returning `-1` if allocation fails (`pa0 == 0`). If the page is neither COW nor writable, reject the write and return `-1`:

```c
int
copyout(pagetable_t pagetable, uint64 dstva, char *src, uint64 len)
{
  uint64 n, va0, pa0;
  pte_t *pte;

  while(len > 0){
    va0 = PGROUNDDOWN(dstva);
    if(va0 >= MAXVA)
      return -1;
  
    pa0 = walkaddr(pagetable, va0);
    if(pa0 == 0) {
      if((pa0 = vmfault(pagetable, va0, 0)) == 0) {
        return -1;
      }
    }

    pte = walk(pagetable, va0, 0);
    if(*pte & PTE_C) {
      pa0 = vmfault(pagetable, va0, 0);
      if(pa0 == 0) {
        return -1;
      }
    } else if ((*pte & PTE_W) == 0){
      // forbid copyout over read-only user text pages.
      return -1;
    }
      
    n = PGSIZE - (dstva - va0);
    if(n > len)
      n = len;
    memmove((void *)(pa0 + (dstva - va0)), src, n);

    len -= n;
    src += n;
    dstva = va0 + PGSIZE;
  }
  return 0;
}
```

Why is this change to `copyout()` necessary? Because `copyout()` translates the user virtual address `dstva` to its underlying physical address and writes through the kernel's direct physical-memory mapping, bypassing the user PTE's read-only permission. As a result, kernel-mode writes into user memory do not trigger a user store page fault. Without explicitly checking for `PTE_C` and invoking `vmfault()` to split the COW page first, the kernel would silently overwrite a shared physical page still used by other processes.

Running `cowtest` produces the following output:

![2026-07-12 03.26.44](./2026-07-12%2003.26.44.png)

## Design Discussion

> Why apply COW only to physical memory instead of going a step further—avoiding copying the entire parent page-table structure during `fork()` and creating mappings lazily only when needed? Wouldn't that be even lazier and simpler?

First, copying page-table metadata is far cheaper than copying user memory: duplicating user data copies an entire physical page of memory, whereas copying a page-table entry writes only a single 8-byte integer.

The core idea behind COW is to defer *expensive* work (copying actual page data) for as long as possible—ideally avoiding it altogether if a page is never written. Deferring *cheap* work (creating page-table mappings) saves very little while introducing substantial overhead.

Right after `fork()` returns, the child immediately accesses much of its existing address space:

- executing instructions starting from the `fork()` return site (the text segment),
- reading and writing its stack (return addresses and local variables), and
- accessing inherited heap and global data.

A newly forked child is not requesting brand-new memory yet; it simply needs to continue running with its existing code and stack. If the PTEs for those pages did not exist, nearly every accessed page would immediately trigger a page fault because the child's page table would start out almost empty.

What `fork()` can do cheaply in one tight kernel loop—populating all PTEs in bulk purely in memory—would instead turn into a series of user-to-kernel traps, filling in PTEs one page at a time and paying trap and context-switch overhead on every fault. Rather than speeding anything up, splitting one inexpensive batch operation into many trapped operations would make execution slower.

Copying the page-table structure eagerly while applying COW only to physical memory pages is therefore the better trade-off.

## Lab 5 Full Test

After completing the implementation, run the full Lab 5 grading script to verify correctness:

```sh
./grade-lab-cow
```

![2026-07-12 03.32.45](./2026-07-12%2003.32.45.png)
