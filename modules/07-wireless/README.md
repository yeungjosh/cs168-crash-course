# Module 7: Wireless Networks

## Overview
Wireless communication has unique challenges: shared medium, interference, mobility, limited bandwidth.

## Key Concepts

### 1. Wireless Link Characteristics

**Challenges vs Wired**:
- **Attenuation**: Signal weakens with distance
- **Interference**: Other devices, obstacles
- **Multipath**: Reflections cause fading
- **Hidden terminal**: Can't hear all senders
- **Mobility**: Topology changes

**Signal Strength**:
```python
import math

def path_loss(distance, frequency, tx_power):
    """Calculate received power using Friis equation"""
    # Simplified: Free-space path loss
    wavelength = 3e8 / frequency  # c / f
    path_loss_db = 20 * math.log10(distance) + 20 * math.log10(frequency) - 147.55

    rx_power = tx_power - path_loss_db
    return rx_power

# Example: WiFi at 2.4 GHz, 100mW (20 dBm) transmit power
distance = 10  # meters
freq = 2.4e9   # Hz
tx = 20        # dBm

rx = path_loss(distance, freq, tx)
print(f"Received power at {distance}m: {rx:.2f} dBm")
```

**SNR (Signal-to-Noise Ratio)**:
```
SNR(dB) = Signal(dBm) - Noise(dBm)

Higher SNR → Higher bitrate possible
```

### 2. Medium Access Control (MAC)

**Problem**: Multiple devices share wireless channel

**ALOHA** (Naive approach):
```python
def aloha_transmit(data):
    """Transmit whenever you want"""
    while True:
        send(data)
        if receive_ack(timeout=1.0):
            break  # Success
        # Collision! Wait random time
        time.sleep(random.uniform(0, 1))

# Problem: ~18% max throughput due to collisions
```

**Slotted ALOHA**:
```python
def slotted_aloha_transmit(data):
    """Transmit only at slot boundaries"""
    while True:
        wait_for_next_slot()
        send(data)
        if receive_ack():
            break
        # Collision in slot
        # Wait random number of slots
        wait_slots(random.randint(0, 2**attempt))

# Better: ~37% max throughput
```

**CSMA/CA (Carrier Sense Multiple Access with Collision Avoidance)**:
WiFi uses this!

```python
class CSMACA:
    def __init__(self):
        self.backoff_window = 16

    def transmit(self, data):
        """802.11 DCF (Distributed Coordination Function)"""
        while True:
            # 1. Sense channel
            if self.is_channel_busy():
                self.wait_until_idle()

            # 2. Wait DIFS (DCF Interframe Space)
            time.sleep(DIFS)

            # 3. Backoff (if previously deferred)
            backoff = random.randint(0, self.backoff_window - 1)
            for i in range(backoff):
                time.sleep(SLOT_TIME)
                if self.is_channel_busy():
                    # Freeze backoff counter
                    backoff = backoff - i
                    self.wait_until_idle()

            # 4. Transmit
            send(data)

            # 5. Wait for ACK
            if receive_ack(timeout=ACK_TIMEOUT):
                self.backoff_window = 16  # Reset
                return
            else:
                # Collision or loss - exponential backoff
                self.backoff_window = min(self.backoff_window * 2, 1024)

# Key difference from Ethernet CSMA/CD:
# - Can't detect collisions while transmitting (half-duplex)
# - Use ACKs to confirm successful transmission
```

### 3. Hidden Terminal Problem

```
A ←--→ B ←--→ C

A and C can't hear each other
Both transmit to B → collision at B
```

**Solution: RTS/CTS**:
```python
def rts_cts_transmit(data):
    """Request-to-Send / Clear-to-Send"""

    # 1. A sends RTS to B
    send_rts(destination='B', duration=calculate_duration(data))

    # 2. B responds CTS (heard by A and C)
    cts = wait_for_cts()

    # 3. C hears CTS, knows to wait
    # 4. A sends data
    send(data)

    # 5. B sends ACK
    wait_for_ack()

# All nodes hearing CTS/RTS set NAV (Network Allocation Vector)
# NAV: How long to defer
```

**Exposed Terminal Problem**:
```
A ←--→ B     C ←--→ D

B transmitting to A
C wants to transmit to D (doesn't interfere)
But C hears B, defers unnecessarily
```

### 4. WiFi (802.11)

**Frame Structure**:
```
┌─────────┬────────┬───────┬──────────┬──────────┬──────────┬─────┬─────┐
│Frame Ctl│Duration│ Addr1 │  Addr2   │  Addr3   │  Seq Ctl │Data │ FCS │
│ 2 bytes │ 2      │ 6     │    6     │    6     │    2     │ var │  4  │
└─────────┴────────┴───────┴──────────┴──────────┴──────────┴─────┴─────┘
```

**4 Address Fields** (for AP mode):
- Addr1: Receiver (AP or client)
- Addr2: Transmitter (AP or client)
- Addr3: Source/Destination depending on direction
- Addr4: Used in WDS (mesh)

**WiFi Standards**:
```
802.11b:  11 Mbps     (2.4 GHz)
802.11g:  54 Mbps     (2.4 GHz)
802.11n:  600 Mbps    (2.4/5 GHz, MIMO)
802.11ac: 1.3 Gbps    (5 GHz, wider channels)
802.11ax: 9.6 Gbps    (2.4/5/6 GHz, WiFi 6)
```

**Rate Adaptation**:
```python
class MinstrelRateControl:
    """WiFi rate adaptation algorithm"""

    def __init__(self, rates):
        self.rates = rates  # Available bitrates
        self.stats = {rate: {'success': 0, 'attempts': 0} for rate in rates}
        self.current_rate = rates[0]

    def update(self, rate, success):
        """Update statistics"""
        self.stats[rate]['attempts'] += 1
        if success:
            self.stats[rate]['success'] += 1

    def select_rate(self):
        """Choose best rate based on throughput"""
        best_rate = self.rates[0]
        best_throughput = 0

        for rate in self.rates:
            s = self.stats[rate]
            if s['attempts'] > 0:
                success_rate = s['success'] / s['attempts']
                throughput = rate * success_rate

                if throughput > best_throughput:
                    best_throughput = throughput
                    best_rate = rate

        self.current_rate = best_rate
        return best_rate

# Adaptively choose bitrate based on channel quality
```

### 5. Cellular Networks

**Architecture**:
```
┌──────────┐      ┌──────────┐      ┌──────────┐
│  Mobile  │ ←──→ │Base Statn│ ←──→ │  Core    │ ←──→ Internet
│  Device  │  Air │  (eNB)   │ Fiber│ Network  │
└──────────┘      └──────────┘      └──────────┘
```

**Frequency Reuse**:
```
Cells use same frequencies, but separated spatially
Pattern: 7-cell reuse

    1 - 2 - 3
   / \ / \ / \
  7 - 1 - 2 - 3
 / \ / \ / \ /
3 - 7 - 1 - 2
```

**Handoff**:
```python
class CellularHandoff:
    def __init__(self):
        self.current_cell = None
        self.signal_strength = {}

    def measure_signals(self):
        """Measure nearby base stations"""
        for cell in nearby_cells():
            self.signal_strength[cell] = measure_rssi(cell)

    def should_handoff(self):
        """Determine if handoff needed"""
        current_signal = self.signal_strength[self.current_cell]
        best_cell = max(self.signal_strength, key=self.signal_strength.get)
        best_signal = self.signal_strength[best_cell]

        # Handoff if better signal + hysteresis
        if best_signal > current_signal + HANDOFF_MARGIN:
            return best_cell
        return None

    def handoff(self, new_cell):
        """Perform handoff"""
        # 1. Prepare new cell
        new_cell.allocate_resources(self.device_id)

        # 2. Switch (make-before-break)
        # Briefly connected to both cells
        self.current_cell = new_cell

        # 3. Release old cell
        old_cell.release_resources(self.device_id)
```

**LTE/5G**:
- **LTE**: 4G, ~100 Mbps, IP-based
- **5G NR**: ~1 Gbps, lower latency (<10ms), mmWave

### 6. Mobility

**Mobile IP**:
```python
class MobileIP:
    def __init__(self, home_address):
        self.home_address = home_address
        self.home_agent = None
        self.care_of_address = None  # Temporary address in foreign network

    def move_to_foreign_network(self, foreign_network):
        """Register with home agent"""
        # 1. Obtain care-of address from foreign agent
        self.care_of_address = foreign_network.get_address()

        # 2. Register with home agent
        self.home_agent.register(
            home_address=self.home_address,
            care_of_address=self.care_of_address
        )

    def receive_packet(self, packet):
        """Packet sent to home address"""
        # Home agent intercepts packet
        # Tunnels to care-of address
        # Foreign agent decapsulates and delivers

class HomeAgent:
    def __init__(self):
        self.bindings = {}  # home_address -> care_of_address

    def register(self, home_address, care_of_address):
        self.bindings[home_address] = care_of_address

    def forward_packet(self, packet):
        """Intercept packet to mobile node"""
        if packet.dst_ip in self.bindings:
            # Tunnel packet to care-of address
            care_of = self.bindings[packet.dst_ip]
            tunnel_packet = encapsulate(packet, dst=care_of)
            send(tunnel_packet)
```

## Practice Problems

### Problem 1: CSMA Efficiency
10 nodes, each has packet ready 20% of time. What's probability of successful transmission?

<details>
<summary>Solution</summary>

**Successful transmission**: Exactly 1 node transmits

```
P(success) = n × p × (1-p)^(n-1)
           = 10 × 0.2 × 0.8^9
           = 10 × 0.2 × 0.134
           = 0.268 = 26.8%
```
</details>

### Problem 2: Hidden Terminal
A and C both in range of B, but not each other. Both use CSMA/CA without RTS/CTS. What happens?

<details>
<summary>Solution</summary>

1. A senses channel idle, starts transmitting to B
2. C can't hear A (hidden)
3. C senses channel idle, starts transmitting to B
4. **Collision at B**
5. Neither A nor C receives ACK
6. Both back off and retry

**Fix**: Use RTS/CTS so C hears B's CTS and defers.
</details>

### Problem 3: WiFi Bitrate
SNR = 20 dB. Which 802.11n rate can work?
- 6 Mbps (requires SNR ≥ 5 dB)
- 54 Mbps (requires SNR ≥ 18 dB)
- 130 Mbps (requires SNR ≥ 22 dB)

<details>
<summary>Solution</summary>

**6 Mbps**: ✓ (20 ≥ 5)
**54 Mbps**: ✓ (20 ≥ 18)
**130 Mbps**: ✗ (20 < 22)

Choose **54 Mbps** for best throughput.
</details>

## Key Takeaways

1. **Wireless challenges**: Attenuation, interference, hidden terminals
2. **MAC**: CSMA/CA with backoff, RTS/CTS for hidden terminals
3. **WiFi**: 802.11 standards, rate adaptation, frame structure
4. **Cellular**: Cells, handoff, frequency reuse
5. **Mobility**: Mobile IP handles roaming

## CLI Practice

```bash
# Scan WiFi networks
sudo iwlist wlan0 scan

# Show current WiFi info
iwconfig wlan0

# Monitor WiFi with tcpdump
sudo tcpdump -i wlan0 -e

# Check signal strength
watch -n 1 iwconfig wlan0 | grep Quality
```

## Resources

- [802.11 Standards](https://en.wikipedia.org/wiki/IEEE_802.11)
- [Wireless Networking in the Developing World](http://wndw.net/)
- RFC 5944: Mobile IPv4
