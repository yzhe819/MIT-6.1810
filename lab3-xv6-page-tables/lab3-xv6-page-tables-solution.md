# Lab 3 Report

[English](./lab3-xv6-page-tables-solution.md) · [中文](./lab3-xv6-page-tables-solution-zh.md)

**Overview:** Explore the RISC-V page-table mechanism, inspect and print page tables, speed up `getpid()` via a shared read-only page, and add superpage support to xv6.

**Difficulty:** `inspect a user-process page table` (easy) · `speed up system calls` (easy) · `print a page table` (easy) · `use superpages` (moderate/hard)

## Inspect a User-Process Page Table (easy)

Following the lab instructions, run `print_pgtbl` to inspect the user process's page table. The output is as follows:

```sh
xv6 kernel is booting

hart 2 starting
hart 1 starting
init: starting sh
$ pgtbltest
print_pgtbl starting
va 0x0 pte 0x21FC885B pa 0x87F22000 perm 0x5B
va 0x1000 pte 0x21FC7C5B pa 0x87F1F000 perm 0x5B
va 0x2000 pte 0x21FC7817 pa 0x87F1E000 perm 0x17
va 0x3000 pte 0x21FC7407 pa 0x87F1D000 perm 0x7
va 0x4000 pte 0x21FC70D7 pa 0x87F1C000 perm 0xD7
va 0x5000 pte 0x0 pa 0x0 perm 0x0
va 0x6000 pte 0x0 pa 0x0 perm 0x0
va 0x7000 pte 0x0 pa 0x0 perm 0x0
va 0x8000 pte 0x0 pa 0x0 perm 0x0
va 0x9000 pte 0x0 pa 0x0 perm 0x0
va 0x3FFFFF6000 pte 0x0 pa 0x0 perm 0x0
va 0x3FFFFF7000 pte 0x0 pa 0x0 perm 0x0
va 0x3FFFFF8000 pte 0x0 pa 0x0 perm 0x0
va 0x3FFFFF9000 pte 0x0 pa 0x0 perm 0x0
va 0x3FFFFFA000 pte 0x0 pa 0x0 perm 0x0
va 0x3FFFFFB000 pte 0x0 pa 0x0 perm 0x0
va 0x3FFFFFC000 pte 0x0 pa 0x0 perm 0x0
va 0x3FFFFFD000 pte 0x0 pa 0x0 perm 0x0
va 0x3FFFFFE000 pte 0x21FD08C7 pa 0x87F42000 perm 0xC7
va 0x3FFFFFF000 pte 0x2000184B pa 0x80006000 perm 0x4B
print_pgtbl: OK
ugetpid_test starting
usertrap(): unexpected scause 0xd pid=4
            sepc=0x7b2 stval=0x3fffffd000
$ 
```

Let's start by analyzing the first line of the output:

```sh
va 0x0 pte 0x21FC885B pa 0x87F22000 perm 0x5B
```

`va` is the virtual address corresponding to the starting address of the virtual page. In this first entry, the page starts at `0x0` with a 4KB page size (covering `0x0` through `0xfff`), so the next page begins at `0x1000`.

`pte` (page table entry) is an entry in the page table that translates a virtual address to a physical address and stores the page's access permissions. Expanding `pte = 0x21FC885B` into binary gives:

```text
hex: 2    1    F    C    8    8    5    B
bin: 0010 0001 1111 1100 1000 1000 0101 1011
```

The lowest 10 bits hold the permission flags: `00 0101 1011`, which is `0x5B` in hexadecimal—matching `perm 0x5B` at the end of the line.

`pa` is the physical address. Because a PTE stores the physical page number (PPN) in the bits above the 10-bit flags field, we can obtain the starting physical address of the page by shifting `pte` right by 10 bits to strip off the permission bits, and then shifting left by 12 bits to restore the 4KB page alignment.

Given a specific `va`, we can compute its corresponding `pa` by combining the physical page's starting address with the 12-bit page offset:

```text
PA = (PTE >> 10 << 12) | (VA & 0xFFF)
```

xv6 provides a macro in `kernel/riscv.h` that implements this physical-page extraction:

```c
#define PTE2PA(pte) (((pte) >> 10) << 12)
```

Across the first two entries, `va` increases by only `0x1000`, yet `pa` jumps from `0x87F22000` to `0x87F1F000`. This illustrates what the lab description points out: xv6 does not map consecutive user virtual pages to contiguous physical memory, so their physical addresses are not sequential.

> From the lowest bit upward, the PTE permission and status flags are `PTE_V`, `PTE_R`, `PTE_W`, `PTE_X`, `PTE_U`, `PTE_G`, `PTE_A`, and `PTE_D` (followed by the two reserved-for-software `RSW` bits in the 10-bit flags field, as shown below).

![perm](./2026-07-08%2022.28.10.png)

Using the flag layout above, the pages printed by `print_pgtbl` break down as follows:

| Virtual Address (`va`) | Logical Content | Permission Bits (`perm`) |
| :--- | :--- | :--- |
| `0x0`, `0x1000` | User text (code) | `0x5B` (`V\|R\|X\|U\|A`, user read/execute) |
| `0x2000` | User data/bss | `0x17` (`V\|R\|W\|U`, user read/write) |
| `0x3000` | Stack guard page | `0x7` (`V\|R\|W`, **no `PTE_U`**, traps on stack overflow) |
| `0x4000` | User stack | `0xD7` (`V\|R\|W\|U\|A\|D`, user read/write) |
| `0x3FFFFFD000` | `USYSCALL` (unmapped so far) | `0x0` (causing `ugetpid_test` to immediately fault with `scause 0xd` at `stval=0x3fffffd000`) |
| `0x3FFFFFE000` | `TRAPFRAME` | `0xC7` (`V\|R\|W\|A\|D`, no `PTE_U`, kernel read/write only) |
| `0x3FFFFFF000` | `TRAMPOLINE` | `0x4B` (`V\|R\|X\|A`, no `PTE_U`, kernel read/execute only) |
| `0x5000`–`0x9000`, `0x3FFFFF6000`–`0x3FFFFFC000` | Unmapped space | `0x0` |

## Speed Up System Calls (easy)

The goal is to set up a read-only memory region shared between user space and the kernel so that certain system calls can avoid repeated user-to-kernel mode switches. Following the lab hints, start by inspecting the `USYSCALL` layout and data structure defined in `kernel/memlayout.h`:

```c
#define TRAPFRAME (TRAMPOLINE - PGSIZE)
#ifdef LAB_PGTBL
#define USYSCALL (TRAPFRAME - PGSIZE)

struct usyscall {
  int pid;  // Process ID
};
#endif
```

This structure is organized in much the same way as `trapframe`. The lab requires storing the current process's `pid` in this `usyscall` page and granting user mode read-only access so that no unnecessary permissions are exposed.

Following the same pattern used for `trapframe` in `kernel/proc.c`, add a `usyscall` pointer to `struct proc` in `kernel/proc.h`:

```c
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
  struct usyscall *usyscall;   // data page for USYSCALL.
  struct context context;      // swtch() here to run process
  struct file *ofile[NOFILE];  // Open files
  struct inode *cwd;           // Current directory
  char name[16];               // Process name (debugging)
};
```

Next, allocate and initialize the `usyscall` page inside `allocproc()` in `kernel/proc.c`, following the same pattern as `trapframe`. Note the ordering requirement: `p->pid` must be allocated via `allocpid()` before writing it into `p->usyscall->pid`:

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

  // Allocate a trapframe page.
  if((p->trapframe = (struct trapframe *)kalloc()) == 0){
    freeproc(p);
    release(&p->lock);
    return 0;
  }

  // Allocate a USYSCALL page.
  if((p->usyscall = (struct usyscall *)kalloc()) == 0){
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

  // initialize the USYSCALL page.
  memset(p->usyscall, 0, sizeof(struct usyscall));
  p->usyscall->pid = p->pid;

  return p;
}
```

Correspondingly, release the `usyscall` page during process cleanup in `freeproc()`:

```c
static void
freeproc(struct proc *p)
{
  if(p->trapframe)
    kfree((void*)p->trapframe);
  p->trapframe = 0;
  if(p->usyscall)
    kfree((void*)p->usyscall);
  p->usyscall = 0;
  if(p->pagetable)
    proc_freepagetable(p->pagetable, p->sz);
  p->pagetable = 0;
  p->sz = 0;
  p->pid = 0;
  p->parent = 0;
  p->name[0] = 0;
  p->chan = 0;
  p->killed = 0;
  p->xstate = 0;
  p->state = UNUSED;
}
```

Next, map the `USYSCALL` virtual address to its backing physical page in `proc_pagetable()`, which builds the user page table for a given process. Add the `USYSCALL` mapping immediately after `TRAMPOLINE`—making sure that if either the `USYSCALL` or the subsequent `TRAPFRAME` mapping fails, all previously created mappings and the page table itself are cleaned up properly. Take particular care with the permissions: grant only `PTE_R | PTE_U` so user mode can read the page without gaining write or execute access:

```c
pagetable_t
proc_pagetable(struct proc *p)
{
  pagetable_t pagetable;

  // An empty page table.
  pagetable = uvmcreate();
  if(pagetable == 0)
    return 0;

  // map the trampoline code (for system call return)
  // at the highest user virtual address.
  // only the supervisor uses it, on the way
  // to/from user space, so not PTE_U.
  if(mappages(pagetable, TRAMPOLINE, PGSIZE,
              (uint64)trampoline, PTE_R | PTE_X) < 0){
    uvmfree(pagetable, 0);
    return 0;
  }

  // map the USYSCALL page just below the trampoline page, for
  // USYSCALL.
  // user can access and read this USYSCALL page. but cannot write to it.
  if(mappages(pagetable, USYSCALL, PGSIZE,
              (uint64)(p->usyscall), PTE_R | PTE_U) < 0){
    uvmunmap(pagetable, TRAMPOLINE, 1, 0);
    uvmfree(pagetable, 0);
    return 0;
  }
  // map the trapframe page just below the trampoline page, for
  // trampoline.S.
  if(mappages(pagetable, TRAPFRAME, PGSIZE,
              (uint64)(p->trapframe), PTE_R | PTE_W) < 0){
    uvmunmap(pagetable, TRAMPOLINE, 1, 0);
    uvmunmap(pagetable, USYSCALL, 1, 0);
    uvmfree(pagetable, 0);
    return 0;
  }

  return pagetable;
}
```

Likewise, unmap the `USYSCALL` page when tearing down a process's page table in `proc_freepagetable()`:

```c
void
proc_freepagetable(pagetable_t pagetable, uint64 sz)
{
  uvmunmap(pagetable, TRAMPOLINE, 1, 0);
  uvmunmap(pagetable, TRAPFRAME, 1, 0);
  uvmunmap(pagetable, USYSCALL, 1, 0);
  uvmfree(pagetable, sz);
}
```

Finally, consider the conceptual question posed by the lab: which other system calls could be sped up with this mechanism? Good candidates are frequently invoked, read-only system calls whose return values change often, such as querying the current time or system uptime (for example, `uptime()` in xv6, analogous to `time()` in Unix, where the tick count updates on every timer interrupt). If every query requires trapping into the kernel and returning to user space, that mode-switch overhead compounds significantly under high call frequency; reading the value directly from a shared read-only page eliminates the crossing altogether (and unlike per-process `USYSCALL` data such as `pid`, global read-only state like `ticks` can even share a single physical page mapped read-only into every process).

## Print a Page Table (easy)

First, locate the `vmprint` scaffold provided in `kernel/vm.c`. Its parameter has type `pagetable_t`, which is defined in `kernel/riscv.h` as a pointer to `uint64` (referencing an array of 512 PTEs):

```c
typedef uint64 *pagetable_t; // 512 PTEs
```

According to the required output format, the first line prints the root `pagetable` address itself (level 0), and each deeper level adds another `" .."` prefix up to a maximum depth of three levels. Implementing this recursively with a depth-first traversal is straightforward. The lab also suggests referring to `freewalk()` and provides the following formatting hint:

> Use `%p` in your `printf` calls to print out full 64-bit hex PTEs and addresses as shown in the example.

```c
void
freewalk(pagetable_t pagetable)
{
  // there are 2^9 = 512 PTEs in a page table.
  for(int i = 0; i < 512; i++){
    pte_t pte = pagetable[i];
    if((pte & PTE_V) && (pte & (PTE_R|PTE_W|PTE_X)) == 0){
      // this PTE points to a lower-level page table.
      uint64 child = PTE2PA(pte);
      freewalk((pagetable_t)child);
      pagetable[i] = 0;
    } else if(pte & PTE_V){
      // backtrace();
      panic("freewalk: leaf");
    }
  }
  kfree((void*)pagetable);
}
```

The recursive structure mirrors `freewalk()`, except that instead of rejecting leaf entries, we print every valid PTE across all levels:

```c
#if defined(LAB_PGTBL) || defined(SOL_MMAP) || defined(SOL_COW)
void 
_vmprint(pagetable_t pagetable, uint64 va, int level) {
  if (level > 3) {
    return;
  }

  // there are 2^9 = 512 PTEs in a page table.
  for(int i = 0; i < 512; i++){
    // 1ULL => 1 unsigned long long
    uint64 span = 1ULL << PXSHIFT(3 - level);
    uint64 child = va + i * span;
    pte_t pte = pagetable[i];
    uint64 pa = PTE2PA(pte);

    if((pte & PTE_V) == 0)
      continue;

    // print information
    for(int j = 0; j < level; j++){
      printf(" ..");
    }

    printf("%p: pte %p pa %p\n", (void*)child, (void*)pte, (void*)pa);

    if((pte & (PTE_R|PTE_W|PTE_X)) == 0){
      // points to a lower-level page table
      _vmprint((pagetable_t)PTE2PA(pte), child, level + 1);
    }
  }
}

void
vmprint(pagetable_t pagetable) {
  printf("page table %p\n", pagetable);
  _vmprint(pagetable, 0, 1);
}
#endif
```

To summarize the traversal logic:

- `(pte & PTE_V) == 0` indicates an invalid (unused) entry, which we skip.
- `(pte & (PTE_R|PTE_W|PTE_X)) == 0` indicates an internal PTE pointing to a lower-level page table, so we recurse on `PTE2PA(pte)` in a depth-first traversal (DFS).
- The trickiest part is computing each entry's starting virtual address `child` from `va`, `level`, and `i`: at each recursion depth, `span = 1ULL << PXSHIFT(3 - level)` computes the virtual address span covered by a single PTE at that level. Multiplying `span` by the entry's index `i` among the 512 PTEs and adding it to the parent's base virtual address `va` (`child = va + i * span`) yields the starting virtual address mapped by that entry.

Returning to the lab question (analyzing the leaf pages in `vmprint` and how they relate to `print_pgtbl()`):

- **Leaf pages and permissions:** In `pgtbltest`, `kpgtbl()` invokes `vmprint(p->pagetable)` right after `ugetpid_test()`. Its 8 level-3 (`.. .. ..`) leaf PTEs correspond directly to the 7 mapped pages from `print_pgtbl()` (`0x0`/`0x1000` user text `V|R|X|U`, `0x2000` data/bss `V|R|W|U`, `0x3000` stack guard `V|R|W` without `PTE_U`, `0x4000` user stack `V|R|W|U`, `0x3fffffe000` `TRAPFRAME` `V|R|W`, `0x3ffffff000` `TRAMPOLINE` `V|R|X`) **plus** the newly mapped `0x3fffffd000` (`USYSCALL`, `V|R|U` user read-only; its `PTE_A` bit remains `0` in `pgtbltest`'s page table—`0x13`—because `ugetpid_test()` invokes `ugetpid()` inside forked child processes rather than the parent); `0x2000` also picks up `A|D` once `ugetpid_test()` writes to global data.
- **Relation to `print_pgtbl()`:** Whereas `print_pgtbl()` probes fixed virtual addresses at the bottom and top of the address space (including unmapped `0x0` entries), `vmprint()` skips invalid PTEs and walks the full Sv39 hierarchy, exposing the internal L2 (`..`) and L1 (`.. ..`) page-table entries (`PTE_V` only, `R=W=X=0`): the root page table uses only entry `0` (`0x0` for low user pages) and entry `255` (`0x3fc0000000` → L1 entry `511` at `0x3fffe00000` for `USYSCALL`, `TRAPFRAME`, and `TRAMPOLINE`).

## Use Superpages (moderate/hard)

The motivation behind superpages is that page tables themselves consume physical memory. Managing large memory regions solely with ordinary 4KB pages requires many PTEs spread across a multi-level page-table hierarchy, which increases memory overhead and hurts address-translation efficiency. With superpages, a single PTE covers a much larger contiguous range (2MB), eliminating the need to maintain numerous lower-level PTEs, reducing storage overhead, and improving access efficiency.

First, locate the superpage constants and macros in `kernel/riscv.h`, and define the number of superpages to reserve:

```c
#ifdef LAB_PGTBL
#define SUPERPGAMOUNT 16 // assume we only need 16 super page table
#define SUPERPGSIZE (2 * (1 << 20)) // bytes per page
#define SUPERPGROUNDUP(sz)  (((sz)+SUPERPGSIZE-1) & ~(SUPERPGSIZE-1))
```

Next, in `kernel/kalloc.c`, define a dedicated allocator structure (`supermem`) modeled on `kmem`, and carve out a 2MB-aligned region of physical memory for superpages before handing the remaining RAM to the normal 4KB allocator:

```c
struct {
  struct spinlock lock;
  struct run *freelist;
} kmem;

struct {
  struct spinlock lock;
  struct run *freelist;
} supermem;

void
kinit()
{
  // init lock
  initlock(&kmem.lock, "kmem");
  initlock(&supermem.lock, "supermem");
  // round up to the near 2MB bound
  char *pgstart = (char*)SUPERPGROUNDUP((uint64)end);

  // the small leftover before the aligned region
  freerange(end, pgstart);

  // carve out SUPERPGAMOUNT * 2MB region for superpages
  supermem.freelist = 0;
  char *p = pgstart;
  for(int i = 0; i < SUPERPGAMOUNT; i++){
    struct run *r = (struct run*)p;
    r->next = supermem.freelist;
    supermem.freelist = r;
    p += SUPERPGSIZE; // exactly 2MB
  }

  // the reminder memory will be used as the normal one
  freerange(p, (void*)PHYSTOP);
}
```

The initialization logic proceeds in three steps. First, `end` is rounded up to the nearest 2MB boundary via `SUPERPGROUNDUP`; the small unaligned gap between `end` and `pgstart` is not wasted—it is passed to `freerange()` so it can still serve ordinary 4KB allocations. Next, `kinit()` carves out `SUPERPGAMOUNT` contiguous 2MB superpages starting at `pgstart` and links them onto `supermem.freelist`. Finally, all remaining physical memory from `p` up to `PHYSTOP` is handed to `freerange()` for normal 4KB allocation.

Now implement `superfree()` and `superalloc()` as the 2MB counterparts to `kfree()` and `kalloc()`:

```c
void
superfree(void *pa)
{
  struct run *r;

  if(((uint64)pa % SUPERPGSIZE) != 0 || (char*)pa < end || (uint64)pa >= PHYSTOP)
    panic("superfree");

  // Fill with junk to catch dangling refs.
  memset(pa, 1, SUPERPGSIZE);

  r = (struct run*)pa;

  acquire(&supermem.lock);
  r->next = supermem.freelist;
  supermem.freelist = r;
  release(&supermem.lock);
}

void *
superalloc(void)
{
  struct run *r;

  acquire(&supermem.lock);
  r = supermem.freelist;
  if(r)
    supermem.freelist = r->next;
  release(&supermem.lock);

  if(r)
    memset((char*)r, 1, SUPERPGSIZE); // fill with junk
  return (void*)r;
}
```

Declare both functions in `kernel/defs.h` so other kernel files (such as `kernel/vm.c`) can call them:

```c
void*           superalloc(void);
void            superfree(void *);
```

For the core superpage implementation, the lab hints suggest starting at `sys_sbrk` in `kernel/sysproc.c`, which handles the `sbrk` system call. Following its call path leads to `growproc()`, which in turn delegates allocation and deallocation to `uvmalloc()` and `uvmdealloc()` in `kernel/vm.c`.

Starting with `uvmalloc()`, extend the existing allocation loop with a superpage branch: whenever the current virtual address `a` is 2MB-aligned (`a == SUPERPGROUNDDOWN(a)`) and at least `SUPERPGSIZE` bytes remain to be allocated (`newsz - a >= SUPERPGSIZE`), allocate and map a 2MB superpage; otherwise, fall back to the original 4KB allocation path:

```c
uint64
uvmalloc(pagetable_t pagetable, uint64 oldsz, uint64 newsz, int xperm)
{
  char *mem;
  uint64 a;
  int sz;

  if(newsz < oldsz)
    return oldsz;

  oldsz = PGROUNDUP(oldsz);
  for(a = oldsz; a < newsz; a += sz){
    if(a == SUPERPGROUNDDOWN(a) && newsz - a >= SUPERPGSIZE){
      sz = SUPERPGSIZE;
      mem = superalloc();
    } else {
      sz = PGSIZE;
      mem = kalloc();
    }
    if(mem == 0){
      uvmdealloc(pagetable, a, oldsz);
      return 0;
    }
#ifndef LAB_SYSCALL
    memset(mem, 0, sz);
#endif
    if(sz == SUPERPGSIZE){
      if(mapsuperpages(pagetable, a, sz, (uint64)mem, PTE_R|PTE_U|xperm) != 0){
        superfree(mem);
        uvmdealloc(pagetable, a, oldsz);
        return 0;
      }
    }else{
      if(mappages(pagetable, a, sz, (uint64)mem, PTE_R|PTE_U|xperm) != 0){
        kfree(mem);
        uvmdealloc(pagetable, a, oldsz);
        return 0;
      }
    }
  }
  return newsz;
}
```

To support superpages, add a dedicated mapping helper (`mapsuperpages`) along with a matching page-table walker (`superwalk`). Because a superpage maps physical memory at 2MB granularity, address translation traverses only two levels rather than the three levels used for ordinary 4KB pages:

> Note that the `else` branch in `superwalk()` handles the case where an intermediate page-table page does not yet exist and must be allocated. Even when mapping 2MB superpages, every page-table page itself is still a standard 4KB page holding 512 PTEs, so allocating it with `kalloc()` and zeroing `PGSIZE` bytes is completely correct and should not be changed to `SUPERPGSIZE`.

```c
// only used for handle super pages
pte_t *
superwalk(pagetable_t pagetable, uint64 va, int alloc)
{
  if(va >= MAXVA)
    panic("superwalk");

  for(int level = 2; level > 1; level--) {
    pte_t *pte = &pagetable[PX(level, va)];
    if(*pte & PTE_V) {
      pagetable = (pagetable_t)PTE2PA(*pte);
#ifdef LAB_PGTBL
      if(PTE_LEAF(*pte)) {
        return pte;
      }
#endif
    } else {
      if(!alloc || (pagetable = (pde_t*)kalloc()) == 0)
        return 0;
      memset(pagetable, 0, PGSIZE);
      *pte = PA2PTE(pagetable) | PTE_V;
    }
  }
  return &pagetable[PX(1, va)];
}

int
mapsuperpages(pagetable_t pagetable, uint64 va, uint64 size, uint64 pa, int perm)
{
  uint64 a, last;
  pte_t *pte;

  if((va % SUPERPGSIZE) != 0)
    panic("mapsuperpages: va not aligned");

  if((size % SUPERPGSIZE) != 0)
    panic("mapsuperpages: size not aligned");

  if(size == 0)
    panic("mapsuperpages: size");
  
  a = va;
  last = va + size - SUPERPGSIZE;
  for(;;){
    if((pte = superwalk(pagetable, a, 1)) == 0)
      return -1;
    if(*pte & PTE_V)
      panic("mapsuperpages: remap");
    *pte = PA2PTE(pa) | perm | PTE_V;
    if(a == last)
      break;
    a += SUPERPGSIZE;
    pa += SUPERPGSIZE;
  }
  return 0;
}
```

> The loop `for(int level = 2; level > 1; level--)` in `superwalk()` executes only once (for `level = 2`) and then returns a pointer to the level-1 PTE. Under RISC-V's Sv39 paging scheme, a level-1 PTE can itself act as a leaf entry covering a 2MB region, so superpage translation stops after stepping from level 2 to level 1 instead of descending to level 0 as with 4KB pages.

Next, update `uvmcopy()` and `uvmunmap()` to handle both 2MB superpages and regular 4KB pages:

```c
int
uvmcopy(pagetable_t old, pagetable_t new, uint64 sz)
{
  pte_t *pte;
  uint64 pa, i;
  uint flags;
  char *mem;
  int szinc = PGSIZE;

  for(i = 0; i < sz; i += szinc){
    pte = superwalk(old,i,0);

    // check if the super page 
    if(pte != 0 && (*pte & PTE_V) && PTE_LEAF(*pte)){
      szinc = SUPERPGSIZE;

      pa = PTE2PA(*pte);
      flags = PTE_FLAGS(*pte);
      if((mem = superalloc()) == 0)
        goto err;
      memmove(mem, (char*)pa, SUPERPGSIZE);
      if(mapsuperpages(new, i, SUPERPGSIZE, (uint64)mem, flags) != 0){
        superfree(mem);
        goto err;
      }
    }else{
      if((pte = walk(old, i, 0)) == 0)
        continue;
      if((*pte & PTE_V) == 0) {
        continue;
      }
      szinc = PGSIZE;

      pa = PTE2PA(*pte);
      flags = PTE_FLAGS(*pte);
      if((mem = kalloc()) == 0)
        goto err;
      memmove(mem, (char*)pa, PGSIZE);
      if(mappages(new, i, PGSIZE, (uint64)mem, flags) != 0){
        kfree(mem);
        goto err;
      }
    }
  }
  return 0;

 err:
  uvmunmap(new, 0, i / PGSIZE, 1);
  return -1;
}

void
uvmunmap(pagetable_t pagetable, uint64 va, uint64 npages, int do_free)
{
  uint64 a;
  pte_t *pte;
  int sz = PGSIZE;
  uint64 end = va + npages*PGSIZE;

  if((va % PGSIZE) != 0)
    panic("uvmunmap: not aligned");

  for(a = va; a < va + npages*PGSIZE; a += sz){
    pte = superwalk(pagetable, a, 0);
    if(pte != 0 && (*pte & PTE_V) && PTE_LEAF(*pte)){
      uint64 supstart = SUPERPGROUNDDOWN(a);
      uint64 supend = supstart + SUPERPGSIZE;
      sz = SUPERPGSIZE;

      // release the entire super pg
      if(supstart >= va && supend <= end){
        if(do_free){
          uint64 pa = PTE2PA(*pte);
          superfree((void*)pa);
        }
        *pte = 0;
        continue;
      } else {
        // demote the entire page to multiple normal pages
        if(superpg_demote(pagetable, supstart) != 0)
          panic("uvmunmap: super pg demote failed");
        pte = walk(pagetable, a, 0);
      }
    }

    if((pte = walk(pagetable, a, 0)) == 0) // leaf page table entry allocated?
      continue;
    if((*pte & PTE_V) == 0)  // has physical page been allocated?
      continue;
    sz = PGSIZE;
    if(PTE_FLAGS(*pte) == PTE_V)
      panic("uvmunmap: not a leaf");
    if(do_free){
      uint64 pa = PTE2PA(*pte);
      kfree((void*)pa);
    }
    *pte = 0;
  }
}
```

When `sbrk` frees only part of a superpage (for example, releasing the last 4096 bytes of a 2MB superpage), the entire superpage must be demoted into 512 regular 4KB pages before unmapping the requested portion. Add `superpg_demote()` to perform this conversion:

```c
int
superpg_demote(pagetable_t pagetable, uint64 va)
{
  pte_t *pte;
  uint64 oldpa;
  uint flags;
  char *mem;
  int i;

  if((va % SUPERPGSIZE) != 0)
    panic("superpg_demote: va not aligned");

  pte = superwalk(pagetable, va, 0);
  if(pte == 0 || (*pte & PTE_V) == 0 || !PTE_LEAF(*pte))
    panic("superpg_demote: not a superpage");

  oldpa = PTE2PA(*pte);
  flags = PTE_FLAGS(*pte);

  // Clear the superpage PTE first so mappages() can create a
  // level-0 page table under it (walk() will allocate one, since
  // the level-1 PTE below no longer looks like a leaf).
  *pte = 0;

  for(i = 0; i < SUPERPGSIZE; i += PGSIZE){
    if((mem = kalloc()) == 0)
      goto err;
    memmove(mem, (char*)(oldpa + i), PGSIZE);
    if(mappages(pagetable, va + i, PGSIZE, (uint64)mem, flags) != 0){
      kfree(mem);
      goto err;
    }
  }

  superfree((void*)oldpa);
  return 0;

 err:
  // best-effort cleanup of what we've mapped so far
  uvmunmap(pagetable, va, i / PGSIZE, 1);
  return -1;
}
```

As a final step, fix a boundary bug in the starter definition of `SUPERPGROUNDDOWN` in `kernel/riscv.h`.

The provided macro computes `SUPERPGROUNDUP(sz) - SUPERPGSIZE`: it first rounds `sz` up to the next `SUPERPGSIZE` boundary and then subtracts a full 2MB. That works when `sz` is not aligned to `SUPERPGSIZE`, because rounding up advances to the next boundary and subtracting `SUPERPGSIZE` lands back on the preceding boundary. However, when `sz` is already aligned (for example, exactly 2MB, or `0x200000`), `SUPERPGROUNDUP(sz)` returns it unchanged, and subtracting `SUPERPGSIZE` overshoots by an entire 2MB superpage instead of preserving the aligned boundary:

```text
SUPERPGROUNDDOWN(sz) = SUPERPGROUNDUP(sz) - SUPERPGSIZE

Step 1: SUPERPGROUNDUP(0x200000)
= (0x200000 + 0x200000 - 1) & ~(0x200000 - 1)
= 0x3FFFFF & ~0x1FFFFF
= 0x200000        // already aligned, so rounding up returns the same address

Step 2:
= 0x200000 - 0x200000
= 0x0             // wrong! expected 0x200000
```

Replace the macro in `kernel/riscv.h` with a direct bitmask that clears the low 21 bits:

```c
#ifdef LAB_PGTBL
#define SUPERPGAMOUNT 16 // assume we only need 16 super page table
#define SUPERPGSIZE (2 * (1 << 20)) // bytes per page
#define SUPERPGROUNDUP(sz)  (((sz)+SUPERPGSIZE-1) & ~(SUPERPGSIZE-1))
// the following is the given one, this will delete one more super page size
// when sz is match the super page size, for example, at 2mb it will still keep 2mb after superpgroundup
// then it accidently delete one more 2mb, the sz will be 0mb 
// #define SUPERPGROUNDDOWN(sz) (SUPERPGROUNDUP(sz)-SUPERPGSIZE)
#define SUPERPGROUNDDOWN(sz) ((sz) & ~(SUPERPGSIZE-1)) // correct bit operation
#endif
```

## Lab 3 Full Test

After completing all exercises, run the full Lab 3 grading script to verify correctness:

```sh
./grade-lab-pgtbl
```

![2026-07-08 20.16.05](./2026-07-08%2020.16.05.png)
