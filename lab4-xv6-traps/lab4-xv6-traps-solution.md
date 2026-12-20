# Lab 4 Report

[English](./lab4-xv6-traps-solution.md) · [中文](./lab4-xv6-traps-solution-zh.md)

**Overview:** Understand the trap-based system call flow, implement a kernel backtrace, and add periodic user-level alarms (`sigalarm`/`sigreturn`).

**Difficulty:** `risc-v assembly` (easy) · `backtrace` (moderate) · `alarm` (hard)

## RISC-V Assembly (easy)

**1. Which registers hold function arguments? For example, when `main` calls `printf`, which register holds the argument `13`?**

RISC-V has 32 general-purpose registers (`x0` through `x31`), 8 of which (`a0` through `a7`) are used to pass function arguments.

```asm
  2a:	0800                	addi	s0,sp,16
  printf("%d %d\n", f(8)+1, 13);
  2c:	4635                	li	a2,13
  2e:	45b1                	li	a1,12
```

Looking at the disassembly, `13` is loaded into register `a2`.

Checking the C source confirms that `printf` takes three arguments:

```c
printf("%d %d\n", f(8)+1, 13);
```

Register `a0` holds the pointer to the format string `"%d %d\n"`, `a1` holds the result of `f(8)+1`, and `a2` holds `13`—matching the disassembly.

**2. Where is the call to function `f` in the assembly code for `main`? Where is the call to function `g`? (Hint: the compiler may inline functions.)**

Searching the disassembly for `jal` or `call` instructions turns up no calls to either `f` or `g`.

Comparing the C source with the generated assembly explains why:

```c
int g(int x) {
  return x+3;
}

int f(int x) {
  return g(x);
}
```

```asm
int g(int x) {
   0:	1141                	addi	sp,sp,-16
   2:	e406                	sd	ra,8(sp)
   4:	e022                	sd	s0,0(sp)
   6:	0800                	addi	s0,sp,16
  return x+3;
}
   8:	250d                	addiw	a0,a0,3
   a:	60a2                	ld	ra,8(sp)
   c:	6402                	ld	s0,0(sp)
   e:	0141                	addi	sp,sp,16
  10:	8082                	ret

0000000000000012 <f>:

int f(int x) {
  12:	1141                	addi	sp,sp,-16
  14:	e406                	sd	ra,8(sp)
  16:	e022                	sd	s0,0(sp)
  18:	0800                	addi	s0,sp,16
  return g(x);
}
  1a:	250d                	addiw	a0,a0,3
  1c:	60a2                	ld	ra,8(sp)
  1e:	6402                	ld	s0,0(sp)
  20:	0141                	addi	sp,sp,16
  22:	8082                	ret
```

As the disassembly shows, `f` never calls `g`. Instead, the compiler inlines `g` directly into `f`, performing the `x+3` computation inside `f` before returning. Because `f` does nothing other than call `g`, the compiler inlines `g` completely, leaving `f` and `g` with identical assembly code.

Similarly, the compiler inlines `f` into `main`, which is why no `jal` or `call` instruction to either function appears in the disassembly.

**3. At what address is `printf` located?**

```asm
 710:	4981                	li	s3,0
 712:	b359                	j	498 <vprintf+0x44>

0000000000000714 <fprintf>:

void
fprintf(int fd, const char *fmt, ...)
{
 714:	715d                	addi	sp,sp,-80
 716:	ec06                	sd	ra,24(sp)
 718:	e822                	sd	s0,16(sp)
```

Note that searching for `printf` in the disassembly first matches `fprintf` at `0x714` (shown above); `printf` itself is located at `0x73e`, as seen in the `jal 73e <printf>` instruction in Question 4 below.

**4. After the `jal` to `printf` in `main`, what is the value in register `ra`?**

```asm
0000000000000024 <main>:

void main(void) {
  24:	1141                	addi	sp,sp,-16
  26:	e406                	sd	ra,8(sp)
  28:	e022                	sd	s0,0(sp)
  2a:	0800                	addi	s0,sp,16
  printf("%d %d\n", f(8)+1, 13);
  2c:	4635                	li	a2,13
  2e:	45b1                	li	a1,12
  30:	00001517          	auipc	a0,0x1
  34:	8c050513          	addi	a0,a0,-1856 # 8f0 <malloc+0xfa>
  38:	706000ef          	jal	73e <printf>
  exit(0);
  3c:	4501                	li	a0,0
  3e:	2ba000ef          	jal	2f8 <exit>
```

Because the `jal` instruction automatically writes the address of the next instruction into `ra` as the return address for when the callee returns, `ra` holds `0x3c`.

**5. What is the output of the following code?**

```c
unsigned int i = 0x00646c72;
printf("H%x Wo%s", 57616, (char *) &i);
```

Modifying `call.c` and running it in xv6 produces the following output:

```sh
xv6 kernel is booting

hart 2 starting
hart 1 starting
init: starting sh
$ call
HE110 World$ 
```

In hexadecimal, `57616` is `0xE110`, so `%x` prints uppercase `E110` (as xv6's `user/printf.c` formats hexadecimal digits in uppercase).

The variable `i` holds `0x00646c72`. Because RISC-V is little-endian, its bytes are stored in memory from lowest address to highest address as `0x72`, `0x6c`, `0x64`, and `0x00`—corresponding to the ASCII characters `'r'`, `'l'`, `'d'`, and the null terminator `'\0'`. Passing `(char *) &i` to `%s` therefore prints `rld`.

Combining the two parts yields `HE110 World`.

On a big-endian machine, the most significant byte is stored at the lowest address (the opposite of little-endian order), so we simply reverse the byte order of `i` to `0x726c6400`.

**6. In `printf("x=%d y=%d", 3);`, what is printed after `y=`?**

Because only the format string (`a0`) and a single integer `3` (`a1`) are passed, the second `%d` reads whatever value happens to be sitting in register `a2` and prints it after `y=`. Since `a2` was never explicitly set for this call, it still holds a leftover garbage value from prior execution, so the printed number is meaningless and constitutes undefined behavior—just like forgetting to supply an argument to `printf` in C.

## Backtrace (moderate)

Following the lab hints, start by adding the function prototype and helper needed for stack walking in `kernel/defs.h` and `kernel/riscv.h`.

Add the `backtrace` prototype to `kernel/defs.h`:

```c
int             printf(char*, ...) __attribute__ ((format (printf, 1, 2)));
void            panic(char*) __attribute__((noreturn));
void            printfinit(void);
void            backtrace(void);
```

Next, add the `r_fp()` helper from the lab hints near the top of `kernel/riscv.h`:

```c
#ifndef __ASSEMBLER__

static inline uint64
r_fp()
{
  uint64 x;
  asm volatile("mv %0, s0" : "=r" (x) );
  return x;
}
```

Inside `backtrace()`, we call `r_fp()` to read the current frame pointer; under the hood, `r_fp()` uses inline assembly to read register `s0`.

> To help with backtraces, the compiler generates machine code that maintains a stack frame on the stack corresponding to each function in the current call chain. Each stack frame consists of the return address and a "frame pointer" to the caller's stack frame.

With `r_fp()` in place, we can implement the core `backtrace()` function in `kernel/printf.c`. Starting from the current frame pointer returned by `r_fp()`, we walk the stack frames described in the hint above, where each frame holds two entries: the saved return address and a pointer to the caller's stack frame.

> Register s0 contains a pointer to the current stack frame (it actually points to the address of the saved return address on the stack plus 8).

From this layout, `fp - 8` holds the saved return address, and `fp - 16` holds the caller's frame pointer. We compute the top of the stack page using `PGROUNDUP(fp)` and walk upward along the chain of stack frames until we reach the top of the stack or the end of the chain:

```c
void
backtrace(void)
{
  uint64 fp = r_fp();
  // calculate the top of the stack
  uint64 top = PGROUNDUP(fp);

  printf("backtrace:\n");
  while(fp < top){
    uint64 ra = *(uint64*)(fp - 8);
    printf("%p\n", (void*)ra);
    // to find out the fp for the invoker
    // this means to follow the invoke chain to print ra from the entire stack
    uint64 next_fp = *(uint64*)(fp - 16);
    // if beyond the stack top or not exist, just break
    if (next_fp >= top || next_fp == 0)
      break;
    fp = next_fp;
  }
}
```

Finally, call `backtrace()` from both `panic()` (in `kernel/printf.c`) and `sys_pause()` (in `kernel/sysproc.c`):

```c
void
panic(char *s)
{
  panicking = 1;
  printf("panic: ");
  printf("%s\n", s);
  backtrace(); // print the backtrace info
  panicked = 1; // freeze uart output from other CPUs
  for(;;)
```

```c
uint64
sys_pause(void)
{
  int n;
  uint ticks0;

  backtrace(); 

  argint(0, &n);
  if(n < 0)
    n = 0;
```

## Alarm (hard)

Following the lab hints, start by wiring up the build configuration and system call plumbing.

First, add `alarmtest` to `UPROGS` in `Makefile` so that `alarmtest.c` is compiled as an xv6 user program:

```makefile
UPROGS += \
	$U/_call\
	$U/_bttest\
	$U/_alarmtest
endif
```

Next, add the user-space function prototypes to `user/user.h`:

```c
// umalloc.c
void* malloc(uint);
void free(void*);

// alarm
int sigalarm(int ticks, void (*handler)());
int sigreturn(void);
```

Append the system call entries to the end of `user/usys.pl`:

```pl
entry("sigalarm");
entry("sigreturn");
```

Next, register the new system calls on the kernel side in `kernel/syscall.h` and `kernel/syscall.c` so they can be dispatched properly.

Assign system call numbers `22` and `23` in `kernel/syscall.h`:

```c
#define SYS_mkdir      20
#define SYS_close      21
#define SYS_sigalarm   22
#define SYS_sigreturn  23
```

Declare both handlers and add them to the system call dispatch table in `kernel/syscall.c`:

```c
extern uint64 sys_mkdir(void);
extern uint64 sys_close(void);
extern uint64 sys_sigalarm(void);
extern uint64 sys_sigreturn(void);

[SYS_mkdir]       sys_mkdir,
[SYS_close]       sys_close,
[SYS_sigalarm]    sys_sigalarm,
[SYS_sigreturn]   sys_sigreturn,
```

Finally, add stub implementations for both system calls. Because alarm handling is closely tied to per-process state (`struct proc`), `sys_sigalarm` and `sys_sigreturn` belong in `kernel/sysproc.c`:

```c
uint64
sys_sigalarm(void)
{
  return 0;
}

uint64
sys_sigreturn(void)
{
  return 0;
}
```

With the system call scaffolding in place, we can move on to implementing the core alarm logic.

Before writing the code, let's outline the overall design. A process configures its alarm via `sigalarm(ticks, handler)`, which takes two arguments: an interval (how many clock ticks should elapse before invoking the handler) and a `handler` function pointer. When the handler finishes executing, it calls `sigreturn()` to signal that alarm handling is complete and resume the interrupted user code.

> Every tick, the hardware clock forces an interrupt, which is handled in usertrap() in kernel/trap.c.

When a timer interrupt fires, the CPU traps into kernel mode and enters `usertrap()`. Once trap handling finishes, the registers saved in the process's `trapframe` are restored to the CPU; critically, the value in `trapframe->epc` is restored to the program counter (PC) when `sret` executes, causing the CPU to jump back to that address and resume execution as if the interrupt had never happened.

We can hook directly into this path: on each timer interrupt, increment the process's `ticks` counter and check whether it has reached the configured `interval`. Once it does, reset `ticks`, save a copy of the current `trapframe`, and overwrite `trapframe->epc` with the address of the alarm `handler`. When `sret` returns to user space, the CPU automatically jumps into the handler instead of the interrupted instruction. Once the handler completes and invokes `sigreturn()`, the kernel restores the saved `trapframe`, returning execution to the original interrupted function.

> Prevent re-entrant calls to the handler----if a handler hasn't returned yet, the kernel shouldn't call it again. test2 tests this.

Because the kernel must not invoke the handler again while a previous invocation is still running, we also need a status field on the process to track whether the handler is currently active.

With the design clear, start by extending `struct proc` in `kernel/proc.h`:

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
  struct context context;      // swtch() here to run process
  struct file *ofile[NOFILE];  // Open files
  struct inode *cwd;           // Current directory
  char name[16];               // Process name (debugging)

  // alarm/interval
  struct trapframe *save;
  int ticks;
  int interval;
  int alarm_state;
  void *handler;
};
```

Here, `save` holds a full copy of the process's `trapframe`, `ticks` counts the elapsed timer ticks, `interval` stores the user-configured alarm period, `handler` stores the alarm handler's address, and `alarm_state` tracks whether the handler is currently running.

Next, update `allocproc()` and `freeproc()` in `kernel/proc.c` to initialize and clean up these new fields: zero out all the alarm fields, and allocate and free `save` in the same way as `trapframe`:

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

  // Allocate a trapframe page.
  if((p->save = (struct trapframe *)kalloc()) == 0){
    freeproc(p);
    release(&p->lock);
    return 0;
  }

  // init the value for alarm
  p->ticks = 0;
  p->interval = 0;
  p->handler = 0;
  p->alarm_state = 0;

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
  if(p->save)
    kfree((void*)p->save);
  p->save = 0;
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
  p->ticks = 0;
  p->interval = 0;
  p->handler = 0;
  p->alarm_state = 0;
}
```

Next, implement `sys_sigalarm()` in `kernel/sysproc.c` to store the user-supplied tick interval and handler address in the process's `interval` and `handler` fields. Note that we use `argint()` and `argaddr()` to retrieve the user arguments passed to the system call:

```c
uint64
sys_sigalarm(void)
{
  int n;
  uint64 h;

  argint(0, &n); // get interval
  argaddr(1, &h); // get handler

  struct proc *p = myproc();
  p->ticks = 0; // reset the ticks
  p->interval = n;
  p->handler = (void*)h;

  return 0;
}
```

Then update `usertrap()` in `kernel/trap.c`:

```c
uint64
usertrap(void)
{
  int which_dev = 0;

  if((r_sstatus() & SSTATUS_SPP) != 0)
    panic("usertrap: not from user mode");

  // send interrupts and exceptions to kerneltrap(),
  // since we're now in the kernel.
  w_stvec((uint64)kernelvec);  //DOC: kernelvec

  struct proc *p = myproc();
  
  // save user program counter.
  p->trapframe->epc = r_sepc();
  
  if(r_scause() == 8){
    // system call

    if(killed(p))
      kexit(-1);

    // sepc points to the ecall instruction,
    // but we want to return to the next instruction.
    p->trapframe->epc += 4;

    // an interrupt will change sepc, scause, and sstatus,
    // so enable only now that we're done with those registers.
    intr_on();

    syscall();
  } else if((which_dev = devintr()) != 0){
    // ok
  } else if((r_scause() == 15 || r_scause() == 13) &&
            vmfault(p->pagetable, r_stval(), (r_scause() == 13)? 1 : 0) != 0) {
    // page fault on lazily-allocated page
  } else {
    printf("usertrap(): unexpected scause 0x%lx pid=%d\n", r_scause(), p->pid);
    printf("            sepc=0x%lx stval=0x%lx\n", r_sepc(), r_stval());
    setkilled(p);
  }

  if(killed(p))
    kexit(-1);

  // give up the CPU if this is a timer interrupt.
  if(which_dev == 2){
    if(p->interval != 0){
      p->ticks = p->ticks + 1;
      // achieve the interval & the alarm function is not running
      if(p->ticks >= p->interval && p->alarm_state == 0){
        p->ticks = 0;
        // save the entire trapframe
        *p->save = *p->trapframe;
        p->trapframe->epc = (uint64)p->handler;
        p->alarm_state = 1;
      }
    }
    yield();
  }

  prepare_return();

  // the user page table to switch to, for trampoline.S
  uint64 satp = MAKE_SATP(p->pagetable);

  // return to trampoline.S; satp value in a0.
  return satp;
}
```

The new logic lives inside the `if(which_dev == 2)` timer-interrupt branch: first check whether an alarm `interval` is set, and if so, increment `ticks` on each timer interrupt. Once `ticks` reaches `interval` and the alarm handler is not already running (`alarm_state == 0`), reset `ticks`, copy the full `trapframe` into `save`, overwrite `trapframe->epc` with the handler's address, and set `alarm_state = 1` so execution jumps directly into the handler upon returning to user space.

When the handler finishes, it invokes `sigreturn()`. In `sys_sigreturn()`, we clear `alarm_state` and restore the saved `trapframe`:

```c
uint64
sys_sigreturn(void)
{
  struct proc *p = myproc();

  p->alarm_state = 0;
  *p->trapframe = *p->save;

  return p->trapframe->a0;
}
```

> Make sure to restore a0. sigreturn is a system call, and its return value is stored in a0.

Returning `p->trapframe->a0` directly preserves the original `a0` value from the restored `trapframe` (since the syscall path writes `sys_sigreturn()`'s return value into `a0`).

## Lab 4 Full Test

After completing all exercises, run the full Lab 4 grading script to verify correctness:

```sh
./grade-lab-traps
```

![2026-07-10 19.36.21](./2026-07-10%2019.36.21.png)
