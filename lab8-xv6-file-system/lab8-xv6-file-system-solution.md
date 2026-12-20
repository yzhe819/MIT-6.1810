# Lab 8 Report

[English](./lab8-xv6-file-system-solution.md) · [中文](./lab8-xv6-file-system-solution-zh.md)

**Overview:** Extend the xv6 file system with doubly-indirect blocks for large files, and implement symbolic links (`symlink`) along with `open()` follow/no-follow semantics.

**Difficulty:** `large files` (hard) · `symbolic links` (moderate)

## Large Files (hard)

This part adds large-file support to xv6. Currently, each inode holds 12 direct block numbers and 1 singly-indirect block number. Because a singly-indirect block points to 256 block numbers, a file can span at most `12 + 256 = 268` blocks.

The goal is to reduce the direct blocks from 12 to 11 and repurpose the freed slot as a doubly-indirect block: it points to 256 singly-indirect blocks, each of which points to 256 data blocks (two levels of indirection). That raises the maximum file size to `11 + 256 + 256*256 = 65803` blocks.

Following the lab hints, start by updating the inode block-count definitions in `kernel/fs.h`. To keep the math clean, add `NDOUBLYINDIRECT` so `MAXFILE` directly computes the new maximum file size, and update `struct dinode` alongside it, since its `addrs[]` array size depends on `NDIRECT`:

```c
#define NDIRECT 11
#define NINDIRECT (BSIZE / sizeof(uint)) // 1024/4 = 256
#define NDOUBLYINDIRECT (NINDIRECT * NINDIRECT) // 256*256 = 65536
#define MAXFILE (NDIRECT + NINDIRECT + NDOUBLYINDIRECT)

// On-disk inode structure
struct dinode {
  short type;           // File type
  short major;          // Major device number (T_DEVICE only)
  short minor;          // Minor device number (T_DEVICE only)
  short nlink;          // Number of links to inode in file system
  uint size;            // Size of file (bytes)
  uint addrs[NDIRECT+2];   // Data block addresses
};
```

Don't forget to update the in-memory `struct inode` in `kernel/file.h` to match, or accessing `ip->addrs[NDIRECT + 1]` will overflow `addrs[]`:

```c
// in-memory copy of an inode
struct inode {
  uint dev;           // Device number
  uint inum;          // Inode number
  int ref;            // Reference count
  struct sleeplock lock; // protects everything below here
  int valid;          // inode has been read from disk?

  short type;         // copy of disk inode
  short major;
  short minor;
  short nlink;
  uint size;
  uint addrs[NDIRECT+2];
};
```

Next is `bmap()` in `kernel/fs.c`, which maps a file's logical block number to its disk block number—the core function to update in this exercise:

```c
static uint
bmap(struct inode *ip, uint bn)
{
  uint addr, *a;
  struct buf *bp;

  if(bn < NDIRECT) {
    if((addr = ip->addrs[bn]) == 0) {
      addr = balloc(ip->dev);
      if(addr == 0)
        return 0;
      ip->addrs[bn] = addr;
    }
    return addr;
  }
  bn -= NDIRECT;

  if(bn < NINDIRECT) {
    // Load indirect block, allocating if necessary.
    if((addr = ip->addrs[NDIRECT]) == 0) {
      addr = balloc(ip->dev);
      if(addr == 0)
        return 0;
      ip->addrs[NDIRECT] = addr;
    }
    bp = bread(ip->dev, addr);
    a = (uint*)bp->data;
    if((addr = a[bn]) == 0) {
      addr = balloc(ip->dev);
      if(addr) {
        a[bn] = addr;
        log_write(bp);
      }
    }
    brelse(bp);
    return addr;
  }
  bn -= NINDIRECT;

  if(bn < NINDIRECT * NINDIRECT) {
    // calculate the block number for first level
    int index = bn / NINDIRECT;
    // use the reminder to get the item number
    int rem = bn % NINDIRECT;

    // get the last one, 11+1
    if((addr = ip->addrs[NDIRECT + 1]) == 0) {
      addr = balloc(ip->dev);
      if(addr == 0)
        return 0;
      ip->addrs[NDIRECT + 1] = addr;
    }

    bp = bread(ip->dev, addr);
    a = (uint*)bp->data;

    if((addr = a[index]) == 0) {
      addr = balloc(ip->dev);
      if(addr == 0) {
        brelse(bp);
        return 0;
      }
      a[index] = addr;
      log_write(bp);
    }
    brelse(bp);

    bp = bread(ip->dev, addr);
    a = (uint*)bp->data;

    if((addr = a[rem]) == 0) {
      addr = balloc(ip->dev);
      if(addr) {
        a[rem] = addr;
        log_write(bp);
      }
    }
    brelse(bp);

    return addr;
  }

  panic("bmap: out of range");
}
```

This follows the same pattern as the existing direct and singly-indirect branches: first determine which range the logical block number falls into. If it lies beyond the direct and singly-indirect blocks (past `11 + 256`), it maps through the new doubly-indirect block. By that point, `bn` has already had `NDIRECT` and `NINDIRECT` subtracted (giving the relative offset within the doubly-indirect region), so integer division (`bn / NINDIRECT`) selects the singly-indirect block and the remainder (`bn % NINDIRECT`) gives the entry index within that block. Walking two levels of indirection requires two `bread()` calls, with error handling and `brelse()` cleanup matching the existing direct and singly-indirect paths.

Don't forget `itrunc()`. While `bmap()` handles block allocation, `itrunc()` handles freeing blocks when a file is deleted or truncated. The lab hints specifically call this out: **`itrunc()` must free all blocks, including the doubly-indirect block**, or `usertests` will leak disk blocks (allocating them without ever reclaiming them until the file system fills up). Alongside the existing direct and singly-indirect cleanup, add a third pass to free every singly-indirect block referenced by the doubly-indirect block along with all of its data blocks:

```c
// Truncate inode (discard contents).
// Caller must hold ip->lock.
void
itrunc(struct inode *ip)
{
  int i, j;
  struct buf *bp;
  struct buf *bp2;
  uint *a;
  uint *a2;

  for(i = 0; i < NDIRECT; i++) {
    if(ip->addrs[i]) {
      bfree(ip->dev, ip->addrs[i]);
      ip->addrs[i] = 0;
    }
  }

  if(ip->addrs[NDIRECT]) {
    bp = bread(ip->dev, ip->addrs[NDIRECT]);
    a = (uint*)bp->data;
    for(j = 0; j < NINDIRECT; j++) {
      if(a[j])
        bfree(ip->dev, a[j]);
    }
    brelse(bp);
    bfree(ip->dev, ip->addrs[NDIRECT]);
    ip->addrs[NDIRECT] = 0;
  }

  if(ip->addrs[NDIRECT + 1]) {
    bp = bread(ip->dev, ip->addrs[NDIRECT + 1]);
    a = (uint*)bp->data;
    for(j = 0; j < NINDIRECT; j++) {
      if(a[j]) {
        bp2 = bread(ip->dev, a[j]);
        a2 = (uint*)bp2->data;
        for(int k = 0; k < NINDIRECT; k++) {
          // clear the all the leaf item
          if(a2[k])
            bfree(ip->dev, a2[k]);
        }
        brelse(bp2);
        bfree(ip->dev, a[j]);
      }
    }
    brelse(bp);
    bfree(ip->dev, ip->addrs[NDIRECT + 1]);
    ip->addrs[NDIRECT + 1] = 0;
  }

  ip->size = 0;
  iupdate(ip);
}
```

> Freeing the doubly-indirect block: first free the data blocks inside each singly-indirect block, then free the singly-indirect blocks themselves, and finally free the doubly-indirect block itself.

Once that is in place, run `bigfile` to verify large-file support. You should see output similar to the following:

![2026-07-18 17.36.08](./2026-07-18%2017.36.08.png)

## Symbolic Links (moderate)

The second part adds symbolic links as a new file type in xv6. Rather than storing normal file data, a symbolic link points to another target path; when opened, the kernel resolves that target path and opens the underlying file instead. A symbolic link can be created even if its target does not yet exist—the kernel only returns an error if the target is still missing when the link is actually opened.

First, define the new file type in `kernel/stat.h`:

```c
#define T_DIR     1   // Directory
#define T_FILE    2   // File
#define T_DEVICE  3   // Device
#define T_SYMLINK 4   // Symbolic links
```

Next, wire up the `symlink` system call in `kernel/syscall.h` and `kernel/syscall.c`, following the same steps as in Lab 2.

In `kernel/syscall.h`:

```c
#define SYS_write    16
#define SYS_mknod    17
#define SYS_unlink   18
#define SYS_link     19
#define SYS_mkdir    20
#define SYS_close    21
#define SYS_symlink  22
```

In `kernel/syscall.c`:

```c
extern uint64 sys_link(void);
extern uint64 sys_mkdir(void);
extern uint64 sys_close(void);
extern uint64 sys_symlink(void);

...

[SYS_unlink]    sys_unlink,
[SYS_link]      sys_link,
[SYS_mkdir]     sys_mkdir,
[SYS_close]     sys_close,
[SYS_symlink]   sys_symlink,
};
```

Then expose the system call to user space. In `user/user.h`:

```c
int getpid(void);
char* sys_sbrk(int,int);
int pause(int);
int uptime(void);
int symlink(char *target, char *path);
```

And in `user/usys.pl`:

```perl
entry("dup");
entry("getpid");
entry("sbrk");
entry("pause");
entry("uptime");
entry("symlink");
```

With the syscall scaffolding in place, implement the actual logic in `kernel/sysfile.c`.

`symlink(char *target, char *path)` takes two string arguments, which we fetch via `argstr()`:

```c
uint64
sys_symlink(void)
{
  char target[MAXPATH], path[MAXPATH];
  struct inode* ip;

  if(argstr(0, target, MAXPATH) < 0 || argstr(1, path, MAXPATH) < 0)
    return -1;

  begin_op();

  // create a new inode
  if((ip = create(path, T_SYMLINK, 0, 0)) == 0) {
    end_op();
    return -1;
  }

  if(writei(ip, 0, (uint64)target, 0, strlen(target) + 1) !=
     strlen(target) + 1) {
    iunlockput(ip);
    end_op();
    return -1;
  }

  iunlockput(ip);
  end_op();

  return 0;
}
```

The implementation is straightforward: copy the user-supplied `target` and `path` strings, create a new `T_SYMLINK` inode at `path` with `create()`, and write `target` (including its null terminator `\0`) into the inode's data block with `writei()`. Release the inode with `iunlockput()` at the end, and wrap the entire operation in `begin_op()` / `end_op()` so it executes as a single file-system transaction.

### Modifying `open`

With symlink creation done, the next step is updating `open()` so that when it encounters a symbolic link, it follows the link to its target path and opens the target file instead of the link itself.

`sys_open()` lives in the same file (`kernel/sysfile.c`). Before modifying it, consider an edge case: what happens if symlink `a` points to `b` and `b` points back to `a`? Opening `a` would get stuck in an infinite loop.

The lab hints note this as well: track how many symlinks have been followed with a counter (`depth` here), and return an error once it exceeds a limit (the lab suggests 10 as enough to detect cycles), breaking any potential loop.

Two helper functions do the heavy lifting here:

- `namei(path)`: Resolves a pathname component by component starting from the root (or current working) directory and returns the corresponding inode (unlocked)—effectively translating a filename into an inode.
- `readi(ip, user_dst, dst, off, n)`: Reads `n` bytes from the inode `ip` starting at byte offset `off` into `dst`. The `user_dst` flag indicates whether `dst` is a user-space or kernel-space address; pass `0` here because `target` is a buffer on the kernel stack.

```c
uint64
sys_open(void)
{
  char path[MAXPATH];
  char target[MAXPATH];
  int fd, omode;
  struct file* f;
  struct inode* ip;
  int n;
  int depth = 0;

  argint(1, &omode);
  if((n = argstr(0, path, MAXPATH)) < 0)
    return -1;

  begin_op();

  if(omode & O_CREATE) {
    ip = create(path, T_FILE, 0, 0);
    if(ip == 0) {
      end_op();
      return -1;
    }
  } else {
    if((ip = namei(path)) == 0) {
      end_op();
      return -1;
    }
    ilock(ip);
    if(ip->type == T_DIR && omode != O_RDONLY) {
      iunlockput(ip);
      end_op();
      return -1;
    }

    // symlink file handler
    while(ip->type == T_SYMLINK && !(omode & O_NOFOLLOW)) {
      depth++;

      if(depth > 10) {
        // achieve the system link depth limitation
        iunlockput(ip);
        end_op();
        return -1;
      }

      if(ip->size > MAXPATH)
        return -1;
      
      if(readi(ip, 0, (uint64)target, 0, ip->size) != ip->size) {
        iunlockput(ip);
        end_op();
        return -1;
      }
      iunlockput(ip);

      if((ip = namei(target)) == 0) {
        end_op();
        return -1;
      }

      // add the lock for ip at the end
      ilock(ip);
    }
  }

  if(ip->type == T_DEVICE && (ip->major < 0 || ip->major >= NDEV)) {
    iunlockput(ip);
    end_op();
    return -1;
  }

  if((f = filealloc()) == 0 || (fd = fdalloc(f)) < 0) {
    if(f)
      fileclose(f);
    iunlockput(ip);
    end_op();
    return -1;
  }

  if(ip->type == T_DEVICE) {
    f->type = FD_DEVICE;
    f->major = ip->major;
  } else {
    f->type = FD_INODE;
    f->off = 0;
  }
  f->ip = ip;
  f->readable = !(omode & O_WRONLY);
  f->writable = (omode & O_WRONLY) || (omode & O_RDWR);

  if((omode & O_TRUNC) && ip->type == T_FILE) {
    itrunc(ip);
  }

  iunlock(ip);
  end_op();

  return fd;
}
```

The `while(ip->type == T_SYMLINK && !(omode & O_NOFOLLOW))` loop handles chained symlinks while respecting `O_NOFOLLOW`. If the caller passes `O_NOFOLLOW`, the loop is skipped and `open()` opens the symlink itself. Otherwise, each iteration reads the next target path via `readi()` and resolves it to the next inode via `namei()`, stopping once it reaches a non-symlink file or exceeds the depth limit.

Nearly done—we just need to define the `O_NOFOLLOW` flag in `kernel/fcntl.h`:

```c
#define O_RDONLY  0x000
#define O_WRONLY  0x001
#define O_RDWR    0x002
#define O_CREATE  0x200
#define O_TRUNC   0x400
#define O_NOFOLLOW 0x800
```

The last step is adding the test programs to `Makefile`, after which we can compile and run the tests (I also added a small CLI helper `user/symlink.c` on the `fs` branch for manually creating symlinks from the xv6 shell):

```makefile
ifeq ($(LAB),fs)
UPROGS += \
	$U/_bigfile\
	$U/_symlinktest\
	$U/_symlink
endif
```

Run `symlinktest` to verify the symbolic link implementation. You should see output similar to the following:

![2026-07-18 21.17.20](./2026-07-18%2021.17.20.png)

## Lab 8 Full Test

After completing both parts, run the full Lab 8 grading script to verify correctness:

```sh
./grade-lab-fs
```

![2026-07-18 21.28.28](./2026-07-18%2021.28.28.png)
