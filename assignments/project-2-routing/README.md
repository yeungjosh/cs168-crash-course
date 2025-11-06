# Project 2: Routing

## Overview

Implement distance-vector routing protocol in Python network simulator. 10 stages covering core routing concepts: Bellman-Ford, split horizon, poison reverse, triggered updates, and route expiry.

**Language**: Python 3
**Key Concepts**: Distance-vector, Bellman-Ford, routing loops, convergence
**Project Structure**: 3 sections, 10 stages total

## Learning Objectives

- Understand distance-vector routing algorithm
- Implement Bellman-Ford equation
- Handle routing loops (count-to-infinity)
- Optimize with split horizon and poison reverse
- Manage dynamic topology (link failures)

## Project Structure

### Section 1: Basic Routing (Stages 1-3)
1. Send initial routes
2. Implement basic Bellman-Ford
3. Handle updates from next-hop

### Section 2: Poison and Split Horizon (Stages 4-6)
4. Poison on link down
5. Split horizon
6. Poison reverse

### Section 3: Advanced Features (Stages 7-10)
7. Triggered updates
8. Route expiry
9. Handle route withdrawal
10. Full integration

## Key Concepts

### 1. Distance Vector Basics

Each router maintains:
```python
{
    'destination': {
        'distance': int,      # Cost to reach destination
        'next_hop': str,      # Which neighbor to use
        'latency': float      # Link latency
    }
}
```

**Bellman-Ford Equation**:
```
D(x) = min over all neighbors v {
    cost(router, v) + D_v(x)
}
```

### 2. Implementation Overview

```python
class DVRouter:
    def __init__(self):
        self.routing_table = {}  # dest -> {distance, next_hop, latency}
        self.neighbors = {}       # port -> {latency, neighbor}

    def add_link(self, port, latency):
        """Add link to neighbor"""
        self.neighbors[port] = {'latency': latency}

    def send_routes(self, port=None):
        """Advertise routing table to neighbors"""
        if port is None:
            # Broadcast to all neighbors
            for p in self.neighbors:
                self.send_routes(p)
        else:
            # Send to specific neighbor
            advertisement = self.build_advertisement(port)
            self.send(advertisement, port)

    def build_advertisement(self, port):
        """Build route advertisement (apply split horizon)"""
        routes = {}
        for dest, info in self.routing_table.items():
            # Apply split horizon: don't advertise back to next hop
            if info['next_hop'] != port:
                routes[dest] = info['distance']
        return routes

    def handle_advertisement(self, src_port, routes):
        """Process advertisement from neighbor"""
        link_cost = self.neighbors[src_port]['latency']
        updated = False

        for dest, their_distance in routes.items():
            new_distance = link_cost + their_distance

            # Rule 1: Bellman-Ford update
            if dest not in self.routing_table or new_distance < self.routing_table[dest]['distance']:
                self.routing_table[dest] = {
                    'distance': new_distance,
                    'next_hop': src_port,
                    'latency': link_cost
                }
                updated = True

            # Rule 2: Update from current next hop
            elif self.routing_table[dest]['next_hop'] == src_port:
                self.routing_table[dest]['distance'] = new_distance
                updated = True

        return updated

    def handle_link_down(self, port):
        """Handle link failure"""
        # Remove routes through failed link
        to_remove = []
        for dest, info in self.routing_table.items():
            if info['next_hop'] == port:
                to_remove.append(dest)

        for dest in to_remove:
            del self.routing_table[dest]
            # Send poison (infinite distance)
            self.send_poison(dest)
```

## Stage-by-Stage Guide

### Stage 1: Send Initial Routes

**Goal**: Advertise directly connected hosts

```python
def send_routes(self, force=False, single_port=None):
    """Send routing table to neighbors"""
    if single_port:
        # Send to specific port
        ad = self.make_advertisement(single_port)
        self.send(ad, single_port)
    else:
        # Broadcast to all neighbors
        for port in self.ports:
            ad = self.make_advertisement(port)
            self.send(ad, port)
```

**Test**: Router should advertise its directly connected hosts to neighbors.

### Stage 2: Basic Bellman-Ford

**Goal**: Update routing table based on advertisements

**Key Logic**:
```python
def handle_rx(self, packet, port):
    """Process received routing packet"""
    if isinstance(packet, RoutePacket):
        link_latency = self.port_latency[port]
        updated = False

        for destination, distance in packet.paths.items():
            new_distance = link_latency + distance

            # New destination or better path?
            if destination not in self.table:
                self.table[destination] = {
                    'port': port,
                    'latency': new_distance
                }
                updated = True
            elif new_distance < self.table[destination]['latency']:
                self.table[destination] = {
                    'port': port,
                    'latency': new_distance
                }
                updated = True

        if updated:
            # Advertise updated routes
            self.send_routes()
```

**Test**: Routers converge to shortest paths.

### Stage 3: Updates From Next-Hop

**Goal**: Always accept updates from current next-hop

**Why**: Next-hop knows best about changes in its part of network

```python
# In handle_rx, add:
current_next_hop = self.table[destination]['port']

if new_distance < self.table[destination]['latency']:
    # Better path
    self.update_route(destination, port, new_distance)
elif current_next_hop == port:
    # Update from current next hop - always accept
    self.update_route(destination, port, new_distance)
    # Even if distance increased!
```

**Test**: Routes update correctly when next-hop's path changes.

### Stage 4: Poison on Link Down

**Goal**: When link fails, immediately advertise infinite distance

**Implementation**:
```python
INFINITY = 16  # Distance representing unreachable

def handle_link_down(self, port):
    """Link failure"""
    poisoned_routes = []

    # Find routes using this port
    for dest in list(self.table.keys()):
        if self.table[dest]['port'] == port:
            poisoned_routes.append(dest)
            del self.table[dest]

    # Immediately advertise poison
    if poisoned_routes:
        for p in self.ports:
            if p != port:  # Don't send to dead port
                poison_packet = RoutePacket()
                for dest in poisoned_routes:
                    poison_packet.add_entry(dest, INFINITY)
                self.send(poison_packet, p)
```

**Test**: Network converges quickly after link failure.

### Stage 5: Split Horizon

**Goal**: Don't advertise route back to where you learned it

```python
def make_advertisement(self, out_port):
    """Build advertisement with split horizon"""
    packet = RoutePacket()

    for dest, info in self.table.items():
        if info['port'] != out_port:  # Split horizon
            packet.add_entry(dest, info['latency'])

    return packet
```

**Why**: Prevents routing loops. If you learned route from X, don't tell X about it.

**Test**: Count-to-infinity resolved faster.

### Stage 6: Poison Reverse

**Goal**: Advertise infinite distance back to next-hop

```python
def make_advertisement(self, out_port):
    """Build advertisement with poison reverse"""
    packet = RoutePacket()

    for dest, info in self.table.items():
        if info['port'] != out_port:
            # Normal route
            packet.add_entry(dest, info['latency'])
        else:
            # Poison reverse: advertise infinity back to next hop
            packet.add_entry(dest, INFINITY)

    return packet
```

**Why**: More aggressive than split horizon. Explicitly tells next-hop "don't route through me."

**Test**: Even faster convergence on failures.

### Stage 7: Triggered Updates

**Goal**: Send updates immediately when routes change, not just periodic

```python
def handle_rx(self, packet, port):
    """Process advertisement with triggered updates"""
    updated_destinations = set()

    for dest, distance in packet.paths.items():
        if self.update_route(dest, port, distance):
            updated_destinations.add(dest)

    if updated_destinations:
        # Immediately send triggered update (not full table)
        self.send_triggered_update(updated_destinations)

def send_triggered_update(self, destinations):
    """Send partial update for changed routes"""
    for port in self.ports:
        packet = RoutePacket()
        for dest in destinations:
            if dest in self.table:
                packet.add_entry(dest, self.table[dest]['latency'])
        self.send(packet, port)
```

**Test**: Convergence time improves significantly.

### Stage 8: Route Expiry

**Goal**: Remove routes that haven't been refreshed

```python
ROUTE_TIMEOUT = 15  # seconds

def __init__(self):
    # ... existing init ...
    self.route_timers = {}  # dest -> expiry_time

def update_route(self, dest, port, latency):
    """Update route and reset timer"""
    self.table[dest] = {'port': port, 'latency': latency}
    self.route_timers[dest] = api.current_time() + ROUTE_TIMEOUT

def handle_timer(self):
    """Check for expired routes"""
    current_time = api.current_time()
    expired = []

    for dest, expiry in self.route_timers.items():
        if current_time > expiry:
            expired.append(dest)

    for dest in expired:
        del self.table[dest]
        del self.route_timers[dest]
        # Send poison for expired route
        self.send_poison(dest)

# Set up periodic timer
api.create_timer(1, self.handle_timer)  # Check every second
```

**Test**: Stale routes removed automatically.

### Stages 9-10: Integration

**Goal**: All features working together

**Full Implementation** (`dv_router.py`):
```python
class DVRouter:
    ROUTE_TIMEOUT = 15
    INFINITY = 16

    def __init__(self):
        self.routing_table = {}
        self.ports = {}
        self.timers = {}

    def handle_link_up(self, port, latency):
        """New link established"""
        self.ports[port] = latency
        self.send_routes()

    def handle_link_down(self, port):
        """Link failed"""
        # Poison routes through this port
        poisoned = []
        for dest, info in list(self.routing_table.items()):
            if info['port'] == port:
                poisoned.append(dest)
                del self.routing_table[dest]

        # Send poison immediately
        if poisoned:
            for p in self.ports:
                if p != port:
                    self.send_poison(poisoned, p)

    def handle_rx(self, packet, port):
        """Process advertisement"""
        link_cost = self.ports[port]
        updated = []

        for dest, distance in packet.paths.items():
            new_distance = link_cost + distance

            # Bellman-Ford
            if dest not in self.routing_table:
                if distance < self.INFINITY:
                    self.routing_table[dest] = {
                        'distance': new_distance,
                        'port': port
                    }
                    self.timers[dest] = api.current_time() + self.ROUTE_TIMEOUT
                    updated.append(dest)
            else:
                current = self.routing_table[dest]

                # Better path or update from next hop
                if new_distance < current['distance'] or current['port'] == port:
                    if distance >= self.INFINITY:
                        # Poison received
                        del self.routing_table[dest]
                        updated.append(dest)
                    else:
                        current['distance'] = new_distance
                        current['port'] = port
                        self.timers[dest] = api.current_time() + self.ROUTE_TIMEOUT
                        updated.append(dest)

        # Triggered update
        if updated:
            self.send_routes()

    def send_routes(self, force=False, single_port=None):
        """Send routing advertisements"""
        ports = [single_port] if single_port else self.ports.keys()

        for port in ports:
            packet = RoutePacket()

            for dest, info in self.routing_table.items():
                if info['port'] == port:
                    # Poison reverse
                    packet.add_entry(dest, self.INFINITY)
                else:
                    # Normal advertisement
                    packet.add_entry(dest, info['distance'])

            self.send(packet, port)

    def handle_timer(self):
        """Check for expired routes"""
        current_time = api.current_time()
        expired = []

        for dest, expiry in self.timers.items():
            if current_time > expiry:
                expired.append(dest)

        for dest in expired:
            del self.routing_table[dest]
            del self.timers[dest]
            self.send_routes()  # Advertise removal

        # Set next timer
        if self.routing_table:
            api.create_timer(1, self.handle_timer)
```

## Testing Strategy

### Local Testing
```bash
# Run simulator
cd simulator
./simulator.py --start-wait=0 --default-switch-type=...

# Run specific test
./simulator.py --scenario=tests/test_simple

# Debug mode
./simulator.py --debug
```

### Debugging Tips

1. **Print routing table**:
```python
def debug_print_table(self):
    print(f"\n=== Router {self.name} ===")
    for dest, info in self.routing_table.items():
        print(f"{dest}: distance={info['distance']}, port={info['port']}")
```

2. **Log advertisements**:
```python
def send_routes(self, port=None):
    print(f"Sending routes from {self.name} to port {port}")
    # ... send logic ...
```

3. **Check convergence**:
- All routers agree on paths
- Routing loops eliminated
- Failed links detected

## Common Pitfalls

1. **Not handling infinity**: Check for `distance >= INFINITY`
2. **Forgetting poison reverse**: Must advertise INFINITY back to next-hop
3. **Timer management**: Reset timer on every update
4. **Triggered updates**: Only send changed routes, not full table
5. **Split horizon vs poison reverse**: Understand the difference!

## Performance Metrics

Good implementation should:
- Converge in O(diameter) rounds
- Minimize routing loops
- Quick recovery from failures (<5 seconds)
- Low message overhead

## Key Concepts Learned

1. **Distance-vector algorithm**: Distributed shortest path computation
2. **Bellman-Ford**: Iterative relaxation of distances
3. **Count-to-infinity**: Problem with bad news propagation
4. **Split horizon/poison reverse**: Solutions to routing loops
5. **Triggered updates**: Faster convergence
6. **Route expiry**: Handle silent failures

## Extensions

After completing project:
1. Implement path vector (like BGP)
2. Add support for link costs (not just latency)
3. Implement equal-cost multipath
4. Add route dampening
5. Compare with link-state (Dijkstra)

## Resources

- **Project Spec**: [fa24.cs168.io/proj2](https://fa24.cs168.io/proj2/)
- **Textbook**: [Distance-Vector Routing](https://textbook.cs168.io)
- **RFCs**: RIP v2 (RFC 2453)
