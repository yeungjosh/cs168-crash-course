# Module 2: Routing

## Overview
Routing determines how packets travel from source to destination across multiple networks. Covers intradomain (within organization) and interdomain (between organizations) routing.

## Key Concepts

### 1. Routing Basics

**Goal**: Find path from source to destination that optimizes some metric (hops, delay, cost)

**Two Main Approaches**:
- **Distance Vector**: Routers share distance to destinations with neighbors
- **Link State**: Routers share link information, each builds complete topology map

### 2. Distance-Vector Routing

**Bellman-Ford Algorithm**

Each router maintains routing table:
```
Destination | Next Hop | Distance
------------|----------|----------
A           | B        | 3
C           | D        | 5
```

**Update Rule**:
```
D(x) = min over all neighbors v { cost(me,v) + D_v(x) }
```

**Python Implementation**:
```python
class DistanceVectorRouter:
    def __init__(self, name):
        self.name = name
        self.neighbors = {}  # neighbor -> link cost
        self.routing_table = {}  # dest -> (next_hop, distance)
        self.routing_table[name] = (None, 0)  # Distance to self is 0

    def add_neighbor(self, neighbor, cost):
        self.neighbors[neighbor] = cost

    def receive_advertisement(self, neighbor, their_table):
        """Update routing table based on neighbor's advertisement"""
        updated = False

        for dest, their_dist in their_table.items():
            # Calculate distance through this neighbor
            new_dist = self.neighbors[neighbor] + their_dist

            # Update if: new destination OR better path OR update from current next hop
            if (dest not in self.routing_table or
                new_dist < self.routing_table[dest][1] or
                self.routing_table[dest][0] == neighbor):

                self.routing_table[dest] = (neighbor, new_dist)
                updated = True

        return updated

    def get_advertisement(self):
        """Return distances to advertise to neighbors"""
        return {dest: dist for dest, (_, dist) in self.routing_table.items()}

# Example usage
A = DistanceVectorRouter('A')
B = DistanceVectorRouter('B')
C = DistanceVectorRouter('C')

# Topology: A -- 1 -- B -- 2 -- C
A.add_neighbor('B', 1)
B.add_neighbor('A', 1)
B.add_neighbor('C', 2)
C.add_neighbor('B', 2)

# Simulate advertisement exchange
A.receive_advertisement('B', B.get_advertisement())
C.receive_advertisement('B', B.get_advertisement())
B.receive_advertisement('A', A.get_advertisement())
B.receive_advertisement('C', C.get_advertisement())

print(f"A's table: {A.routing_table}")  # A can reach C through B at distance 3
```

**Problems with Basic DV**:
1. **Count-to-Infinity**: Bad news travels slowly
2. **Routing Loops**: Temporary loops during convergence

**Solutions**:
- **Split Horizon**: Don't advertise route back to where you learned it
- **Poison Reverse**: Advertise infinite distance back to source
- **Triggered Updates**: Send updates immediately on changes

### 3. Link-State Routing

**Dijkstra's Algorithm**

1. Each router discovers neighbors
2. Broadcasts link costs to all routers (flooding)
3. Each router builds complete topology graph
4. Run Dijkstra to compute shortest paths

**Python Implementation**:
```python
import heapq
from collections import defaultdict

class LinkStateRouter:
    def __init__(self, name):
        self.name = name
        self.link_state_db = defaultdict(dict)  # Complete topology

    def add_link(self, src, dst, cost):
        """Add link to topology database"""
        self.link_state_db[src][dst] = cost

    def dijkstra(self, source):
        """Compute shortest paths from source using Dijkstra"""
        distances = {source: 0}
        previous = {}
        pq = [(0, source)]
        visited = set()

        while pq:
            curr_dist, curr = heapq.heappop(pq)

            if curr in visited:
                continue
            visited.add(curr)

            # Check all neighbors
            for neighbor, cost in self.link_state_db[curr].items():
                new_dist = curr_dist + cost

                if neighbor not in distances or new_dist < distances[neighbor]:
                    distances[neighbor] = new_dist
                    previous[neighbor] = curr
                    heapq.heappush(pq, (new_dist, neighbor))

        return distances, previous

    def compute_routing_table(self):
        """Build forwarding table from shortest paths"""
        distances, previous = self.dijkstra(self.name)
        routing_table = {}

        for dest in distances:
            if dest == self.name:
                continue

            # Trace back to find first hop
            next_hop = dest
            while previous.get(next_hop) != self.name:
                next_hop = previous[next_hop]

            routing_table[dest] = (next_hop, distances[dest])

        return routing_table

# Example topology
router = LinkStateRouter('A')
router.add_link('A', 'B', 1)
router.add_link('A', 'D', 4)
router.add_link('B', 'C', 2)
router.add_link('B', 'D', 2)
router.add_link('C', 'E', 1)
router.add_link('D', 'E', 3)

table = router.compute_routing_table()
print(f"A's routing table: {table}")
```

**Advantages over DV**:
- Faster convergence
- No count-to-infinity
- Complete topology visibility

**Disadvantages**:
- More memory (store full topology)
- More computation (run Dijkstra)
- More bandwidth (flood LSAs)

### 4. IP Addressing and CIDR

**IPv4 Address**: 32 bits, dotted decimal notation
```
192.168.1.1 = 11000000.10101000.00000001.00000001
```

**CIDR Notation**: `192.168.1.0/24`
- Network prefix: first 24 bits
- Host portion: last 8 bits
- Subnet mask: 255.255.255.0

**Longest Prefix Match**:
```python
def longest_prefix_match(ip, routing_table):
    """Find most specific route for IP address"""
    best_match = None
    longest_prefix = -1

    for prefix, prefix_len, next_hop in routing_table:
        if matches_prefix(ip, prefix, prefix_len):
            if prefix_len > longest_prefix:
                longest_prefix = prefix_len
                best_match = next_hop

    return best_match

def matches_prefix(ip, prefix, prefix_len):
    """Check if IP matches prefix/prefix_len"""
    ip_int = ip_to_int(ip)
    prefix_int = ip_to_int(prefix)

    # Create mask: first prefix_len bits set to 1
    mask = (0xFFFFFFFF << (32 - prefix_len)) & 0xFFFFFFFF

    return (ip_int & mask) == (prefix_int & mask)

def ip_to_int(ip_str):
    """Convert dotted decimal to integer"""
    parts = map(int, ip_str.split('.'))
    return sum(part << (8 * (3 - i)) for i, part in enumerate(parts))

# Example
routing_table = [
    ('192.168.0.0', 16, 'Router A'),
    ('192.168.1.0', 24, 'Router B'),
    ('192.168.1.128', 25, 'Router C'),
]

ip = '192.168.1.200'
print(longest_prefix_match(ip, routing_table))  # Router B (most specific)
```

### 5. Interdomain Routing: BGP

**Border Gateway Protocol** - routing between Autonomous Systems (AS)

**Key Concepts**:
- **AS (Autonomous System)**: Network under single administrative control
- **AS Number**: Unique identifier (e.g., AS 7018 = AT&T)
- **Policy-based routing**: Choose routes based on business relationships

**BGP Route Advertisement**:
```
AS Path: [AS1, AS2, AS3]
Next Hop: 203.0.113.1
Prefix: 192.0.2.0/24
```

**Gao-Rexford Rules** (Prevent routing loops):
1. Customer routes propagate to everyone
2. Peer routes propagate only to customers
3. Provider routes propagate only to customers

**Relationships**:
- **Customer-Provider**: Customer pays provider for transit
- **Peer-to-Peer**: Free exchange of traffic
- **Sibling**: Same organization

**Python BGP Route Selection**:
```python
class BGPRoute:
    def __init__(self, prefix, as_path, next_hop, local_pref=0):
        self.prefix = prefix
        self.as_path = as_path
        self.next_hop = next_hop
        self.local_pref = local_pref

    def __lt__(self, other):
        """BGP route selection: prefer higher local pref, shorter AS path"""
        if self.local_pref != other.local_pref:
            return self.local_pref > other.local_pref

        if len(self.as_path) != len(self.as_path):
            return len(self.as_path) < len(other.as_path)

        return False  # Simplified: would check more tiebreakers

# Example: choose best route
routes = [
    BGPRoute('8.8.8.0/24', [1, 2, 3], '10.0.0.1', local_pref=100),
    BGPRoute('8.8.8.0/24', [1, 5], '10.0.0.2', local_pref=50),
]

best = min(routes)  # First route wins (higher local pref)
```

### 6. Router Architecture

**Components**:
1. **Input Ports**: Receive packets, lookup forwarding table
2. **Switching Fabric**: Move packets from input to output
3. **Output Ports**: Queue and transmit packets
4. **Routing Processor**: Runs routing protocols, builds tables

**Forwarding vs Routing**:
- **Routing (Control Plane)**: Build routing table (slow, software)
- **Forwarding (Data Plane)**: Lookup and switch packets (fast, hardware)

## Practice Problems

### Problem 1: Distance Vector
```
Topology:
A -- 1 -- B -- 1 -- C
|         |         |
3         2         1
|         |         |
D ------- E ------- F
    4         2
```

Initial state: Each router knows only direct neighbors.

a) Show A's routing table after 1 round of advertisements
b) Show A's routing table after 2 rounds
c) How many rounds until convergence?

<details>
<summary>Solution</summary>

**After round 1**:
```
A's table:
B: (B, 1)
D: (D, 3)
```

**After round 2**:
A receives from B: {C: 1, E: 2}
A receives from D: {E: 4}
```
A's table:
B: (B, 1)
C: (B, 2)  # through B
D: (D, 3)
E: (B, 3)  # through B (1+2 < 3+4)
```

**After round 3**:
A receives from B: {F: 3} (B learned from C or E)
```
A's table:
B: (B, 1)
C: (B, 2)
D: (D, 3)
E: (B, 3)
F: (B, 4)  # through B
```

**Convergence**: 3 rounds (diameter of network)
</details>

### Problem 2: Count-to-Infinity
```
A -- 1 -- B -- 1 -- C
```

C's link to network X fails. Show DV without/with split horizon.

<details>
<summary>Solution</summary>

**Without split horizon**:
- Round 1: C's route to X becomes ∞
- Round 2: B learns ∞ from C, but A advertises 2 to B (stale)
- Round 3: B updates to 3 (through A)
- Round 4: A updates to 4 (through B)
- Continues until A and B reach ∞ (count to infinity!)

**With split horizon**:
- A doesn't advertise X back to B
- B doesn't advertise X back to A
- Immediate convergence: both mark X unreachable
</details>

### Problem 3: CIDR
Which routing table entry matches `192.168.50.200`?
```
a) 192.168.0.0/16
b) 192.168.50.0/24
c) 192.168.50.128/25
d) 0.0.0.0/0 (default)
```

<details>
<summary>Solution</summary>

**All match, but use longest prefix match**:
- /16: matches (192.168.x.x)
- /24: matches (192.168.50.x)
- /25: matches (192.168.50.128-255)
- /0: matches everything

**Winner**: `192.168.50.128/25` (/25 is most specific)
</details>

### Problem 4: BGP Policy
```
AS1 (ISP) -- peer -- AS2 (ISP)
  |                     |
customer             customer
  |                     |
AS3                   AS4
```

AS3 advertises prefix P. Will AS1 advertise P to AS2?

<details>
<summary>Solution</summary>

**No**.

AS1 learns P from customer AS3. Gao-Rexford rules:
- Customer routes → advertise to everyone (customers, peers, providers)

Wait, actually **Yes**! Customer routes DO propagate to peers.

**Yes, AS1 advertises P to AS2** (peer relationship allows customer route propagation).

AS2 will NOT re-advertise P to AS1 (peer route doesn't go back to peers).
</details>

## Key Takeaways

1. **Distance Vector**: Simple, but slow convergence and count-to-infinity issues
2. **Link State**: Faster, more robust, but more overhead
3. **CIDR**: Longest prefix match enables route aggregation
4. **BGP**: Policy-based routing between autonomous systems
5. **Routing ≠ Forwarding**: Control plane vs data plane

## CLI Practice

```bash
# View routing table
netstat -rn
# or
ip route show

# Trace route (see routing in action)
traceroute 8.8.8.8

# BGP looking glass (view real BGP routes)
# Visit: bgp.he.net

# Check AS number for IP
whois 8.8.8.8 | grep -i origin
```

## Resources

- Textbook: [Routing chapters](https://textbook.cs168.io)
- RFCs: RIP (2453), OSPF (2328), BGP (4271)
- Visualization: [bgp.he.net](https://bgp.he.net)
