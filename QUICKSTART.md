# CS 168 Quick Start Guide

## For Students Without CS 168 Background

This crash course is designed for junior software engineers or students who want to learn networking fundamentals.

## Prerequisites

**Required**:
- Data structures (arrays, hash tables, graphs, queues)
- Basic algorithms (BFS, DFS, shortest path)
- Python programming

**Helpful but not required**:
- Operating systems basics
- C programming
- Distributed systems concepts

## Learning Path Options

### Fast Track (2-3 weeks)

**Goal**: Understand core concepts quickly

1. **Week 1**: Modules 1-2 (Fundamentals + Routing)
   - Read module docs
   - Run CLI tools (ping, traceroute, dig)
   - Complete Project 1 (Traceroute)

2. **Week 2**: Modules 3-4 (Transport + Applications)
   - Focus on TCP concepts
   - Start Project 2 (Routing)

3. **Week 3**: Module 5 + Projects
   - End-to-end connectivity
   - Finish Projects 2 & 3

**Skip**: Modules 6-7 (Datacenters, Wireless) unless specifically needed

### Deep Dive (6-8 weeks)

**Goal**: Comprehensive understanding

1. **Weeks 1-2**: Module 1-2
   - Read all sections thoroughly
   - Complete practice problems with solutions
   - Project 1 + extra extensions

2. **Weeks 3-4**: Module 3
   - Deep dive into TCP
   - Project 3A (connection + data)

3. **Weeks 5-6**: Modules 4-5
   - DNS/HTTP implementations
   - Full end-to-end understanding
   - Project 3B (retransmission)

4. **Weeks 7-8**: Modules 6-7 + Project 2
   - Datacenter networking
   - Wireless fundamentals
   - Complete routing project

## How to Use This Repo

### Structure

```
modules/           → Theory + code examples + practice
assignments/       → Project guides + implementation tips
resources/         → External links + tools
```

### Study Strategy

1. **Read module README**: Concepts with Python examples
2. **Run code snippets**: Copy/paste and experiment
3. **Practice problems**: Try before looking at solutions
4. **CLI tools**: Hands-on with real networks
5. **Projects**: Apply concepts practically

### Module Order

**Must follow**:
1 → 2 → 3 → 4 → 5

**Optional**:
6, 7 (any order after module 5)

### Project Order

**Recommended**:
1. Traceroute (easiest, no lectures needed)
2. Routing (requires Module 2)
3. Transport (requires Module 3)

## Key Commands to Master

### Network Diagnostics
```bash
# Connectivity
ping google.com

# Path tracing
traceroute berkeley.edu

# DNS lookup
dig www.cs168.io

# Packet capture
sudo tcpdump -i any host google.com

# Interface info
ifconfig  # macOS/Linux
ipconfig  # Windows

# Routing table
netstat -rn

# Socket connections
netstat -an
ss -tuln  # Linux
```

### Python Networking
```python
import socket

# DNS lookup
addr = socket.gethostbyname('google.com')

# TCP connection
sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
sock.connect(('google.com', 80))

# UDP socket
sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)

# HTTP request
import urllib.request
response = urllib.request.urlopen('http://example.com')
```

## Common Pitfalls

### Conceptual
1. **Confusing layers**: Each layer has specific responsibilities
2. **Routing vs forwarding**: Routing builds tables, forwarding uses them
3. **TCP vs UDP**: Know when to use each
4. **IP vs MAC**: Different addressing schemes for different layers

### Implementation
1. **Byte order**: Network is big-endian
2. **Sequence numbers**: Wrap around at 2^32
3. **Checksums**: Don't forget validation
4. **Timeouts**: Balance responsiveness vs false positives

## Daily Practice (15-30 min)

### Day 1-7: Fundamentals
- Read Module 1
- Run: `ping`, `traceroute`, `dig`
- Practice: Packet encapsulation on paper

### Day 8-14: Routing
- Read Module 2
- Code: Implement Bellman-Ford
- Practice: Draw routing tables

### Day 15-21: Transport
- Read Module 3
- Code: Reliable transfer (stop-and-wait)
- Practice: TCP state transitions

### Day 22-28: Applications
- Read Modules 4-5
- Code: Simple HTTP client
- Practice: Trace full web request

### Day 29-35: Projects
- Start Project 1
- Then Project 2
- Save Project 3 for last

## Getting Help

### Debugging Network Code
1. **Print everything**: Packet contents, state changes
2. **Wireshark**: Visualize actual packets
3. **Logging**: Timestamp all events
4. **Unit tests**: Test each stage independently

### Understanding Concepts
1. **Draw it**: Topology diagrams help
2. **Trace it**: Follow packets step-by-step
3. **Compare**: Real tools (ping, tcpdump) vs your implementation
4. **Teach it**: Explain to someone else

## Recommended Tools

### Essential
- **Python 3**: Programming language
- **tcpdump/Wireshark**: Packet analysis
- **curl**: HTTP testing
- **dig/nslookup**: DNS queries

### Optional
- **GNS3**: Network simulation
- **Mininet**: Virtual network testing
- **iperf**: Bandwidth testing
- **netcat**: Socket debugging

## Success Metrics

### Understanding Check
After each module, you should be able to:
- Explain concepts without notes
- Write code from scratch
- Debug issues independently
- Answer practice problems correctly

### Project Milestones
- **Project 1**: Working traceroute in < 200 lines
- **Project 2**: Passes all 10 stages
- **Project 3**: Complete TCP implementation

## Next Steps After Completion

### Advanced Topics
- Congestion control algorithms (CUBIC, BBR)
- Software-defined networking (OpenFlow)
- Network security (firewalls, VPNs)
- Internet measurement and analysis

### Related Courses
- Distributed Systems
- Computer Security
- Operating Systems
- Database Systems

### Career Applications
- Backend engineering (APIs, microservices)
- DevOps (networking, cloud infrastructure)
- Site Reliability Engineering
- Security engineering

## Resources Quick Links

- Official textbook: https://textbook.cs168.io
- RFCs: https://tools.ietf.org/html/
- Networking guide: http://wndw.net/
- TCP/IP Illustrated: Classic book on protocols

## Questions?

Check:
1. Module README practice problems
2. Official CS 168 course website
3. RFCs for protocol specifications
4. Wireshark for packet inspection

## Tips for Success

1. **Consistent practice**: 30 min daily > 3 hours weekly
2. **Code along**: Don't just read, implement
3. **Real networks**: Test on actual internet
4. **Review basics**: Bits, bytes, hex, binary
5. **Stay curious**: Investigate unexpected behavior

Good luck! 🚀
