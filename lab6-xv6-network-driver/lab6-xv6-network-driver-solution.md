# Lab 6 Report

[English](./lab6-xv6-network-driver-solution.md) · [中文](./lab6-xv6-network-driver-solution-zh.md)

**Overview:** Implement the E1000 TX/RX driver paths and complete the UDP receive path (`ip_rx`, `sys_recv`, `sys_bind`) in xv6's network stack.

**Difficulty:** `part one: nic` · `part two: udp receive`

The networking chapter is fairly self-contained and feels quite different from the earlier OS labs: networking comes with many established conventions and implementation details, and it has little to do with memory management or page tables. Experience and intuition built up in previous labs don't carry over as much here, though this lab is still well worth completing.

## Part One: NIC

This part requires implementing two functions in `kernel/e1000.c`: `e1000_transmit()` and `e1000_recv()`. When `net.c` calls `e1000_transmit()`, it passes a buffer already allocated via `kalloc()` containing the data to send. On the receive side, `e1000_recv()` handles incoming packets written directly into memory buffers by the NIC via DMA and managed through a receive ring (RX ring).

### Implementing `e1000_transmit()`

Start by understanding the `TDT` register and the `DD` status bit.

```c
regs[E1000_TDLEN] = sizeof(tx_ring);
regs[E1000_TDH] = regs[E1000_TDT] = 0;
```

Looking at `e1000_dev.h`, `E1000_TDT` (Transmit Descriptor Tail) points to the next available slot in the transmit ring. At initialization, `TDT` is set to 0, meaning the ring is completely empty and index 0 is ready for use.

```c
for (i = 0; i < TX_RING_SIZE; i++) {
  tx_ring[i].status = E1000_TXD_STAT_DD;
  tx_ring[i].addr = 0;
}
```

The `E1000_TXD_STAT_DD` bit in the `status` field is initialized to 1, indicating that the slot is free and ready to accept new data. A value of 0 means the slot is currently in use.

We also need a separate array of the same size as `tx_ring` to track the buffer pointer associated with each slot, so we can free the previous buffer once its transmission completes:

```c
static char *tx_bufs[TX_RING_SIZE];
```

Before coding, trace through the full flow: when a packet arrives to transmit, read `TDT` to find the next available slot in the ring and check its `DD` status bit to see if it is writable. If the ring is full, return an error. Otherwise, populate the descriptor, clear `status` to 0 to mark the slot as in use, and update `TDT`.

Note: we also need to set two flags in `cmd`: `E1000_TXD_CMD_EOP` marks this descriptor as the last one for the packet, and `E1000_TXD_CMD_RS` tells the NIC to write status back to the descriptor once transmission finishes (setting the `DD` bit back to 1).

Here is the complete `e1000_transmit` implementation:

```c
int
e1000_transmit(char *buf, int len)
{
  //
  // Your code here.
  //
  // buf contains an ethernet frame; program it into
  // the TX descriptor ring so that the e1000 sends it. Stash
  // a pointer so that it can be freed after send completes.
  //
  // return 0 on success.
  // return -1 on failure (e.g., there is no descriptor available)
  // so that the caller knows to free buf.
  //
  acquire(&e1000_lock);
  uint32 tail = regs[E1000_TDT];
  if(!(tx_ring[tail].status & E1000_TXD_STAT_DD)){
    release(&e1000_lock);
    return -1;
  }

  if(tx_bufs[tail] != 0){
    kfree(tx_bufs[tail]);
  }

  tx_ring[tail].status = 0;
  tx_ring[tail].addr   = (uint64) buf;
  tx_ring[tail].length = len;
  tx_ring[tail].cmd    = E1000_TXD_CMD_EOP | E1000_TXD_CMD_RS;
  
  tx_bufs[tail] = buf;

  regs[E1000_TDT] = (tail + 1) % TX_RING_SIZE;
  
  release(&e1000_lock);
  return 0;
}
```

That completes `e1000_transmit()`. Following the lab instructions, open two terminals: run `python3 nettest.py txone` in one, and boot xv6 with `make qemu` in the other and run `nettest txone` to send a packet.

On success, the host terminal prints `txone: OK`, and running `tcpdump -XXnr packets.pcap` shows the 5-byte UDP packet sent to `10.0.2.2` (`10.0.2.15.2003 > 10.0.2.2.<port>: UDP, length 5`, payload `txone`). *(Note: an `rxone` capture screenshot was previously duplicated here by mistake and has been removed; the `txone` screenshot is to be re-captured.)*

### Implementing `e1000_recv()`

```c
regs[E1000_RDT] = RX_RING_SIZE - 1;
```

Notice that `RDT` is initialized to `RX_RING_SIZE - 1` rather than `0`, so we must add 1 modulo `RX_RING_SIZE` to get the first descriptor ready to read. The lab hint calls this out explicitly:

> First ask the E1000 for the ring index at which the next waiting received packet (if any) is located, by fetching the E1000_RDT register and adding one modulo RX_RING_SIZE.

Likewise, `status` defaults to 0 at initialization: `status = 0` means the NIC has not written data into that buffer yet (so it is not readable), whereas `DD = 1` means a packet has been written and is ready to read.

> The e1000 can deliver more than one packet per interrupt.

As the hint notes, a single interrupt can deliver multiple packets, so we use a `while` loop to keep stepping through the ring until no new packets remain.

Putting the flow together: when `e1000_recv()` is called, start from `(RDT + 1) % RX_RING_SIZE`, checking `status` against `E1000_RXD_STAT_DD` with a bitwise AND (this slot was previously left at `status = 0` so the NIC could write incoming data into it). Inside the `while` loop, pass each received packet to `net_rx()`, allocate a fresh buffer with `kalloc()` for the descriptor (and clear its fields), reset `status` back to 0, and update `RDT` and `tail` to advance one step around the ring.

```c
static void
e1000_recv(void)
{
  //
  // Your code here.
  //
  // Check for packets that have arrived from the e1000
  // Create and deliver a buf for each packet (using net_rx()).
  //
  acquire(&e1000_lock);
  uint32 tail = (regs[E1000_RDT] + 1) % RX_RING_SIZE;
  int has_packet = rx_ring[tail].status & E1000_RXD_STAT_DD;
  release(&e1000_lock);

  while(has_packet){
    // the net_rx will do the kfree, we donot need to do it manually
    net_rx((char*)rx_ring[tail].addr, rx_ring[tail].length);

    acquire(&e1000_lock);
    rx_ring[tail].addr = (uint64) kalloc();
    rx_ring[tail].length = 0;
    rx_ring[tail].csum = 0;
    // clear the DD status
    rx_ring[tail].status = 0;
    // also update the RDT
    regs[E1000_RDT] = tail;
    // move to handle the next on the ring
    tail = (tail + 1) % RX_RING_SIZE;
    has_packet = rx_ring[tail].status & E1000_RXD_STAT_DD;
    release(&e1000_lock);
  }
}
```

That wraps up the receive path. Following the lab instructions again, test it with two terminals: boot xv6 with `make qemu` in one, and run `python3 nettest.py rxone` in the other to send a packet to xv6. Once the packet arrives, xv6 automatically reports that reception succeeded:

![2026-07-12 16.42.27](./2026-07-12%2016.42.27.png)

![2026-07-12 16.42.48](./2026-07-12%2016.42.48.png)

Then run `tcpdump -XXnr packets.pcap` in another terminal. Output like the following confirms reception worked as well:

![2026-07-12 16.42.41](./2026-07-12%2016.42.41.png)

## Part Two: UDP Receive

This part adds support for handling UDP packets in xv6's network stack.

Three main functions are involved: `ip_rx()`, `sys_recv()`, and `sys_bind()`:

- `sys_bind` handles initialization and port binding.
- `ip_rx` checks whether an incoming packet is UDP, verifies that its destination port matches a bound port, and enqueues the packet's data.
- `sys_recv` runs on the user-process side, dequeues packets placed by `ip_rx`, and copies them out to the current `proc`'s user memory.

### Data Structures

As usual, start with the simplest piece: initialization. In `kernel/net.h`, define `UDP_MAXPAYLOAD`, `struct udp_pkt`, and `struct binding` to track bound ports and each port's receive ring queue:

```c
#define UDP_MAXPAYLOAD 2048

struct udp_pkt {
  uint32 sip;
  uint16 sport; // source port
  uint16 dport; // destination port
  uint16 ulen;  // length, including udp header, not including IP header
  char payload[UDP_MAXPAYLOAD]; 
  uint16 sum;   // checksum
};

// system bind constant

#define MAX_PORTS 32
#define MAX_QUEUE 16

struct binding {
  int in_use;
  int port;
  struct udp_pkt queue[MAX_QUEUE];
  int head;
  int count;
};
```

Here `struct udp_pkt` is adapted from `struct udp` with two extra fields: `sip` (source IP address) and a fixed-size `payload[UDP_MAXPAYLOAD]` array for the UDP payload (excluding Ethernet, IP, and UDP headers; note that `ip_rx()` stores the payload-only length in `ulen`).

### `sys_bind`

Declare the global static-storage array `bindings[MAX_PORTS]` directly in `kernel/net.c` (embedding each port's ring buffer inside the array) and implement `sys_bind` to bind ports:

```c
// the port list for binding
struct binding bindings[MAX_PORTS];

static struct spinlock netlock;

void
netinit(void)
{
  initlock(&netlock, "netlock");
}


//
// bind(int port)
// prepare to receive UDP packets address to the port,
// i.e. allocate any queues &c needed.
//
uint64
sys_bind(void)
{
  int port;
  argint(0, &port);

  acquire(&netlock);
  for(int i = 0; i < MAX_PORTS; i++){
    if(bindings[i].in_use == 0){
      bindings[i].port = port;
      bindings[i].head = 0;
      bindings[i].count = 0;
      bindings[i].in_use = 1;
      release(&netlock);
      return 0;
    }
  }

  release(&netlock);
  return -1;
}
```

### `ip_rx`

The overall logic in `kernel/net.c`: parse the packet into its header structs and check whether it is a UDP packet (we only handle UDP). Then scan `bindings` for a matching bound port, find the next available slot in that port's embedded ring queue, fill in the packet fields, and copy the payload directly into the ring slot with `memmove()`. Once `head` and `count` are updated in the binding entry, call `wakeup` to wake any waiting process so user-side `sys_recv` can proceed. (What `wakeup` targets is explained in `sys_recv` below.) Finally, `ip_rx()` frees the received DMA buffer with `kfree(buf)` (while `net_rx()` frees non-ARP/IP buffers)—with no extra `kalloc()` inside `ip_rx()`.

```c
void
ip_rx(char *buf, int len)
{
  // don't delete this printf; make grade depends on it.
  static int seen_ip = 0;
  if(seen_ip == 0)
    printf("ip_rx: received an IP packet\n");
  seen_ip = 1;

  // get the header information
  struct ip  *ip  = (struct ip *) (buf + sizeof(struct eth));
  struct udp *udp = (struct udp *) ((char *)ip + sizeof(struct ip));

  // only handle udp request
  if(ip->ip_p == IPPROTO_UDP){
    uint16 dport = ntohs(udp->dport);
    uint16 sport = ntohs(udp->sport);
    uint32 srcip = ntohl(ip->ip_src);

    acquire(&netlock);
    for(int i = 0; i < MAX_PORTS; i++){
      // find the correct port
      if(dport == bindings[i].port && bindings[i].in_use == 1){
        // get the payload and len
        char *payload = (char *)udp + sizeof(struct udp);
        int payload_len = ntohs(udp->ulen) - sizeof(struct udp);

        if(bindings[i].count < MAX_QUEUE){
          // create new udp package
          // add it to the bindings queue
          struct udp_pkt *p = &bindings[i].queue[bindings[i].head];
          p->sip = srcip;
          p->sport = sport;
          p->ulen = payload_len;
          memmove(p->payload, payload, payload_len);

          // update the states
          bindings[i].head = (bindings[i].head + 1) % MAX_QUEUE;
          bindings[i].count++;

          wakeup(&bindings[i]);
        }
        break;
      }
    }
    release(&netlock);
  }

  // free the buf space
  kfree(buf);
  return;
}
```

### `sys_recv`

`sys_recv` (in `kernel/net.c`) copies the source IP, source port (`sport`), and payload (up to `maxlen` bytes) to user space and returns the number of bytes copied, or blocks if no packet is available yet. Its user-space declaration in `user/user.h` (parameters: `dport, src, sport, buf, maxlen`) is:

```c
int recv(uint16, uint32*, uint16*, char *, uint32);
```

As the lab instructions specify:

> This system call returns the payload of a UDP packet that arrives with destination port dport.

Here is the implementation. Note that `sys_recv` only needs to return after receiving **one** UDP packet, so aside from the `while` loop used to wait for data, no other receive loop is needed:

```c
uint64
sys_recv(void)
{
  int dport;
  uint64 srcaddr;   // user address for int *src
  uint64 sportaddr; // user address for short *sport
  uint64 bufaddr;   // user address for char *buf
  int maxlen;

  argint(0, &dport);
  argaddr(1, &srcaddr);
  argaddr(2, &sportaddr);
  argaddr(3, &bufaddr);
  argint(4, &maxlen);

  acquire(&netlock);
  for(int i=0; i<MAX_PORTS; i++){
    if(bindings[i].port == dport && bindings[i].in_use == 1){
      while(bindings[i].count == 0){
        // waiting for the data comes in
        sleep(&bindings[i], &netlock);
      }

      // already have some data
      int head = bindings[i].head;
      int count = bindings[i].count;
      int index = (head - count + MAX_QUEUE) % MAX_QUEUE;

      struct udp_pkt *p = &bindings[i].queue[index];
      char* payload = p->payload;
      int len = (int)p->ulen;
      len = maxlen >= len ? len : maxlen;

      bindings[i].count--;
      release(&netlock);

      // use copyout to copy the entire payload data
      // copyout

      struct proc *pr = myproc();

      copyout(pr->pagetable, srcaddr, (char *)&p->sip, sizeof(p->sip));
      copyout(pr->pagetable, sportaddr, (char *)&p->sport, sizeof(p->sport));
      copyout(pr->pagetable, bufaddr, payload, len);
      
      return len;
    }
  }
  release(&netlock);
  return -1;
}
```

We retrieve the user-supplied arguments with `argint` and `argaddr`, then scan `bindings` for the matching port. If no data has arrived yet, we call `sleep(&bindings[i], &netlock)` to block until a packet comes in; this is the exact channel that `ip_rx` wakes with `wakeup`. Once woken, we compute the slot index from `head` and `count`, extract the payload from the ring queue, update the queue state, and use `copyout` to copy the data into the user process's memory.

Also watch out for `maxlen`: cap the copy length to the smaller of the available payload length and the caller's `maxlen` before calling `copyout`.

Don't forget to add `sys_unbind` as well. Although the lab notes that unbind is not graded and omitting it will not affect the score, we still include it for a complete solution:

```c
uint64
sys_unbind(void)
{
  int port;
  argint(0, &port);

  acquire(&netlock);
  for (int i = 0; i < MAX_PORTS; i++) {
    if (bindings[i].port == port && bindings[i].in_use == 1) {
      bindings[i].in_use = 0;
      break;
    }
  }
  release(&netlock);

  return 0;
}
```

After finishing Part Two, test it by running `python3 nettest.py grade` in one terminal and `nettest grade` inside xv6 in another. If everything is working, the first window (running Python outside xv6) should show:

![2026-07-12 19.28.07](./2026-07-12%2019.28.07.png)

In the xv6 window, you should see:

![2026-07-12 19.28.03](./2026-07-12%2019.28.03.png)

These results confirm that the implementation is working properly.

## Lab 6 Full Test

After completing all exercises, run the following command to test all of Lab 6 and verify correctness:

```sh
./grade-lab-net
```

![2026-07-12 19.49.15](./2026-07-12%2019.49.15.png)
