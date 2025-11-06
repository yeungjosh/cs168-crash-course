# CS 168: Introduction to the Internet - Crash Course

Comprehensive self-study guide for UC Berkeley's CS 168 (Introduction to the Internet: Architecture and Protocols).

## Course Overview

CS 168 covers fundamental concepts behind internet architecture - the design principles that enable internet scalability and robustness. Topics span layering, addressing, routing protocols, reliable delivery, congestion control, and core protocols (TCP, UDP, IP, DNS, HTTP).

**Prerequisites**: CS 61B required; CS 61C recommended (but not required)

## Repository Structure

```
modules/           # Crash course content by topic
├── 01-fundamentals/
├── 02-routing/
├── 03-transport/
├── 04-applications/
├── 05-end-to-end/
├── 06-datacenters/
└── 07-wireless/

assignments/       # Detailed project explanations
├── project-1-traceroute/
├── 02-routing/
└── 03-transport/

resources/         # Reference materials and links
```

## Learning Path

### Module 1: Fundamentals (Week 1-2)
- Internet architecture overview
- OSI model and network layers
- Links and resource sharing
- Packet vs circuit switching
- End-to-end principle

### Module 2: Routing (Week 3-6)
- Distance-vector algorithms
- Link-state protocols
- IP addressing and CIDR
- BGP and interdomain routing
- Router architecture

### Module 3: Transport (Week 7-9)
- Reliability principles
- TCP design and implementation
- Congestion control
- Throughput modeling

### Module 4: Applications (Week 10)
- DNS protocol
- HTTP/HTTPS
- Application layer design

### Module 5: End-to-End (Week 11-12)
- Ethernet and spanning tree
- ARP, DHCP, NAT
- TLS/SSL
- Request flow walkthrough

### Module 6: Datacenters (Week 11-13)
- Datacenter topology
- Congestion control strategies
- Software-Defined Networking (SDN)
- Network virtualization

### Module 7: Wireless (Week 14-15)
- Wireless link characteristics
- Cellular networks
- Beyond client-server

## Projects

### Project 1: Traceroute
Build traceroute tool to reveal router paths. Covers ICMP, TTL, network diagnostics.
- Part A: Basic implementation
- Part B: Error handling

### Project 2: Routing
Implement distance-vector routing protocol in network simulator. 10 stages covering Bellman-Ford, split horizon, poison reverse.

### Project 3: Transport
Build reliable transport protocol with congestion control.
- Part A: Basic reliability
- Part B: Congestion control

## Resources

- **Official Textbook**: [textbook.cs168.io](https://textbook.cs168.io)
- **Course Website**: [cs168.io](https://cs168.io)
- **GitHub Projects**: [berkeley-cs168](https://github.com/berkeley-cs168)

## Study Tips

1. Start with fundamentals - understand layering model thoroughly
2. Practice CLI tools: ping, traceroute, dig, tcpdump
3. Work through projects sequentially
4. Draw diagrams for routing algorithms
5. Trace packet flows through all layers

## Quick Start

```bash
# Clone repo
git clone [repo-url]

# Start with Module 1
cd modules/01-fundamentals

# Try projects
cd assignments/project-1-traceroute
```

## Contributing

Found errors or have improvements? Open an issue or PR.
