# Module 5: End-to-End Connectivity

## Overview
How packets actually travel from application to destination, connecting all layers.

## Key Technologies

### 1. Ethernet (Layer 2)

**Purpose**: Local network communication using MAC addresses

**MAC Address**: 48-bit hardware address (e.g., `00:1A:2B:3C:4D:5E`)

**Ethernet Frame**:
```
┌──────────┬──────────┬──────┬─────────┬─────┐
│ Dst MAC  │ Src MAC  │ Type │ Payload │ FCS │
│ 6 bytes  │ 6 bytes  │ 2    │ 46-1500 │ 4   │
└──────────┴──────────┴──────┴─────────┴─────┘
```

**Frame Types**:
- **0x0800**: IPv4
- **0x0806**: ARP
- **0x86DD**: IPv6

```python
def parse_ethernet_frame(frame_bytes):
    """Parse Ethernet frame"""
    dst_mac = ':'.join(f'{b:02x}' for b in frame_bytes[0:6])
    src_mac = ':'.join(f'{b:02x}' for b in frame_bytes[6:12])
    eth_type = int.from_bytes(frame_bytes[12:14], 'big')

    payload = frame_bytes[14:-4]  # Exclude FCS
    fcs = frame_bytes[-4:]

    return {
        'dst_mac': dst_mac,
        'src_mac': src_mac,
        'type': f'0x{eth_type:04x}',
        'payload': payload,
        'fcs': fcs.hex()
    }
```

### 2. ARP (Address Resolution Protocol)

**Purpose**: Map IP address → MAC address on local network

**Process**:
1. Host wants to send to IP `192.168.1.5`
2. Broadcasts: "Who has 192.168.1.5? Tell 192.168.1.10"
3. Host with `192.168.1.5` replies: "I'm at MAC `AA:BB:CC:DD:EE:FF`"
4. Sender caches mapping

```python
class ARPCache:
    def __init__(self):
        self.cache = {}  # IP -> MAC mapping
        self.timeout = 300  # 5 minutes

    def lookup(self, ip):
        """Return MAC for IP, or None if not in cache"""
        return self.cache.get(ip)

    def add(self, ip, mac):
        """Add IP -> MAC mapping"""
        self.cache[ip] = mac

    def send_arp_request(self, target_ip, my_ip, my_mac):
        """Broadcast ARP request"""
        arp_packet = {
            'op': 'request',
            'sender_mac': my_mac,
            'sender_ip': my_ip,
            'target_mac': '00:00:00:00:00:00',
            'target_ip': target_ip
        }
        broadcast_mac = 'ff:ff:ff:ff:ff:ff'
        send_ethernet(dst=broadcast_mac, type=0x0806, payload=arp_packet)

    def handle_arp_reply(self, arp_packet):
        """Process ARP reply and update cache"""
        sender_ip = arp_packet['sender_ip']
        sender_mac = arp_packet['sender_mac']
        self.add(sender_ip, sender_mac)

# Example usage
arp = ARPCache()

# Want to send to 192.168.1.5
target_ip = '192.168.1.5'
mac = arp.lookup(target_ip)

if not mac:
    # Not in cache, send ARP request
    arp.send_arp_request(target_ip, '192.168.1.10', 'aa:bb:cc:dd:ee:ff')
    # Wait for reply...
    mac = arp.lookup(target_ip)

# Now have MAC, can send packet
send_ethernet(dst=mac, payload=ip_packet)
```

**ARP Spoofing Attack**:
```python
# Attacker sends fake ARP reply
fake_arp = {
    'op': 'reply',
    'sender_mac': 'ATTACKER_MAC',
    'sender_ip': '192.168.1.1',  # Gateway IP
    'target_mac': 'VICTIM_MAC',
    'target_ip': 'VICTIM_IP'
}
# Victim now thinks attacker is gateway → MitM attack
```

### 3. DHCP (Dynamic Host Configuration Protocol)

**Purpose**: Automatically assign IP addresses to hosts

**DORA Process**:
1. **Discover**: Client broadcasts "I need an IP"
2. **Offer**: DHCP server offers IP address
3. **Request**: Client requests offered IP
4. **Acknowledge**: Server confirms assignment

```python
class DHCPServer:
    def __init__(self, ip_pool):
        self.ip_pool = ip_pool  # Available IPs
        self.leases = {}  # MAC -> (IP, expiry)

    def handle_discover(self, client_mac):
        """Handle DHCP Discover"""
        if client_mac in self.leases:
            # Existing lease
            ip, _ = self.leases[client_mac]
        else:
            # New lease
            ip = self.ip_pool.pop()

        # Send Offer
        return {
            'type': 'OFFER',
            'offered_ip': ip,
            'subnet_mask': '255.255.255.0',
            'gateway': '192.168.1.1',
            'dns': ['8.8.8.8', '8.8.4.4'],
            'lease_time': 86400  # 24 hours
        }

    def handle_request(self, client_mac, requested_ip):
        """Handle DHCP Request"""
        # Assign IP and record lease
        self.leases[client_mac] = (requested_ip, time.time() + 86400)

        # Send ACK
        return {
            'type': 'ACK',
            'assigned_ip': requested_ip,
            'subnet_mask': '255.255.255.0',
            'gateway': '192.168.1.1',
            'dns': ['8.8.8.8', '8.8.4.4'],
            'lease_time': 86400
        }

# Client side
class DHCPClient:
    def obtain_ip(self):
        # 1. Send Discover
        broadcast({
            'type': 'DISCOVER',
            'client_mac': self.mac
        })

        # 2. Receive Offer
        offer = receive_dhcp()
        offered_ip = offer['offered_ip']

        # 3. Send Request
        broadcast({
            'type': 'REQUEST',
            'client_mac': self.mac,
            'requested_ip': offered_ip
        })

        # 4. Receive ACK
        ack = receive_dhcp()
        self.ip = ack['assigned_ip']
        self.gateway = ack['gateway']
        self.dns = ack['dns']

        print(f"Obtained IP: {self.ip}")
```

### 4. NAT (Network Address Translation)

**Purpose**: Allow multiple devices to share single public IP

**How it works**:
```
Private Network           NAT Router              Internet
┌──────────────┐         ┌─────────┐         ┌──────────┐
│ 192.168.1.10 │ ──────> │ Public: │ ──────> │ Server   │
│ port 5000    │         │ 1.2.3.4 │         │ 5.6.7.8  │
└──────────────┘         │ port    │         │ port 80  │
                         │ 60000   │         └──────────┘
                         └─────────┘
```

**NAT Translation Table**:
```
Internal            External            Destination
192.168.1.10:5000   1.2.3.4:60000       5.6.7.8:80
192.168.1.11:5001   1.2.3.4:60001       9.10.11.12:443
```

```python
class NATRouter:
    def __init__(self, public_ip):
        self.public_ip = public_ip
        self.table = {}  # (internal_ip, internal_port) -> external_port
        self.next_port = 60000

    def translate_outbound(self, internal_ip, internal_port, dest_ip, dest_port):
        """Translate outgoing packet"""
        key = (internal_ip, internal_port)

        if key not in self.table:
            # Allocate new external port
            self.table[key] = self.next_port
            self.next_port += 1

        external_port = self.table[key]

        # Rewrite packet
        return {
            'src_ip': self.public_ip,
            'src_port': external_port,
            'dst_ip': dest_ip,
            'dst_port': dest_port
        }

    def translate_inbound(self, external_port, src_ip, src_port):
        """Translate incoming packet"""
        # Find internal address
        for (internal_ip, internal_port), ext_port in self.table.items():
            if ext_port == external_port:
                return {
                    'src_ip': src_ip,
                    'src_port': src_port,
                    'dst_ip': internal_ip,
                    'dst_port': internal_port
                }

        # No mapping found, drop packet
        return None

# Example
nat = NATRouter('1.2.3.4')

# Internal host 192.168.1.10:5000 sends to 5.6.7.8:80
outbound = nat.translate_outbound('192.168.1.10', 5000, '5.6.7.8', 80)
print(f"Outbound: {outbound}")  # src=1.2.3.4:60000

# Reply from 5.6.7.8:80 to 1.2.3.4:60000
inbound = nat.translate_inbound(60000, '5.6.7.8', 80)
print(f"Inbound: {inbound}")  # dst=192.168.1.10:5000
```

**NAT Types**:
- **SNAT**: Source NAT (most common)
- **DNAT**: Destination NAT (port forwarding)
- **PAT**: Port Address Translation

### 5. TLS/SSL (Transport Layer Security)

**Purpose**: Encrypt and authenticate HTTP traffic (HTTPS)

**TLS Handshake**:
```
Client                                Server
  │                                      │
  │  ClientHello (ciphers, random)      │
  ├────────────────────────────────────>│
  │                                      │
  │  ServerHello (cipher, random)       │
  │  Certificate (public key)            │
  │  ServerHelloDone                     │
  │<────────────────────────────────────┤
  │                                      │
  │  ClientKeyExchange (pre-master)     │
  │  ChangeCipherSpec                    │
  │  Finished (encrypted)                │
  ├────────────────────────────────────>│
  │                                      │
  │  ChangeCipherSpec                    │
  │  Finished (encrypted)                │
  │<────────────────────────────────────┤
  │                                      │
  │  Encrypted Application Data          │
  │<───────────────────────────────────>│
```

**Python TLS Client**:
```python
import ssl
import socket

def https_get(host, path='/'):
    """Make HTTPS request"""

    # Create SSL context
    context = ssl.create_default_context()

    # Connect
    with socket.create_connection((host, 443)) as sock:
        with context.wrap_socket(sock, server_hostname=host) as ssock:
            # Verify certificate
            cert = ssock.getpeercert()
            print(f"Certificate: {cert['subject']}")

            # Send request
            request = f"GET {path} HTTP/1.1\r\nHost: {host}\r\nConnection: close\r\n\r\n"
            ssock.sendall(request.encode())

            # Receive response
            response = b''
            while True:
                chunk = ssock.recv(4096)
                if not chunk:
                    break
                response += chunk

            return response.decode()

# Usage
html = https_get('www.example.com', '/')
print(html)
```

### 6. Complete Request Flow

**Scenario**: Browse to `https://www.berkeley.edu/index.html`

```python
def complete_request_flow(url):
    """Trace complete packet flow"""

    # 1. Parse URL
    protocol, host, path = parse_url(url)  # https, www.berkeley.edu, /index.html

    # 2. DNS Lookup
    ip = dns_resolve(host)  # 128.32.244.172
    print(f"[DNS] {host} → {ip}")

    # 3. Check if IP is local or need gateway
    if not is_local(ip):
        next_hop_ip = get_gateway()  # 192.168.1.1
    else:
        next_hop_ip = ip

    # 4. ARP for next hop MAC
    mac = arp_lookup(next_hop_ip)
    print(f"[ARP] {next_hop_ip} → {mac}")

    # 5. TCP connection (through TLS)
    tcp_socket = tcp_connect(ip, 443)
    print(f"[TCP] 3-way handshake complete")

    # 6. TLS handshake
    tls_socket = tls_handshake(tcp_socket, host)
    print(f"[TLS] Encrypted channel established")

    # 7. HTTP request
    request = f"GET {path} HTTP/1.1\r\nHost: {host}\r\n\r\n"
    tls_socket.send(request.encode())
    print(f"[HTTP] GET {path}")

    # 8. Receive response
    response = tls_socket.recv()
    print(f"[HTTP] Received {len(response)} bytes")

    # Packet at each layer:
    print("\nPacket layers:")
    print("┌────────────────────────────┐")
    print("│ HTTP GET /index.html       │ Application")
    print("├────────────────────────────┤")
    print("│ TLS (encrypted)            │ Presentation/Session")
    print("├────────────────────────────┤")
    print("│ TCP src:50000 dst:443      │ Transport")
    print("├────────────────────────────┤")
    print("│ IP src:192.168.1.10        │ Network")
    print("│    dst:128.32.244.172      │")
    print("├────────────────────────────┤")
    print("│ Ethernet src:MY_MAC        │ Data Link")
    print("│          dst:GATEWAY_MAC   │")
    print("└────────────────────────────┘")

    return response
```

## Practice Problems

### Problem 1: ARP
Host A (192.168.1.10) wants to send to Host B (192.168.1.20) on same network. What happens first?

<details>
<summary>Solution</summary>

1. **Check ARP cache** for 192.168.1.20
2. If not found, **broadcast ARP request**:
   - "Who has 192.168.1.20? Tell 192.168.1.10"
   - Dst MAC: ff:ff:ff:ff:ff:ff (broadcast)
3. Host B responds with its MAC
4. Host A caches mapping
5. Host A sends packet using B's MAC
</details>

### Problem 2: DHCP
New device connects to network. Order the DHCP messages.

<details>
<summary>Solution</summary>

**DORA**:
1. **Discover**: Client broadcasts "I need IP"
2. **Offer**: Server offers IP address
3. **Request**: Client requests that IP
4. **ACK**: Server acknowledges

All use UDP port 67 (server) and 68 (client).
</details>

### Problem 3: NAT
Internal host 192.168.1.5:3000 connects to 8.8.8.8:80 through NAT router (public IP: 1.2.3.4). What does server see?

<details>
<summary>Solution</summary>

Server sees: **1.2.3.4:60000 → 8.8.8.8:80**

NAT rewrites:
- Source IP: 192.168.1.5 → 1.2.3.4
- Source port: 3000 → 60000 (NAT-assigned)
- Destination unchanged

Reply goes to 1.2.3.4:60000, NAT translates back to 192.168.1.5:3000.
</details>

## Key Takeaways

1. **Ethernet**: Layer 2 local delivery using MAC addresses
2. **ARP**: Maps IP to MAC on local network
3. **DHCP**: Automatic IP address assignment
4. **NAT**: IP address translation for private networks
5. **TLS**: Encryption and authentication for secure communication
6. **End-to-End**: All layers work together for application delivery

## CLI Practice

```bash
# View ARP cache
arp -a

# View routing table and gateway
netstat -rn

# Check DHCP lease
ipconfig getpacket en0  # macOS
cat /var/lib/dhcp/dhclient.leases  # Linux

# Test TLS
openssl s_client -connect www.berkeley.edu:443

# Capture packets (see all layers)
sudo tcpdump -i any -n host www.google.com
```

## Resources

- RFC 826: ARP
- RFC 2131: DHCP
- RFC 3022: NAT
- RFC 8446: TLS 1.3
- [Wireshark](https://www.wireshark.org) for packet analysis
