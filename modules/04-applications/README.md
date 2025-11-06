# Module 4: Application Layer

## Overview
Application layer protocols enable user-facing services. Focus on DNS (name resolution) and HTTP (web).

## Key Concepts

### 1. DNS (Domain Name System)

**Purpose**: Translate human-readable names to IP addresses

```
www.berkeley.edu → 128.32.244.172
```

**Hierarchy**:
```
                    .
                   / \
                 com  edu  org ...
                /      |
            google  berkeley  stanford
            /          |
          www        www  cs  mail
```

**DNS Query Types**:
- **A**: IPv4 address
- **AAAA**: IPv6 address
- **CNAME**: Canonical name (alias)
- **MX**: Mail server
- **NS**: Name server

#### DNS Resolution Process

```python
def dns_resolve(domain):
    """Simplified DNS resolution"""

    # 1. Check local cache
    if domain in cache:
        return cache[domain]

    # 2. Query root server for TLD nameserver
    tld = domain.split('.')[-1]  # e.g., 'com'
    tld_ns = query_server('.', f'NS for {tld}')

    # 3. Query TLD nameserver for authoritative NS
    auth_ns = query_server(tld_ns, f'NS for {domain}')

    # 4. Query authoritative server for IP
    ip = query_server(auth_ns, f'A for {domain}')

    # 5. Cache result
    cache[domain] = ip
    return ip

# Example: resolve www.google.com
# 1. Query root → "com NS is a.gtld-servers.net"
# 2. Query a.gtld-servers.net → "google.com NS is ns1.google.com"
# 3. Query ns1.google.com → "www.google.com A is 142.250.185.46"
```

**DNS Packet Structure**:
```python
class DNSHeader:
    def __init__(self):
        self.id = 0          # Transaction ID
        self.flags = 0       # QR, opcode, AA, TC, RD, RA, rcode
        self.qdcount = 0     # Number of questions
        self.ancount = 0     # Number of answers
        self.nscount = 0     # Number of authority records
        self.arcount = 0     # Number of additional records

class DNSQuestion:
    def __init__(self, name, qtype, qclass):
        self.name = name     # Domain name
        self.qtype = qtype   # Query type (A, AAAA, etc.)
        self.qclass = qclass # Usually IN (Internet)

class DNSAnswer:
    def __init__(self, name, rtype, rclass, ttl, rdata):
        self.name = name
        self.rtype = rtype
        self.rclass = rclass
        self.ttl = ttl       # Time to live (cache duration)
        self.rdata = rdata   # Resource data (IP address, etc.)
```

**Simple DNS Query**:
```python
import socket
import struct

def dns_query(domain, query_type='A', dns_server='8.8.8.8'):
    """Send DNS query and parse response"""

    # Build query packet
    transaction_id = 0x1234
    flags = 0x0100  # Standard query, recursion desired

    # Encode domain name
    encoded_name = b''
    for label in domain.split('.'):
        encoded_name += bytes([len(label)]) + label.encode()
    encoded_name += b'\x00'  # Null terminator

    # Query type: A=1, AAAA=28, MX=15
    qtype = 1 if query_type == 'A' else 28

    # Build packet
    header = struct.pack('>HHHHHH', transaction_id, flags, 1, 0, 0, 0)
    question = encoded_name + struct.pack('>HH', qtype, 1)
    query = header + question

    # Send query
    sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
    sock.sendto(query, (dns_server, 53))

    # Receive response
    response, _ = sock.recvfrom(512)
    sock.close()

    # Parse response (simplified)
    # Skip header and question, parse answers
    return parse_dns_response(response)

# Usage
ip = dns_query('www.berkeley.edu')
print(f"IP: {ip}")
```

**DNS Caching**:
- Browser cache: ~1 minute
- OS cache: Minutes to hours
- Recursive resolver cache: Based on TTL

### 2. HTTP (Hypertext Transfer Protocol)

**Purpose**: Request/response protocol for web resources

#### HTTP Request Structure

```
GET /index.html HTTP/1.1
Host: www.berkeley.edu
User-Agent: Mozilla/5.0
Accept: text/html
Connection: keep-alive

[optional body]
```

**HTTP Methods**:
- **GET**: Retrieve resource
- **POST**: Submit data
- **PUT**: Update resource
- **DELETE**: Remove resource
- **HEAD**: Get headers only
- **OPTIONS**: Query supported methods

#### HTTP Response Structure

```
HTTP/1.1 200 OK
Date: Mon, 01 Jan 2024 12:00:00 GMT
Server: Apache/2.4
Content-Type: text/html
Content-Length: 1234
Connection: keep-alive

<!DOCTYPE html>
<html>
...
</html>
```

**Status Codes**:
- **1xx**: Informational
- **2xx**: Success (200 OK, 201 Created)
- **3xx**: Redirection (301 Moved, 302 Found, 304 Not Modified)
- **4xx**: Client error (404 Not Found, 403 Forbidden)
- **5xx**: Server error (500 Internal Error, 503 Service Unavailable)

#### Simple HTTP Client

```python
import socket

def http_get(host, path='/'):
    """Make HTTP GET request"""

    # Build request
    request = f"GET {path} HTTP/1.1\r\n"
    request += f"Host: {host}\r\n"
    request += "Connection: close\r\n"
    request += "\r\n"

    # Connect to server
    sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    sock.connect((host, 80))

    # Send request
    sock.sendall(request.encode())

    # Receive response
    response = b''
    while True:
        chunk = sock.recv(4096)
        if not chunk:
            break
        response += chunk

    sock.close()

    # Parse response
    headers, _, body = response.partition(b'\r\n\r\n')
    return headers.decode(), body.decode()

# Usage
headers, body = http_get('www.example.com', '/')
print("Headers:", headers)
print("Body:", body[:500])
```

#### HTTP/1.1 vs HTTP/2 vs HTTP/3

**HTTP/1.1**:
- Text-based protocol
- One request per connection (or pipelined)
- Head-of-line blocking

**HTTP/2**:
- Binary protocol
- Multiplexing: Multiple streams on one connection
- Server push
- Header compression

**HTTP/3**:
- Uses QUIC (UDP-based)
- No head-of-line blocking
- Faster connection setup (0-RTT)

```python
# Conceptual comparison

# HTTP/1.1: Sequential
for resource in [html, css, js, image]:
    connect()
    request(resource)
    receive(resource)
    close()

# HTTP/2: Multiplexed on single connection
connection = connect()
for resource in [html, css, js, image]:
    request(resource)  # All on same connection
    # Responses can arrive in any order

# HTTP/3: QUIC-based
connection = quic_connect()  # 0-RTT handshake
for resource in [html, css, js, image]:
    request(resource)  # Independent streams, no HOL blocking
```

### 3. REST APIs

**Principles**:
- **Stateless**: Each request contains all context
- **Resource-based**: URLs represent resources
- **HTTP methods**: CRUD operations
- **Standard formats**: JSON, XML

```python
import requests
import json

# GET: Retrieve resource
response = requests.get('https://api.github.com/users/berkeley')
user = response.json()
print(f"Name: {user['name']}")

# POST: Create resource
data = {'title': 'New Issue', 'body': 'Description'}
response = requests.post(
    'https://api.github.com/repos/owner/repo/issues',
    headers={'Authorization': 'token YOUR_TOKEN'},
    json=data
)

# PUT: Update resource
data = {'title': 'Updated Title'}
response = requests.put(
    'https://api.github.com/repos/owner/repo/issues/1',
    headers={'Authorization': 'token YOUR_TOKEN'},
    json=data
)

# DELETE: Remove resource
response = requests.delete(
    'https://api.github.com/repos/owner/repo/issues/1',
    headers={'Authorization': 'token YOUR_TOKEN'}
)
```

### 4. Cookies and Sessions

**Problem**: HTTP is stateless, but need to maintain state (login, shopping cart)

**Solution: Cookies**

```python
# Server response
HTTP/1.1 200 OK
Set-Cookie: session_id=abc123; Path=/; HttpOnly; Secure

# Subsequent client requests
GET /profile HTTP/1.1
Cookie: session_id=abc123
```

**Simple cookie handling**:
```python
from http.server import HTTPServer, BaseHTTPRequestHandler
from http.cookies import SimpleCookie
import uuid

sessions = {}  # session_id -> user_data

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        # Parse cookies
        cookies = SimpleCookie(self.headers.get('Cookie'))

        session_id = cookies.get('session_id')
        if session_id:
            # Existing session
            user_data = sessions.get(session_id.value, {})
        else:
            # New session
            session_id = str(uuid.uuid4())
            sessions[session_id] = {}
            user_data = {}

        # Send response with cookie
        self.send_response(200)
        self.send_header('Content-type', 'text/html')
        self.send_header('Set-Cookie', f'session_id={session_id}; Path=/; HttpOnly')
        self.end_headers()

        self.wfile.write(f"Session: {session_id}\n".encode())
        self.wfile.write(f"Data: {user_data}\n".encode())
```

## Practice Problems

### Problem 1: DNS Resolution
How many DNS queries for first visit to `www.cs.berkeley.edu`?

<details>
<summary>Solution</summary>

**Worst case (no caching): 4 queries**
1. Query root: "Where is .edu nameserver?"
2. Query .edu NS: "Where is berkeley.edu nameserver?"
3. Query berkeley.edu NS: "Where is cs.berkeley.edu nameserver?"
4. Query cs.berkeley.edu NS: "What is IP of www.cs.berkeley.edu?"

**With caching**: 1-2 queries (likely have .edu cached)
</details>

### Problem 2: HTTP GET
What's wrong with this request?
```
GET /index.html HTTP/1.1
User-Agent: Mozilla/5.0

```

<details>
<summary>Solution</summary>

**Missing Host header!**

HTTP/1.1 requires `Host:` header for virtual hosting:
```
GET /index.html HTTP/1.1
Host: www.example.com
User-Agent: Mozilla/5.0

```
</details>

### Problem 3: HTTP Status Code
User requests `http://example.com` (no HTTPS). Server responds `301 Moved Permanently` with `Location: https://example.com`. What should browser do?

<details>
<summary>Solution</summary>

**Automatically redirect to HTTPS version**:
1. Receive 301 response
2. Extract `Location` header: `https://example.com`
3. Make new request to HTTPS URL
4. Cache redirect (301 is permanent)

Future requests should go directly to HTTPS.
</details>

### Problem 4: DNS TTL
DNS record has TTL=300 (5 minutes). User visits site at 1:00pm. Visits again at 1:04pm. Does browser query DNS?

<details>
<summary>Solution</summary>

**No**. TTL=300 seconds means cache entry valid for 5 minutes.

At 1:04pm (4 minutes later), cached entry still valid. Use cached IP.

At 1:06pm (6 minutes later), cache expired, query DNS again.
</details>

## Key Takeaways

1. **DNS**: Hierarchical name resolution with caching
2. **HTTP**: Stateless request-response protocol
3. **REST**: Resource-oriented API design
4. **Cookies**: Maintain state across requests
5. **HTTP/2+**: Multiplexing and performance improvements

## CLI Practice

```bash
# DNS lookup
dig www.berkeley.edu
nslookup www.berkeley.edu

# Trace DNS resolution
dig +trace www.berkeley.edu

# HTTP request
curl -v http://www.example.com

# See HTTP headers
curl -I https://www.berkeley.edu

# POST request
curl -X POST -H "Content-Type: application/json" \
  -d '{"key":"value"}' https://api.example.com/endpoint
```

## Resources

- RFC 1035: DNS
- RFC 2616: HTTP/1.1
- RFC 7540: HTTP/2
- [HTTP Status Codes](https://httpstatuses.com)
