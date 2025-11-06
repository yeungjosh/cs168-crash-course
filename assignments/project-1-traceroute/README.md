# Project 1: Traceroute

## Overview

Build a traceroute implementation in Python to reveal all routers between your computer and destination. No prior lectures needed - all concepts taught in project guide.

**Project Parts**:
- Part A: Basic traceroute functionality
- Part B: Error handling

**Language**: Python 3
**Key Concepts**: ICMP, TTL, raw sockets, network diagnostics

## What is Traceroute?

Diagnostic tool that reveals network path by exploiting IP Time-To-Live (TTL) field.

**How it works**:
1. Send packet with TTL=1
2. First router decrements TTL to 0, sends ICMP "Time Exceeded" back
3. Send packet with TTL=2
4. Second router decrements to 0, sends ICMP back
5. Repeat, incrementing TTL until destination reached

## Part A: Basic Implementation

### Learning Objectives
- Understand IP TTL field
- Work with ICMP protocol
- Use raw sockets in Python
- Parse network packets

### Key Components

**1. Socket Creation**
```python
import socket

# Create raw socket for ICMP
sock = socket.socket(socket.AF_INET, socket.SOCK_RAW, socket.IPPROTO_ICMP)
```

**2. TTL Setting**
```python
# Set TTL value
sock.setsockopt(socket.IPPROTO_IP, socket.IP_TTL, ttl_value)
```

**3. ICMP Echo Request**
```
ICMP Header (8 bytes):
┌────────┬────────┬──────────┬────────────┬────────────┐
│  Type  │  Code  │ Checksum │     ID     │  Sequence  │
│ (8=echo│ (0)    │          │            │            │
└────────┴────────┴──────────┴────────────┴────────────┘
```

**4. Response Handling**
- Type 11, Code 0: Time Exceeded (from router)
- Type 0, Code 0: Echo Reply (from destination)
- Type 3: Destination Unreachable

### Implementation Strategy

```python
def traceroute(destination, max_hops=30):
    ttl = 1
    while ttl <= max_hops:
        # 1. Create packet with current TTL
        # 2. Send to destination
        # 3. Receive response (with timeout)
        # 4. Parse ICMP response
        # 5. Extract router IP
        # 6. Check if reached destination
        # 7. Increment TTL
        pass
```

### Challenges

1. **Checksum Calculation**: Must correctly compute ICMP checksum
2. **Packet Parsing**: Extract IP addresses from raw bytes
3. **Timeout Handling**: Some routers don't respond
4. **Permission**: Raw sockets need elevated privileges (sudo)

## Part B: Error Handling

### Additional Scenarios

1. **No Response (*)**: Router/firewall drops packet
   - Implement timeout (1-2 seconds)
   - Display "*" for unresponsive hop

2. **Destination Unreachable**:
   - Type 3, Code varies
   - Different codes mean different failures
   - Parse and report appropriately

3. **Multiple IPs per Hop**:
   - Load balancing can cause different paths
   - Track and display all responding IPs

4. **Malformed Packets**:
   - Validate packet structure
   - Handle incomplete/corrupted responses

### Error Types to Handle

```
ICMP Type 3 (Destination Unreachable):
Code 0: Network unreachable
Code 1: Host unreachable
Code 2: Protocol unreachable
Code 3: Port unreachable
Code 4: Fragmentation needed
```

## Testing Strategy

### Local Testing
```bash
# Test on localhost (should be 1 hop)
python traceroute.py 127.0.0.1

# Test nearby server
python traceroute.py 8.8.8.8

# Compare with system traceroute
traceroute 8.8.8.8
```

### Edge Cases
- Invalid hostnames
- IPv6 addresses (if implementing)
- Very long paths (>30 hops)
- Destinations that filter ICMP

## Expected Output Format

```
traceroute to google.com (142.250.185.46), 30 hops max
 1  192.168.1.1 (192.168.1.1)  1.234 ms
 2  10.0.0.1 (10.0.0.1)  5.678 ms
 3  * * *
 4  72.14.215.203 (72.14.215.203)  12.345 ms
 5  142.250.185.46 (142.250.185.46)  15.678 ms
```

## Common Pitfalls

1. **Byte Order**: Network byte order (big-endian) vs host
2. **Checksum Errors**: Off-by-one in calculation
3. **Socket Reuse**: Close and recreate sockets properly
4. **Privileges**: Must run with sudo/admin rights
5. **Timeouts**: Balance between speed and accuracy

## Debugging Tips

```python
# Print raw packet bytes
print(f"Received: {packet.hex()}")

# Verify checksum
print(f"Calculated: {calc_checksum}, Received: {recv_checksum}")

# Log each step
print(f"TTL={ttl}, Sent to {dest}, Received from {source}")
```

## Key Concepts Learned

1. **IP TTL field**: How it prevents routing loops
2. **ICMP protocol**: Error reporting and diagnostics
3. **Raw sockets**: Low-level network programming
4. **Packet structure**: Headers, checksums, byte manipulation
5. **Network debugging**: Real-world diagnostic tool

## Resources

- **Project Spec**: [fa24.cs168.io/proj1](https://fa24.cs168.io/proj1/)
- **Traceroute Guide**: [fa24.cs168.io/proj1/guide](https://fa24.cs168.io/proj1/guide/)
- **Python socket docs**: [docs.python.org/3/library/socket](https://docs.python.org/3/library/socket.html)
- **ICMP RFC**: RFC 792

## Extensions

After completing project:
1. Add IPv6 support
2. Implement Paris traceroute (consistent paths)
3. Visualize route geographically
4. Multi-path detection
5. AS number lookup for each hop

## Setup

```bash
# Run with elevated privileges
sudo python3 traceroute.py <destination>

# Example
sudo python3 traceroute.py google.com
```
