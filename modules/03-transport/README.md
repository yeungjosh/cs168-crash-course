# Module 3: Transport Layer

## Overview
Transport layer provides end-to-end communication between applications. Key protocols: TCP (reliable, ordered) and UDP (best effort).

## Key Concepts

### 1. Transport Layer Basics

**Role**:
- Multiplexing/demultiplexing (ports)
- Reliable delivery (TCP)
- Congestion control (TCP)
- Flow control (TCP)

**UDP vs TCP**:
```
UDP: Fast, unreliable, connectionless
- DNS queries
- Video streaming
- Gaming

TCP: Reliable, ordered, connection-oriented
- Web (HTTP)
- Email
- File transfer
```

### 2. Reliable Delivery

**Challenges**:
- Packets can be lost
- Packets can be corrupted
- Packets can arrive out of order
- Packets can be duplicated

**Solution: Automatic Repeat Request (ARQ)**

#### Stop-and-Wait ARQ

```python
def sender_stop_and_wait(packets):
    for packet in packets:
        while True:
            send(packet)
            start_timer()

            ack = wait_for_ack(timeout=1.0)
            if ack and ack.seq_num == packet.seq_num:
                break  # Success, move to next packet
            # Timeout or wrong ACK: retransmit

def receiver_stop_and_wait():
    expected_seq = 0
    while True:
        packet = receive()

        if packet.seq_num == expected_seq and not corrupted(packet):
            deliver_to_app(packet.data)
            send_ack(expected_seq)
            expected_seq = 1 - expected_seq  # Toggle 0/1
        else:
            send_ack(1 - expected_seq)  # Request retransmission
```

**Problem**: Low throughput (wait for ACK before sending next packet)

#### Go-Back-N

Multiple packets in flight (sliding window):
```python
class GoBackNSender:
    def __init__(self, window_size):
        self.window_size = window_size
        self.base = 0  # Oldest unacked packet
        self.next_seq = 0  # Next packet to send
        self.buffer = []

    def send_packets(self):
        # Send all packets in window
        while self.next_seq < self.base + self.window_size:
            if self.next_seq < len(self.buffer):
                send(self.buffer[self.next_seq])
                self.next_seq += 1
            else:
                break

        start_timer(self.base)

    def receive_ack(self, ack_num):
        if ack_num >= self.base:
            self.base = ack_num + 1
            cancel_timer()
            if self.base < self.next_seq:
                start_timer(self.base)

    def timeout(self):
        # Retransmit all packets from base
        self.next_seq = self.base
        self.send_packets()
```

**Problem**: Retransmits entire window on single loss

#### Selective Repeat

Only retransmit lost packets:
```python
class SelectiveRepeatSender:
    def __init__(self, window_size):
        self.window_size = window_size
        self.base = 0
        self.next_seq = 0
        self.buffer = []
        self.acked = {}  # Track individual ACKs
        self.timers = {}  # Per-packet timers

    def send_packet(self, seq):
        send(self.buffer[seq])
        start_timer(seq, timeout=1.0)

    def receive_ack(self, ack_num):
        if ack_num >= self.base:
            self.acked[ack_num] = True
            cancel_timer(ack_num)

            # Slide window
            while self.base in self.acked:
                del self.acked[self.base]
                self.base += 1

    def timeout(self, seq):
        # Retransmit only this packet
        self.send_packet(seq)
```

### 3. TCP Deep Dive

**TCP Header**:
```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|          Source Port          |       Destination Port        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                        Sequence Number                        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                    Acknowledgment Number                      |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  Data |           |U|A|P|R|S|F|                               |
| Offset| Reserved  |R|C|S|S|Y|I|            Window             |
|       |           |G|K|H|T|N|N|                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

**Key Fields**:
- **Sequence Number**: Byte offset of data
- **ACK Number**: Next expected byte
- **Window**: Flow control (receiver buffer space)
- **Flags**: SYN, ACK, FIN, RST

**TCP Connection Setup (3-way handshake)**:
```python
def tcp_client_connect(server_addr):
    # 1. Client sends SYN
    seq_client = random.randint(0, 2**32)
    send_tcp(server_addr, flags='SYN', seq=seq_client)

    # 2. Server responds SYN-ACK
    syn_ack = receive()
    seq_server = syn_ack.seq
    assert syn_ack.flags == 'SYN|ACK'
    assert syn_ack.ack == seq_client + 1

    # 3. Client sends ACK
    send_tcp(server_addr, flags='ACK', seq=seq_client+1, ack=seq_server+1)

    # Connection established!
    return Connection(seq_client+1, seq_server+1)
```

**Fast Retransmit**: Don't wait for timeout
```python
def handle_ack(ack_num):
    if ack_num > send_base:
        # New data acknowledged
        send_base = ack_num
        duplicate_acks = 0
    else:
        # Duplicate ACK
        duplicate_acks += 1

        if duplicate_acks == 3:
            # Fast retransmit
            retransmit(ack_num)
            duplicate_acks = 0
```

### 4. Congestion Control

**Goal**: Avoid overwhelming network

**TCP's Approach**: Adjust sending rate based on packet loss

#### AIMD (Additive Increase, Multiplicative Decrease)

```python
class TCPCongestionControl:
    def __init__(self):
        self.cwnd = 1  # Congestion window (in MSS)
        self.ssthresh = 64  # Slow start threshold
        self.state = 'slow_start'

    def on_ack_received(self):
        if self.state == 'slow_start':
            # Exponential growth
            self.cwnd += 1

            if self.cwnd >= self.ssthresh:
                self.state = 'congestion_avoidance'

        elif self.state == 'congestion_avoidance':
            # Linear growth: increase by 1 MSS per RTT
            self.cwnd += 1.0 / self.cwnd

    def on_timeout(self):
        # Multiplicative decrease
        self.ssthresh = self.cwnd / 2
        self.cwnd = 1
        self.state = 'slow_start'

    def on_triple_duplicate_ack(self):
        # Fast recovery
        self.ssthresh = self.cwnd / 2
        self.cwnd = self.ssthresh + 3
        self.state = 'fast_recovery'

# Simulation
tcp = TCPCongestionControl()
for i in range(100):
    tcp.on_ack_received()
    if i % 20 == 19:  # Simulate loss every 20 ACKs
        tcp.on_timeout()
    print(f"Round {i}: cwnd={tcp.cwnd:.2f}, state={tcp.state}")
```

**TCP Variants**:
- **Reno**: Fast retransmit + fast recovery
- **Cubic**: Better for high-bandwidth networks
- **BBR**: Measures bottleneck bandwidth

### 5. Throughput Modeling

**TCP Throughput Formula**:
```
Throughput ≈ (C * MSS) / (RTT * √p)

Where:
- C: Constant (~1.22 for TCP)
- MSS: Maximum segment size (bytes)
- RTT: Round-trip time
- p: Packet loss rate
```

**Python Calculator**:
```python
import math

def tcp_throughput(mss, rtt, loss_rate):
    """
    Calculate TCP throughput in bytes/sec

    Args:
        mss: Maximum segment size (bytes)
        rtt: Round-trip time (seconds)
        loss_rate: Packet loss rate (0-1)

    Returns:
        Throughput in bytes/sec
    """
    C = 1.22
    return (C * mss) / (rtt * math.sqrt(loss_rate))

# Example: 1500 byte MSS, 100ms RTT, 0.01% loss
throughput = tcp_throughput(1500, 0.1, 0.0001)
print(f"Throughput: {throughput / 1_000_000:.2f} MB/s")  # ~1.83 MB/s
```

**Key Insight**: Loss rate has huge impact (square root in denominator)

### 6. Flow Control

**Problem**: Sender overwhelms slow receiver

**Solution**: Sliding window based on receiver buffer

```python
class FlowControl:
    def __init__(self, buffer_size):
        self.buffer_size = buffer_size
        self.buffer = bytearray(buffer_size)
        self.next_byte = 0  # Next byte to read from buffer

    def get_advertised_window(self):
        """How much space left in buffer"""
        return self.buffer_size - len(self.buffer)

    def send_ack(self):
        window = self.get_advertised_window()
        send_tcp(flags='ACK', ack=self.next_byte, window=window)

class Sender:
    def __init__(self):
        self.last_byte_sent = 0
        self.last_byte_acked = 0
        self.receiver_window = 65535  # Receiver's advertised window

    def send_data(self, data):
        # Can't send beyond receiver's window
        max_send = self.last_byte_acked + self.receiver_window

        if self.last_byte_sent < max_send:
            send(data)
            self.last_byte_sent += len(data)

    def on_ack(self, ack_packet):
        self.last_byte_acked = ack_packet.ack
        self.receiver_window = ack_packet.window
```

## Practice Problems

### Problem 1: Stop-and-Wait Efficiency
Link: 1 Gbps, RTT: 30ms, Packet size: 1500 bytes

Calculate utilization.

<details>
<summary>Solution</summary>

```
Transmission time = Packet size / Bandwidth
                  = (1500 * 8 bits) / (1 * 10^9 bps)
                  = 12 μs

Utilization = Transmission time / (Transmission time + RTT)
            = 12 μs / (12 μs + 30,000 μs)
            = 0.0004 = 0.04%
```

**Terrible!** Need pipelining (Go-Back-N or Selective Repeat).
</details>

### Problem 2: TCP Handshake
Client sends SYN with seq=100. Server responds with seq=500, ack=101.
What does client send next?

<details>
<summary>Solution</summary>

Client sends: **seq=101, ack=501, flags=ACK**

Explanation:
- Client's next seq = 101 (server acked 101)
- Client acks server's seq+1 = 501
- No SYN flag (already syn'd)
</details>

### Problem 3: Congestion Window
TCP in slow start, cwnd=16, ssthresh=32.
After 1 RTT of successful ACKs, what is cwnd?

<details>
<summary>Solution</summary>

**cwnd = 32**

In slow start, cwnd doubles each RTT: 16 → 32.
Now cwnd == ssthresh, switch to congestion avoidance.
</details>

### Problem 4: Throughput Calculation
MSS=1500 bytes, RTT=100ms, loss rate=1%.
Calculate throughput.

<details>
<summary>Solution</summary>

```python
C = 1.22
MSS = 1500
RTT = 0.1
p = 0.01

Throughput = (1.22 * 1500) / (0.1 * sqrt(0.01))
           = 1830 / (0.1 * 0.1)
           = 1830 / 0.01
           = 183,000 bytes/sec
           = 1.46 Mbps
```
</details>

### Problem 5: Window Calculation
Bandwidth = 10 Mbps, RTT = 80ms
What window size (bytes) to fully utilize link?

<details>
<summary>Solution</summary>

**Bandwidth-Delay Product**:
```
BDP = Bandwidth × RTT
    = (10 * 10^6 bits/s) × (0.08 s)
    = 800,000 bits
    = 100,000 bytes
    = ~98 KB
```

Need **98 KB window** to keep pipe full.
</details>

## Key Takeaways

1. **Reliability**: Sequence numbers, ACKs, timeouts, retransmission
2. **ARQ Protocols**: Stop-and-Wait → Go-Back-N → Selective Repeat
3. **TCP**: Connection-oriented, reliable, ordered, congestion controlled
4. **Congestion Control**: AIMD (slow start + congestion avoidance)
5. **Flow Control**: Sliding window based on receiver buffer
6. **Throughput**: Limited by loss rate, RTT, and window size

## Code Exercise

**Implement simple reliable transport**:
```python
# Exercise: Complete this selective repeat implementation
class ReliableTransport:
    def __init__(self, window_size=10):
        self.window_size = window_size
        self.send_base = 0
        self.next_seq = 0
        self.acked = set()

    def send(self, data):
        # TODO: Implement windowed sending
        pass

    def receive_ack(self, ack_num):
        # TODO: Handle ACK and slide window
        pass

    def timeout(self, seq_num):
        # TODO: Retransmit lost packet
        pass
```

## Resources

- Textbook: [Transport chapters](https://textbook.cs168.io)
- RFC 793: TCP specification
- [TCP Illustrated](http://www.tcpipguide.com/free/t_TCPOperationalOverviewandtheTCPFiniteStateMachineF-2.htm)
