# Project 3: Transport Protocol

## Overview

Implement TCP subset in Python: reliable, ordered data delivery without congestion control. 9 stages covering connection management, data transfer, and retransmission.

**Split**: Project 3A (Stages 1-5), Project 3B (Stages 6-9)
**Language**: Python 3
**Key Concepts**: TCP state machine, sequence numbers, ACKs, retransmission, RTT estimation

## Learning Objectives

- Understand TCP connection lifecycle
- Implement reliable data transfer
- Handle out-of-order packets
- Manage sliding windows
- Implement timeout and retransmission
- Estimate round-trip time

## TCP Basics

### Connection States

```
CLIENT                          SERVER
-------                         -------
CLOSED                          LISTEN
  │ send SYN                       │
  ▼                                │
SYN_SENT                           │
  │                      recv SYN  │
  │                                ▼
  │                           SYN_RECEIVED
  │ recv SYN-ACK                   │
  │                     send SYN-ACK
  ▼                                │
ESTABLISHED ◄────────────────► ESTABLISHED
  │                                │
  │ close()                        │
  ▼                                │
FIN_WAIT_1                         │
  │                        recv FIN│
  │                                ▼
  │                           CLOSE_WAIT
  │                                │
  │                          close()│
  │ recv FIN                       ▼
  ▼                           LAST_ACK
FIN_WAIT_2                         │
  │                                │
  │ recv ACK of FIN                │
  ▼                                │
TIME_WAIT ─────────────────────► CLOSED
  │ (2MSL wait)
  ▼
CLOSED
```

### Sequence Numbers

**32-bit**, wrap around:
```
0xFFFFFFFF + 1 = 0x00000000
```

**Critical**: Use modular arithmetic operators:
```python
# DON'T use regular operators
if seq1 < seq2:  # WRONG

# DO use modular operators
if seq1 |LT| seq2:  # CORRECT
```

**Available operators**:
- `|PLUS|`: Addition
- `|MINUS|`: Subtraction
- `|EQ|`, `|NE|`: Equality
- `|LT|`, `|LE|`, `|GT|`, `|GE|`: Comparisons

### TCP Segment Structure

```
┌─────────────────────────────────────┐
│  Sequence Number (32 bits)          │
├─────────────────────────────────────┤
│  Acknowledgment Number (32 bits)    │
├──────┬──────────┬──────────────────┤
│ Flags│  Window  │    Checksum      │
├──────┴──────────┴──────────────────┤
│            Payload                  │
└─────────────────────────────────────┘

Flags: SYN, ACK, FIN
```

## Data Structures

### Send Control Block (`self.snd`)

```python
class SendControlBlock:
    ISS: int     # Initial sequence number
    UNA: int     # Oldest unacknowledged seq
    NXT: int     # Next seq to send
    WND: int     # Send window size (receiver's advertised window)
    MSS: int     # Maximum segment size
```

### Receive Control Block (`self.rcv`)

```python
class ReceiveControlBlock:
    IRS: int     # Initial seq from sender
    NXT: int     # Next expected seq
    WND: int     # Receive window size (our buffer space)
```

### Implementation Overview

```python
class StudentUSocket:
    def __init__(self):
        self.state = State.CLOSED
        self.snd = SendControlBlock()
        self.rcv = ReceiveControlBlock()
        self.retransmit_queue = []    # [(pkt, timestamp)]
        self.receive_buffer = []       # Out-of-order packets
        self.send_buffer = bytearray() # Data to send

    def handle_packet(self, packet):
        """Process incoming TCP packet"""
        if packet.flags & SYN:
            self.handle_syn(packet)
        if packet.flags & ACK:
            self.handle_ack(packet)
        if packet.payload:
            self.handle_data(packet)
        if packet.flags & FIN:
            self.handle_fin(packet)

    def send_data(self):
        """Send buffered data"""
        while self.can_send():
            payload = self.get_next_segment()
            pkt = self.make_packet(payload)
            self.transmit(pkt)
            self.snd.NXT = self.snd.NXT |PLUS| len(payload)

    def can_send(self):
        """Check if we can send more data"""
        # Have data and space in window
        return (len(self.send_buffer) > 0 and
                self.snd.NXT |LT| self.snd.UNA |PLUS| self.snd.WND)
```

## Stage-by-Stage Guide

### Stage 1: Three-Way Handshake

**Goal**: Establish TCP connection

**Client (Active Open)**:
```python
def connect(self, addr):
    """Initiate connection"""
    # 1. Choose initial sequence number
    self.snd.ISS = random.randint(0, 2**32 - 1)
    self.snd.UNA = self.snd.ISS
    self.snd.NXT = self.snd.ISS

    # 2. Send SYN
    syn_pkt = TCPPacket(
        seq=self.snd.ISS,
        ack=0,
        flags=SYN,
        window=self.rcv.WND,
        payload=b''
    )
    self.send_packet(syn_pkt)

    # 3. Transition to SYN_SENT
    self.state = State.SYN_SENT

def handle_syn_ack(self, packet):
    """Receive SYN-ACK"""
    if self.state == State.SYN_SENT:
        # 4. Record server's ISN
        self.rcv.IRS = packet.seq
        self.rcv.NXT = packet.seq |PLUS| 1

        # 5. Update our send state
        self.snd.UNA = packet.ack
        self.snd.NXT = packet.ack

        # 6. Send ACK
        ack_pkt = TCPPacket(
            seq=self.snd.NXT,
            ack=self.rcv.NXT,
            flags=ACK,
            window=self.rcv.WND,
            payload=b''
        )
        self.send_packet(ack_pkt)

        # 7. Connection established!
        self.state = State.ESTABLISHED
```

**Server (Passive Open)**:
```python
def handle_syn(self, packet):
    """Receive SYN"""
    if self.state == State.LISTEN:
        # 1. Record client's ISN
        self.rcv.IRS = packet.seq
        self.rcv.NXT = packet.seq |PLUS| 1

        # 2. Choose our ISN
        self.snd.ISS = random.randint(0, 2**32 - 1)
        self.snd.UNA = self.snd.ISS
        self.snd.NXT = self.snd.ISS |PLUS| 1

        # 3. Send SYN-ACK
        syn_ack = TCPPacket(
            seq=self.snd.ISS,
            ack=self.rcv.NXT,
            flags=SYN | ACK,
            window=self.rcv.WND,
            payload=b''
        )
        self.send_packet(syn_ack)

        # 4. Transition to SYN_RECEIVED
        self.state = State.SYN_RECEIVED

def handle_final_ack(self, packet):
    """Receive final ACK of handshake"""
    if self.state == State.SYN_RECEIVED:
        if packet.ack |EQ| self.snd.NXT:
            # Connection established!
            self.state = State.ESTABLISHED
```

**Test**: Client and server successfully connect.

### Stage 2: In-Order Data Reception

**Goal**: Receive sequential packets, drop out-of-order

```python
def handle_data(self, packet):
    """Receive data packet"""
    if self.state != State.ESTABLISHED:
        return

    if packet.seq |EQ| self.rcv.NXT:
        # In-order packet
        # 1. Deliver payload to application
        self.receive_buffer.extend(packet.payload)

        # 2. Update next expected sequence
        self.rcv.NXT = self.rcv.NXT |PLUS| len(packet.payload)

        # 3. Send ACK
        ack_pkt = TCPPacket(
            seq=self.snd.NXT,
            ack=self.rcv.NXT,  # ACK next expected byte
            flags=ACK,
            window=self.rcv.WND,
            payload=b''
        )
        self.send_packet(ack_pkt)
    else:
        # Out-of-order: drop and request retransmission
        ack_pkt = TCPPacket(
            seq=self.snd.NXT,
            ack=self.rcv.NXT,  # Still expecting same seq
            flags=ACK,
            window=self.rcv.WND,
            payload=b''
        )
        self.send_packet(ack_pkt)
```

**Test**: Sequential data received correctly, out-of-order dropped.

### Stage 3: Out-of-Order Handling

**Goal**: Buffer out-of-order packets

```python
def handle_data(self, packet):
    """Receive data with buffering"""
    if packet.seq |EQ| self.rcv.NXT:
        # In-order packet
        self.deliver_data(packet.payload)
        self.rcv.NXT = self.rcv.NXT |PLUS| len(packet.payload)

        # Check if buffered packets now in order
        self.process_receive_buffer()

        # Send cumulative ACK
        self.send_ack()

    elif packet.seq |GT| self.rcv.NXT:
        # Future packet: buffer it
        self.buffer_packet(packet)

        # Send duplicate ACK (still expecting rcv.NXT)
        self.send_ack()
    # else: old packet (seq < rcv.NXT), ignore

def buffer_packet(self, packet):
    """Add packet to receive buffer"""
    # Insert in order by sequence number
    for i, (buffered_seq, buffered_payload) in enumerate(self.receive_buffer):
        if packet.seq |LT| buffered_seq:
            self.receive_buffer.insert(i, (packet.seq, packet.payload))
            return
    self.receive_buffer.append((packet.seq, packet.payload))

def process_receive_buffer(self):
    """Deliver buffered packets that are now in order"""
    while self.receive_buffer:
        seq, payload = self.receive_buffer[0]

        if seq |EQ| self.rcv.NXT:
            # Now in order!
            self.deliver_data(payload)
            self.rcv.NXT = self.rcv.NXT |PLUS| len(payload)
            self.receive_buffer.pop(0)
        elif seq |LT| self.rcv.NXT:
            # Old/duplicate, discard
            self.receive_buffer.pop(0)
        else:
            # Still a gap
            break
```

**Test**: Out-of-order packets buffered and delivered correctly.

### Stage 4: Basic Transmission

**Goal**: Send data from application buffer

```python
def send(self, data):
    """Application sends data"""
    self.send_buffer.extend(data)
    self.try_send()

def try_send(self):
    """Send as much data as possible"""
    while self.can_send():
        # Calculate segment size
        available_window = self.snd.UNA |PLUS| self.snd.WND |MINUS| self.snd.NXT
        max_payload = min(self.snd.MSS, available_window)
        max_payload = min(max_payload, len(self.send_buffer))

        if max_payload <= 0:
            break

        # Extract payload
        payload = bytes(self.send_buffer[:max_payload])
        self.send_buffer = self.send_buffer[max_payload:]

        # Build packet
        pkt = TCPPacket(
            seq=self.snd.NXT,
            ack=self.rcv.NXT,
            flags=ACK,
            window=self.rcv.WND,
            payload=payload
        )

        # Send and update state
        self.send_packet(pkt)
        self.retransmit_queue.append((pkt, time.time()))
        self.snd.NXT = self.snd.NXT |PLUS| len(payload)

def handle_ack(self, packet):
    """Process ACK"""
    if packet.ack |GT| self.snd.UNA:
        # New data acknowledged
        self.snd.UNA = packet.ack

        # Remove acknowledged packets from retransmit queue
        self.retransmit_queue = [
            (pkt, ts) for pkt, ts in self.retransmit_queue
            if (pkt.seq |PLUS| len(pkt.payload)) |GT| self.snd.UNA
        ]

        # Try to send more data
        self.try_send()
```

**Test**: Data transmitted successfully.

### Stage 5: Window Management

**Goal**: Honor receiver's advertised window

```python
def handle_ack(self, packet):
    """Update send window from ACK"""
    # Update acknowledged sequence
    if packet.ack |GT| self.snd.UNA:
        self.snd.UNA = packet.ack

    # Update send window (receiver's buffer space)
    self.snd.WND = packet.window

    # Try to send more
    self.try_send()

def can_send(self):
    """Check if we can send"""
    # Have data?
    if not self.send_buffer:
        return False

    # Window has space?
    in_flight = self.snd.NXT |MINUS| self.snd.UNA
    return in_flight |LT| self.snd.WND
```

**Test**: Flow control prevents buffer overflow.

### Stage 6: Passive Close

**Goal**: Respond to FIN from peer

```python
def handle_fin(self, packet):
    """Receive FIN (connection close)"""
    if self.state == State.ESTABLISHED:
        # 1. ACK the FIN
        self.rcv.NXT = packet.seq |PLUS| 1

        ack_pkt = TCPPacket(
            seq=self.snd.NXT,
            ack=self.rcv.NXT,
            flags=ACK,
            window=self.rcv.WND,
            payload=b''
        )
        self.send_packet(ack_pkt)

        # 2. Transition to CLOSE_WAIT
        self.state = State.CLOSE_WAIT

        # 3. Application eventually calls close()
        # (handled in active close)

def close_passive(self):
    """Application closes (after receiving FIN)"""
    if self.state == State.CLOSE_WAIT:
        # 1. Send FIN
        fin_pkt = TCPPacket(
            seq=self.snd.NXT,
            ack=self.rcv.NXT,
            flags=FIN | ACK,
            window=self.rcv.WND,
            payload=b''
        )
        self.send_packet(fin_pkt)
        self.snd.NXT = self.snd.NXT |PLUS| 1

        # 2. Transition to LAST_ACK
        self.state = State.LAST_ACK

def handle_last_ack(self, packet):
    """Receive ACK of our FIN"""
    if self.state == State.LAST_ACK:
        if packet.ack |EQ| self.snd.NXT:
            # Connection closed!
            self.state = State.CLOSED
```

**Test**: Passive close completes successfully.

### Stage 7: Active Close

**Goal**: Initiate connection termination

```python
def close_active(self):
    """Application initiates close"""
    if self.state == State.ESTABLISHED:
        # 1. Send FIN
        fin_pkt = TCPPacket(
            seq=self.snd.NXT,
            ack=self.rcv.NXT,
            flags=FIN | ACK,
            window=self.rcv.WND,
            payload=b''
        )
        self.send_packet(fin_pkt)
        self.snd.NXT = self.snd.NXT |PLUS| 1

        # 2. Transition to FIN_WAIT_1
        self.state = State.FIN_WAIT_1

def handle_fin_ack(self, packet):
    """Handle ACK of our FIN and/or peer's FIN"""
    if self.state == State.FIN_WAIT_1:
        if packet.flags & ACK and packet.ack |EQ| self.snd.NXT:
            # Our FIN acknowledged
            if packet.flags & FIN:
                # Simultaneous close
                self.rcv.NXT = packet.seq |PLUS| 1
                self.send_ack()
                self.state = State.TIME_WAIT
                self.start_time_wait_timer()
            else:
                # Just ACK, wait for FIN
                self.state = State.FIN_WAIT_2

    elif self.state == State.FIN_WAIT_2:
        if packet.flags & FIN:
            # Receive peer's FIN
            self.rcv.NXT = packet.seq |PLUS| 1
            self.send_ack()
            self.state = State.TIME_WAIT
            self.start_time_wait_timer()

def time_wait_timeout(self):
    """TIME_WAIT timer expires (2*MSL)"""
    if self.state == State.TIME_WAIT:
        self.state = State.CLOSED
```

**Test**: Active close completes successfully.

### Stage 8: Retransmission

**Goal**: Resend lost packets

```python
RETRANSMIT_TIMEOUT = 1.0  # seconds

def try_send(self):
    """Send data and start retransmit timer"""
    # ... send packet ...

    # Add to retransmit queue with timestamp
    self.retransmit_queue.append((pkt, time.time()))

    # Start timer if not already running
    if not self.retransmit_timer_active:
        self.start_retransmit_timer()

def check_retransmit(self):
    """Check for timeouts"""
    current_time = time.time()

    for i, (pkt, timestamp) in enumerate(self.retransmit_queue):
        if current_time - timestamp > RETRANSMIT_TIMEOUT:
            # Timeout! Retransmit
            self.send_packet(pkt)

            # Update timestamp
            self.retransmit_queue[i] = (pkt, current_time)

def handle_ack(self, packet):
    """Remove acknowledged packets"""
    # ... update snd.UNA ...

    # Remove from retransmit queue
    self.retransmit_queue = [
        (pkt, ts) for pkt, ts in self.retransmit_queue
        if (pkt.seq |PLUS| len(pkt.payload)) |GT| self.snd.UNA
    ]

    # Cancel timer if queue empty
    if not self.retransmit_queue:
        self.cancel_retransmit_timer()
```

**Test**: Lost packets retransmitted after timeout.

### Stage 9: RTT Estimation

**Goal**: Dynamic timeout based on measured RTT

**RFC 6298 Algorithm**:
```python
class RTTEstimator:
    def __init__(self):
        self.SRTT = None  # Smoothed RTT
        self.RTTVAR = None  # RTT variation
        self.RTO = 1.0     # Retransmission timeout

    def update(self, measured_rtt):
        """Update RTT estimates"""
        if self.SRTT is None:
            # First measurement
            self.SRTT = measured_rtt
            self.RTTVAR = measured_rtt / 2
        else:
            # Subsequent measurements
            alpha = 0.125
            beta = 0.25

            self.RTTVAR = (1 - beta) * self.RTTVAR + beta * abs(self.SRTT - measured_rtt)
            self.SRTT = (1 - alpha) * self.SRTT + alpha * measured_rtt

        # Calculate RTO
        self.RTO = self.SRTT + 4 * self.RTTVAR
        self.RTO = max(self.RTO, 1.0)  # Minimum 1 second

    def get_timeout(self):
        """Get current RTO"""
        return self.RTO

# In socket implementation:
def handle_ack(self, packet):
    """Measure RTT on ACK"""
    for pkt, send_time in self.retransmit_queue:
        if packet.ack |EQ| pkt.seq |PLUS| len(pkt.payload):
            # This ACK acknowledges this packet
            rtt = time.time() - send_time
            self.rtt_estimator.update(rtt)
            break

    # Use dynamic timeout
    timeout = self.rtt_estimator.get_timeout()
```

**Test**: RTO adapts to network conditions.

## Testing Strategy

```bash
# Run specific stage
python3 autograder.py s5

# Run all stages
python3 autograder.py all

# Run with verbose output
python3 autograder.py s3 --verbose
```

## Common Pitfalls

1. **Forgetting modular arithmetic**: Use `|operators|`
2. **Sequence number off-by-one**: SYN/FIN consume sequence space
3. **Window overflow**: Check `snd.NXT - snd.UNA < snd.WND`
4. **Retransmit queue management**: Remove on ACK
5. **State transitions**: Follow state machine exactly

## Key Concepts Learned

1. **TCP state machine**: Connection lifecycle
2. **Reliable delivery**: Sequence numbers, ACKs, retransmission
3. **Flow control**: Sliding window
4. **Timeout**: RTT estimation, exponential backoff
5. **Modular arithmetic**: Handle sequence wraparound

## Extensions

After completing:
1. Add congestion control (slow start, AIMD)
2. Implement fast retransmit (3 duplicate ACKs)
3. Add selective acknowledgment (SACK)
4. Implement Nagle's algorithm
5. Add delayed ACKs

## Resources

- **Project Spec**: [fa24.cs168.io/proj3](https://fa24.cs168.io/proj3/)
- **RFC 793**: TCP specification
- **RFC 6298**: Computing TCP's Retransmission Timer
- **Textbook**: [Transport chapter](https://textbook.cs168.io)
