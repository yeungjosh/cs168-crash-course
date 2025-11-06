# Module 1: Fundamentals

## Overview
Foundation concepts: internet architecture, layering, resource sharing, network models.

## Key Topics

### 1. Internet Architecture
- **What is the Internet?** Global network of networks using standardized protocols
- **Design Principles**: Layering, end-to-end, fate-sharing
- **Scalability**: How internet handles billions of devices

### 2. Network Layers (OSI Model)

```
7. Application    - HTTP, DNS, SSH
6. Presentation   - Data encoding/encryption
5. Session        - Connection management
4. Transport      - TCP, UDP
3. Network        - IP, routing
2. Data Link      - Ethernet, WiFi
1. Physical       - Cables, radio waves
```

**Internet Model (5 layers)**:
```
Application (5)
Transport   (4)
Network     (3)
Link        (2)
Physical    (1)
```

### 3. Headers and Encapsulation

Each layer adds header to data:
```
[App Data]
  → [TCP Header][App Data]
    → [IP Header][TCP Header][App Data]
      → [Eth Header][IP Header][TCP Header][App Data][Eth Trailer]
```

### 4. Resource Sharing

**Packet Switching** (Internet uses this):
- Data broken into packets
- Each packet routed independently
- Statistical multiplexing shares links
- Pros: Efficient, flexible, robust
- Cons: Variable latency, packet loss possible

**Circuit Switching** (Traditional phone):
- Dedicated path for entire connection
- Guaranteed bandwidth
- Pros: Predictable performance
- Cons: Inefficient, inflexible

### 5. Queuing and Delays

**Types of Delay**:
1. **Processing**: Router checks packet
2. **Queuing**: Wait in buffer
3. **Transmission**: Time to push bits onto link
4. **Propagation**: Signal travel time

```
Total Delay = d_proc + d_queue + d_trans + d_prop
```

### 6. End-to-End Principle

"Functions should be implemented at network edge, not core"

**Example**: Reliability
- Network core: Best effort delivery
- Endpoints: TCP ensures reliability

**Rationale**:
- Core stays simple and fast
- Flexibility for different apps
- Endpoint knows requirements best

## Practice Problems

1. Why packet switching over circuit switching for internet?
2. Calculate transmission delay: 1500 byte packet on 100 Mbps link
3. Which layer handles: routing? reliability? DNS lookup?
4. Draw packet encapsulation for HTTP request

## Key Takeaways

- Layering separates concerns, enables modularity
- Packet switching trades guaranteed performance for efficiency
- End-to-end principle keeps network core simple
- Understanding delays critical for performance

## CLI Tools to Practice

```bash
# See your network interfaces
ifconfig

# Check connectivity
ping google.com

# See route to destination
traceroute berkeley.edu

# DNS lookup
dig cs168.io

# Capture packets
sudo tcpdump -i any port 80
```

## Resources

- Textbook: [Introduction](https://textbook.cs168.io)
- Lectures: Weeks 1-2 on cs168.io
- Practice: Set up Wireshark, capture HTTP traffic
