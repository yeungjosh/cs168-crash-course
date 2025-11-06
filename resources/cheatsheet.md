# CS 168 Cheat Sheet

## Network Layers

```
7. Application    HTTP, DNS, SSH
4. Transport      TCP, UDP
3. Network        IP, ICMP
2. Data Link      Ethernet, WiFi
1. Physical       Cables, radio
```

## Key Protocols

### IP (Network Layer)
```python
# IPv4 address: 32 bits
192.168.1.1 = 0xC0A80101

# CIDR notation
192.168.1.0/24  # 256 addresses
10.0.0.0/8      # 16M addresses

# Longest prefix match
ip & mask == prefix & mask
```

### TCP (Transport Layer)
```python
# 3-way handshake
Client: SYN (seq=x)
Server: SYN-ACK (seq=y, ack=x+1)
Client: ACK (seq=x+1, ack=y+1)

# Connection termination
Side A: FIN
Side B: ACK → (later) → FIN
Side A: ACK

# Sequence numbers: 32-bit, wrap around
seq_next = (seq_current + data_len) % 2^32
```

### UDP (Transport Layer)
```python
# Connectionless, unreliable
# Header: 8 bytes
src_port (2) | dst_port (2)
length (2)   | checksum (2)
```

### DNS (Application)
```python
# Query types
A     # IPv4 address
AAAA  # IPv6 address
CNAME # Canonical name
MX    # Mail server
NS    # Name server

# Resolution: iterative or recursive
dig +trace www.berkeley.edu
```

### HTTP (Application)
```python
# Request
GET /path HTTP/1.1
Host: www.example.com

# Response
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1234

# Status codes
2xx: Success (200 OK, 201 Created)
3xx: Redirect (301 Moved, 304 Not Modified)
4xx: Client error (404 Not Found, 403 Forbidden)
5xx: Server error (500 Internal, 503 Unavailable)
```

## Routing

### Distance Vector (Bellman-Ford)
```python
# Update rule
D(x) = min_v {cost(me,v) + D_v(x)}

# Problems
- Count-to-infinity
- Slow convergence

# Solutions
- Split horizon: Don't advertise back to source
- Poison reverse: Advertise ∞ to source
- Triggered updates: Send immediately on change
```

### Link State (Dijkstra)
```python
# Algorithm
1. Flood link-state advertisements (LSAs)
2. Each router builds complete topology
3. Run Dijkstra for shortest paths

# Advantages
- Fast convergence
- No loops

# Cost
- More memory
- More computation
```

### BGP (Border Gateway Protocol)
```python
# Policy-based routing
# AS path: [AS1, AS2, AS3]

# Gao-Rexford rules
Customer routes → everyone
Peer routes     → customers only
Provider routes → customers only

# Route selection
1. Highest local preference
2. Shortest AS path
3. Lowest origin type
4. Lowest MED
5. eBGP > iBGP
```

## TCP Features

### Reliability
```python
# Sequence numbers + ACKs
# Retransmission on timeout or 3 dup ACKs

# Timeout = SRTT + 4*RTTVAR
SRTT = (1-α)*SRTT + α*RTT
RTTVAR = (1-β)*RTTVAR + β*|SRTT-RTT|
α = 0.125, β = 0.25
```

### Flow Control
```python
# Receiver advertises window size
send_window = min(cwnd, recv_window)

# Don't overflow receiver buffer
bytes_in_flight ≤ advertised_window
```

### Congestion Control
```python
# Slow start
cwnd += 1 MSS per ACK  # Exponential growth

# Congestion avoidance
cwnd += 1 MSS per RTT  # Linear growth

# On loss
ssthresh = cwnd / 2
cwnd = 1  # (or ssthresh for fast recovery)

# AIMD: Additive Increase, Multiplicative Decrease
```

### Throughput
```python
# TCP throughput formula
Throughput ≈ (C * MSS) / (RTT * sqrt(p))

C = 1.22
MSS = max segment size
RTT = round-trip time
p = packet loss rate
```

## ARP, DHCP, NAT

### ARP (Address Resolution Protocol)
```python
# IP → MAC mapping
Request:  "Who has 192.168.1.5? Tell 192.168.1.10"
Reply:    "192.168.1.5 is at aa:bb:cc:dd:ee:ff"

# Cache entry timeout: ~5 minutes
```

### DHCP (Dynamic Host Configuration)
```python
# DORA process
Discover:    Client broadcasts "need IP"
Offer:       Server offers IP address
Request:     Client requests that IP
Acknowledge: Server confirms

# Lease info
- IP address
- Subnet mask
- Gateway
- DNS servers
- Lease duration
```

### NAT (Network Address Translation)
```python
# Internal → External mapping
(192.168.1.10:5000) → (1.2.3.4:60000)

# Translation table
internal_ip:port → external_port

# Problem: Breaks end-to-end principle
```

## Performance Metrics

### Bandwidth vs Throughput
```python
Bandwidth:  Link capacity (bits/sec)
Throughput: Actual data rate achieved

Utilization = Throughput / Bandwidth
```

### Latency Components
```python
Total = Processing + Queuing + Transmission + Propagation

Processing:   Router processing time
Queuing:      Wait in buffer
Transmission: L/R (packet size / link rate)
Propagation:  d/s (distance / speed of light)
```

### Bandwidth-Delay Product
```python
BDP = Bandwidth × RTT

# Window size needed to fully utilize link
Window ≥ BDP
```

## Common Port Numbers

```
20/21:  FTP
22:     SSH
23:     Telnet
25:     SMTP (mail)
53:     DNS
80:     HTTP
443:    HTTPS
3306:   MySQL
5432:   PostgreSQL
6379:   Redis
27017:  MongoDB
```

## Subnet Calculations

```python
# /24 network
192.168.1.0/24
Mask: 255.255.255.0
Hosts: 2^8 - 2 = 254

# /16 network
10.0.0.0/16
Mask: 255.255.0.0
Hosts: 2^16 - 2 = 65534

# CIDR to hosts
hosts = 2^(32 - prefix_length) - 2

# Longest prefix match
More specific (longer prefix) wins
192.168.1.128/25 beats 192.168.1.0/24
```

## Packet Sizes

```
Ethernet frame: 1518 bytes max
  - Header: 14 bytes
  - Payload: 1500 bytes (MTU)
  - FCS: 4 bytes

IPv4 header: 20-60 bytes (typically 20)
TCP header:  20-60 bytes (typically 20)
UDP header:  8 bytes

Max TCP payload over Ethernet:
1500 - 20 (IP) - 20 (TCP) = 1460 bytes (MSS)
```

## Hex/Binary Conversions

```
Binary      Hex    Decimal
0000        0      0
0001        1      1
0010        2      2
0011        3      3
0100        4      4
0101        5      5
0110        6      6
0111        7      7
1000        8      8
1001        9      9
1010        A      10
1011        B      11
1100        C      12
1101        D      13
1110        E      14
1111        F      15

# IP address
192.168.1.1 = 0xC0.0xA8.0x01.0x01
            = 11000000.10101000.00000001.00000001
```

## tcpdump Filters

```bash
# Host
tcpdump host 192.168.1.1

# Port
tcpdump port 80

# Protocol
tcpdump icmp
tcpdump tcp

# Combinations
tcpdump 'tcp port 80 and host 192.168.1.1'

# Flags
tcpdump 'tcp[tcpflags] & tcp-syn != 0'  # SYN packets
```

## Python Socket Snippets

```python
import socket

# TCP client
sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
sock.connect(('host', port))
sock.sendall(b'data')
response = sock.recv(4096)
sock.close()

# UDP client
sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
sock.sendto(b'data', ('host', port))
data, addr = sock.recvfrom(4096)

# TCP server
server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server.bind(('0.0.0.0', port))
server.listen(5)
conn, addr = server.accept()
data = conn.recv(4096)
conn.sendall(b'response')
conn.close()

# Get hostname IP
ip = socket.gethostbyname('www.google.com')

# Raw socket (requires root)
sock = socket.socket(socket.AF_INET, socket.SOCK_RAW, socket.IPPROTO_ICMP)
```

## Quick Debugging

```bash
# Is host reachable?
ping google.com

# Path to host?
traceroute google.com

# DNS working?
dig google.com

# Port open?
telnet google.com 80
nc -zv google.com 80

# What's listening?
netstat -tuln
ss -tuln

# Capture traffic
sudo tcpdump -i any -n port 80

# HTTP request
curl -v http://example.com

# TLS check
openssl s_client -connect example.com:443
```

## State Machines

### TCP States
```
CLOSED → LISTEN → SYN_RECEIVED → ESTABLISHED
CLOSED → SYN_SENT → ESTABLISHED

ESTABLISHED → FIN_WAIT_1 → FIN_WAIT_2 → TIME_WAIT → CLOSED
ESTABLISHED → CLOSE_WAIT → LAST_ACK → CLOSED
```

### Routing States
```
Down → Init → Loading → Full (OSPF)
Idle → Active (BGP)
```

## Remember

- **TCP**: Reliable, ordered, connection-oriented
- **UDP**: Fast, unreliable, connectionless
- **IP**: Best-effort delivery, routing
- **Ethernet**: Local delivery, MAC addresses
- **ARP**: IP → MAC translation
- **DNS**: Name → IP resolution
- **BGP**: Inter-AS routing with policy
- **OSPF/RIP**: Intra-AS routing
