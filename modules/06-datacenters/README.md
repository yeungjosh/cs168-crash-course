# Module 6: Datacenters

## Overview
Modern internet relies on datacenters - massive facilities with thousands of servers. Unique networking challenges and solutions.

## Key Concepts

### 1. Datacenter Architecture

**Traditional 3-Tier**:
```
        ┌─────────────┐
        │  Core       │  High-capacity switches
        │  Routers    │
        └──────┬──────┘
               │
      ┌────────┴────────┐
      │                 │
┌─────▼─────┐    ┌──────▼────┐
│Aggregation│    │Aggregation│  Mid-level switches
│  Switch   │    │  Switch   │
└─────┬─────┘    └──────┬────┘
      │                 │
 ┌────┴────┐       ┌────┴────┐
┌▼──┐ ┌──▼┐      ┌▼──┐ ┌──▼┐
│ToR│ │ToR│      │ToR│ │ToR│  Top-of-Rack switches
└─┬─┘ └─┬─┘      └─┬─┘ └─┬─┘
  │     │          │     │
 Servers          Servers        40-80 servers per rack
```

**Challenges**:
- **Bandwidth**: East-west traffic (server-to-server) often exceeds north-south
- **Latency**: Microseconds matter for distributed apps
- **Redundancy**: Any component can fail
- **Scale**: 10,000+ servers

### 2. Datacenter Topologies

#### Fat-Tree Topology

**Design**: Equal bandwidth between any two servers
```
         ┌───┐ ┌───┐ ┌───┐ ┌───┐
         │ C │ │ C │ │ C │ │ C │  Core (k²/4 switches)
         └─┬─┘ └─┬─┘ └─┬─┘ └─┬─┘
           └─────┼─────┼─────┘
        ┌────────┼─────┼────────┐
     ┌──▼──┐  ┌──▼──┐  ┌──▼──┐
     │  A  │  │  A  │  │  A  │  Aggregation (k²/2)
     └──┬──┘  └──┬──┘  └──┬──┘
        │        │        │
   ┌────┼────┐   │   ┌────┼────┐
┌──▼──┐ ┌──▼──┐ │ ┌──▼──┐ ┌──▼──┐
│ ToR │ │ ToR │ │ │ ToR │ │ ToR │  Edge (k²/2)
└──┬──┘ └──┬──┘ │ └──┬──┘ └──┬──┘
   │       │    │    │       │
 Servers Servers    Servers Servers
```

**Properties**:
- k-port switches
- k pods, k/2 switches per pod
- (k/2)² servers per pod
- Multiple paths between any server pair

```python
def fat_tree_paths(src_pod, src_server, dst_pod, dst_server, k=4):
    """Calculate number of paths in fat-tree"""
    if src_pod == dst_pod:
        # Same pod: 1 path through ToR
        return 1
    else:
        # Different pods: (k/2)² paths through core
        return (k // 2) ** 2

# Example: 4-port switches
paths = fat_tree_paths(pod1=0, server1=0, pod2=1, server2=5, k=4)
print(f"Paths available: {paths}")  # 4 paths
```

#### Clos Network

Similar to fat-tree, provides high bisection bandwidth:
```python
class ClosNetwork:
    def __init__(self, n, m, r):
        """
        n: inputs per ingress switch
        m: middle-stage switches
        r: ingress/egress switches
        """
        self.n = n
        self.m = m
        self.r = r

    def non_blocking_condition(self):
        """Check if network is non-blocking"""
        return self.m >= self.n

    def max_throughput(self):
        """Maximum aggregate throughput"""
        return self.n * self.r  # Total inputs
```

### 3. Datacenter Routing

**ECMP (Equal-Cost Multi-Path)**:
- Multiple equal-cost paths
- Load balance across them
- Hash-based flow assignment

```python
import hashlib

class ECMPRouter:
    def __init__(self, next_hops):
        self.next_hops = next_hops  # List of equal-cost next hops

    def route_packet(self, packet):
        """Select next hop using flow hash"""
        # Hash 5-tuple (src_ip, dst_ip, src_port, dst_port, protocol)
        flow = (packet.src_ip, packet.dst_ip,
                packet.src_port, packet.dst_port,
                packet.protocol)

        # Consistent hashing
        flow_hash = int(hashlib.md5(str(flow).encode()).hexdigest(), 16)
        index = flow_hash % len(self.next_hops)

        return self.next_hops[index]

# Example
router = ECMPRouter(['10.0.0.1', '10.0.0.2', '10.0.0.3', '10.0.0.4'])

packet = Packet(src_ip='192.168.1.1', dst_ip='10.5.5.5',
                src_port=5000, dst_port=80, protocol='TCP')

next_hop = router.route_packet(packet)
print(f"Route via: {next_hop}")
```

**Advantages**:
- Load balancing
- Fault tolerance
- Simple

**Problem**: Hash collision → uneven load

### 4. Datacenter Congestion Control

**Challenges**:
- **Incast**: Many servers send to one (partition-aggregate)
- **Microsecond RTT**: Standard TCP too slow
- **Shallow buffers**: Switch memory expensive

**Solutions**:

#### DCTCP (Datacenter TCP)

```python
class DCTCP:
    def __init__(self):
        self.cwnd = 1
        self.alpha = 0  # Fraction of packets with ECN marks

    def on_ack(self, ecn_marked):
        """Update based on ECN feedback"""
        # Update alpha (exponentially weighted moving average)
        g = 0.0625  # Weight
        if ecn_marked:
            self.alpha = (1 - g) * self.alpha + g * 1
        else:
            self.alpha = (1 - g) * self.alpha + g * 0

        # Adjust window based on alpha
        if self.alpha > 0:
            # Reduce cwnd proportionally
            self.cwnd = self.cwnd * (1 - self.alpha / 2)
        else:
            # Increase cwnd
            self.cwnd += 1 / self.cwnd

# Key idea: Gradual reduction based on congestion extent
# vs TCP: Binary (cut in half on loss)
```

**ECN (Explicit Congestion Notification)**:
- Switch marks packets when queue exceeds threshold
- Receiver echoes mark in ACK
- Sender reduces rate

### 5. Software-Defined Networking (SDN)

**Concept**: Separate control plane from data plane

**Traditional**:
```
┌─────────────────┐
│  Router/Switch  │
│ ┌─────────────┐ │
│ │Control Plane│ │ ← Routing protocols, distributed
│ └──────┬──────┘ │
│ ┌──────▼──────┐ │
│ │ Data Plane  │ │ ← Packet forwarding
│ └─────────────┘ │
└─────────────────┘
```

**SDN**:
```
        ┌──────────────┐
        │ Controller   │ ← Centralized control
        │ (Software)   │
        └───────┬──────┘
                │ OpenFlow
      ┌─────────┼─────────┐
      │         │         │
┌─────▼──┐ ┌────▼──┐ ┌────▼──┐
│ Switch │ │Switch │ │Switch │ ← Just forward
└────────┘ └───────┘ └───────┘
```

**OpenFlow Table**:
```python
class FlowTable:
    def __init__(self):
        self.rules = []

    def add_rule(self, match, action, priority=0):
        """Add flow rule"""
        self.rules.append({
            'match': match,
            'action': action,
            'priority': priority
        })
        # Sort by priority
        self.rules.sort(key=lambda r: r['priority'], reverse=True)

    def lookup(self, packet):
        """Find matching rule"""
        for rule in self.rules:
            if self.matches(packet, rule['match']):
                return rule['action']
        return 'DROP'  # Default

    def matches(self, packet, match):
        """Check if packet matches rule"""
        for field, value in match.items():
            if getattr(packet, field) != value:
                return False
        return True

# Example
table = FlowTable()

# Add rules
table.add_rule(
    match={'dst_ip': '10.0.0.5', 'dst_port': 80},
    action='FORWARD:port3',
    priority=10
)
table.add_rule(
    match={'dst_ip': '10.0.0.0/24'},
    action='FORWARD:port2',
    priority=5
)

# Lookup
packet = Packet(dst_ip='10.0.0.5', dst_port=80)
action = table.lookup(packet)
print(f"Action: {action}")  # FORWARD:port3
```

**Benefits**:
- Centralized management
- Programmability
- Easier innovation
- Network-wide view

### 6. Load Balancing

**L4 Load Balancer** (Transport layer):
```python
class L4LoadBalancer:
    def __init__(self, backends):
        self.backends = backends
        self.connections = {}  # Flow -> backend

    def route(self, packet):
        """Route packet to backend"""
        flow = (packet.src_ip, packet.src_port,
                packet.dst_ip, packet.dst_port)

        if flow in self.connections:
            # Existing connection
            return self.connections[flow]
        else:
            # New connection - round robin
            backend = self.backends[len(self.connections) % len(self.backends)]
            self.connections[flow] = backend

            # Rewrite destination
            packet.dst_ip = backend
            return backend

# Example
lb = L4LoadBalancer(['10.0.0.1', '10.0.0.2', '10.0.0.3'])

for i in range(5):
    pkt = Packet(src_ip='192.168.1.1', src_port=5000+i,
                 dst_ip='LOAD_BALANCER', dst_port=80)
    backend = lb.route(pkt)
    print(f"Connection {i} → {backend}")
```

**L7 Load Balancer** (Application layer):
- Can inspect HTTP headers
- Route based on URL path
- Session affinity

## Practice Problems

### Problem 1: Fat-Tree Bandwidth
In k=4 fat-tree, each link is 10 Gbps. What's aggregate bandwidth?

<details>
<summary>Solution</summary>

**Parameters**:
- k = 4 (4-port switches)
- Servers per pod: (k/2)² = 4
- Total pods: k = 4
- Total servers: 4 × 4 = 16

**Aggregate bandwidth** (all servers sending):
- Each server: 10 Gbps
- 16 servers × 10 Gbps = **160 Gbps**

**Bisection bandwidth** (half to half):
- Core links: k²/4 = 4 switches × k/2 = 8 links
- 8 × 10 Gbps = **80 Gbps**
</details>

### Problem 2: ECMP
4 equal-cost paths. 100 flows. Expected flows per path?

<details>
<summary>Solution</summary>

**Expected**: 100 / 4 = **25 flows per path**

But hash collisions mean actual distribution varies:
- Some paths may get 20, others 30
- Law of large numbers: More flows → more even
</details>

### Problem 3: DCTCP vs TCP
Queue threshold = 50 packets. 2 packets marked.
- TCP reaction?
- DCTCP reaction?

<details>
<summary>Solution</summary>

**TCP**: Sees marked packet as loss → **cut cwnd in half**

**DCTCP**:
- α = 2/50 = 0.04 (4% marked)
- cwnd reduction: 1 - α/2 = 1 - 0.02 = **0.98×**
- Gentle reduction vs TCP's harsh cut

DCTCP provides **finer-grained control**.
</details>

## Key Takeaways

1. **Topology**: Fat-tree provides high bisection bandwidth
2. **Routing**: ECMP load balances across equal paths
3. **Congestion**: DCTCP + ECN for low-latency datacenter
4. **SDN**: Centralized control, programmable forwarding
5. **Scale**: Architecture designed for 10K+ servers

## Practical Exploration

```bash
# Simulate ECMP (requires mininet)
sudo mn --topo tree,depth=2,fanout=2 --link tc,bw=10

# Check OpenFlow rules (requires OVS)
sudo ovs-ofctl dump-flows s1

# Monitor switch queues
sudo ovs-ofctl dump-queues s1
```

## Resources

- [Clos Networks](https://en.wikipedia.org/wiki/Clos_network)
- [OpenFlow Spec](https://www.opennetworking.org/software-defined-standards/specifications/)
- [DCTCP Paper](https://people.csail.mit.edu/alizadeh/papers/dctcp-sigcomm10.pdf)
