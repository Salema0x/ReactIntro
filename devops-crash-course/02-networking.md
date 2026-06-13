# Module 2 — Networking

> Networking is where junior DevOps engineers get filtered in interviews. You don't need to be a network engineer, but you must confidently explain how packets flow, debug connectivity, and design basic cloud networks.

Topics: OSI Model · TCP/IP · DNS · DHCP · HTTP/HTTPS · SSL/TLS · Load Balancers · Reverse Proxies · Firewalls · VPN · Subnets · CIDR · NAT.

---

## 2.1 The OSI Model

**What it is.** A 7-layer conceptual model describing how data moves across a network. Memorize it — it's the framework interviewers use to ask "where does X happen?"

| # | Layer | Job | Examples / Devices | DevOps relevance |
|---|-------|-----|---------|------------------|
| 7 | Application | User-facing protocols | HTTP, HTTPS, DNS, SSH, FTP | APIs, web servers |
| 6 | Presentation | Encryption, encoding | TLS/SSL, JPEG, ASCII | HTTPS certs |
| 5 | Session | Sessions/connections | Sockets | keep-alive |
| 4 | Transport | Reliable/unreliable delivery, ports | **TCP, UDP** | ports, LB health checks |
| 3 | Network | Routing between networks, IPs | **IP, ICMP**, routers | subnets, routing, NAT |
| 2 | Data Link | MAC addressing, frames | Ethernet, switches, ARP | VLANs |
| 1 | Physical | Bits on wire | cables, NICs | rarely in cloud |

Mnemonic (top→bottom): **A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing.

**💡 Layer 4 vs Layer 7 (critical for load balancers):**
- **L4 load balancing** routes by IP/port (TCP/UDP), fast, no content awareness. (AWS NLB)
- **L7 load balancing** routes by HTTP content (path, host, headers), can do TLS termination, smart routing. (AWS ALB, Nginx)

**🎯 Interview questions.** "Name the OSI layers." · "Which layer is TCP? IP? HTTP?" (4, 3, 7) · "L4 vs L7 load balancer?" · "What layer does a router operate at vs a switch?" (3 vs 2).

---

## 2.2 TCP/IP

**What it is.** The actual protocol suite the internet runs on (the OSI model is theory; TCP/IP is practice). Often described as 4 layers: Application, Transport, Internet, Link.

**TCP vs UDP — the key comparison:**

| | TCP | UDP |
|---|-----|-----|
| Connection | Connection-oriented (handshake) | Connectionless |
| Reliability | Guaranteed, ordered, retransmits | Best-effort, no guarantee |
| Speed | Slower (overhead) | Faster |
| Use cases | HTTP/S, SSH, DB, email | DNS, video/voice, gaming, DHCP |

**The TCP 3-way handshake (must know):**
```
Client → SYN → Server
Client ← SYN-ACK ← Server
Client → ACK → Server   (connection established)
```
Teardown is a 4-way (FIN/ACK) exchange.

**IP addressing:** IPv4 = 32-bit (`192.168.1.10`), ~4.3B addresses. IPv6 = 128-bit, effectively unlimited. **Ports** identify the service on a host (0–65535; well-known < 1024).

**Essential ports:** 22 SSH, 25 SMTP, 53 DNS, 80 HTTP, 443 HTTPS, 3306 MySQL, 5432 Postgres, 6379 Redis, 27017 MongoDB, 8080 alt-HTTP.

**🎯 Interview questions.** "TCP vs UDP?" · "Explain the 3-way handshake." · "Why is DNS usually UDP?" (speed, small queries) · "What's a socket?" (IP + port pair) · "What's an ephemeral port?"

**🛠️ Exercises.** Use `nc` (netcat) to open a TCP listener and connect to it. Capture a handshake with `tcpdump -i any port 80` or Wireshark.

---

## 2.3 DNS (Domain Name System)

**What it is.** The internet's phonebook: translates human names (`api.example.com`) to IP addresses. Hierarchical and distributed.

**Resolution flow (the classic interview walkthrough):**
```
Browser cache → OS cache → Recursive resolver (ISP/8.8.8.8)
  → Root servers (.) → TLD servers (.com) → Authoritative name server (example.com)
  → returns IP → cached per TTL → browser connects
```

**Record types you must know:**
| Record | Purpose |
|--------|---------|
| **A** | name → IPv4 |
| **AAAA** | name → IPv6 |
| **CNAME** | alias → another name |
| **MX** | mail servers |
| **TXT** | arbitrary text (SPF, domain verification) |
| **NS** | authoritative name servers |
| **SOA** | zone authority info |
| **PTR** | reverse (IP → name) |

**TTL** = how long a record is cached. Lower TTL before a migration so changes propagate fast.

**Tools:**
```bash
dig example.com           # full DNS query (preferred)
dig +short example.com A
dig example.com MX
nslookup example.com
host example.com
cat /etc/resolv.conf      # configured resolvers
cat /etc/hosts            # local static overrides (checked first!)
```

**Why it matters.** "Site is down" is *often* DNS (misconfigured record, expired domain, propagation delay). In AWS this is **Route 53** ([07-cloud-aws.md](./07-cloud-aws.md)).

**🎯 Interview questions.** "Walk me through DNS resolution." · "A vs CNAME?" (IP vs alias) · "Can a root domain be a CNAME?" (no — use A/ALIAS; classic gotcha) · "What is TTL?" · "How do you debug DNS?" (`dig`, check `/etc/hosts`, check resolver, check propagation).

**🛠️ Exercise.** `dig` your favorite site's A, MX, NS, TXT records. Add an entry to `/etc/hosts` mapping a fake domain to `127.0.0.1` and verify it resolves.

**⚠️ Beginner mistakes.** Forgetting DNS caching/TTL when changes "don't work yet"; ignoring `/etc/hosts` overrides; CNAME at apex.

---

## 2.4 DHCP

**What it is.** Dynamic Host Configuration Protocol — automatically assigns IP addresses (plus subnet mask, gateway, DNS) to devices joining a network. Uses the **DORA** exchange: **D**iscover → **O**ffer → **R**equest → **A**ck.

**Why it matters.** In cloud, the VPC/subnet handles this for you (instances get IPs automatically). You mostly need to *understand* it: static vs dynamic IPs, why an instance got a particular IP, DHCP option sets in AWS VPC (custom DNS).

**🎯 Interview questions.** "What does DHCP do?" · "Static vs dynamic IP — when use which?" (servers/static; clients/dynamic) · "What's the DORA process?"

---

## 2.5 HTTP / HTTPS

**What it is.** **HTTP** is the application-layer request/response protocol of the web. **HTTPS** is HTTP over TLS (encrypted).

**Request structure:** method + path + headers + (body). **Methods:** GET (read), POST (create), PUT (replace), PATCH (partial update), DELETE, HEAD, OPTIONS.

**Status codes (memorize the families + key ones):**
- **1xx** informational
- **2xx** success — `200 OK`, `201 Created`, `204 No Content`
- **3xx** redirect — `301` permanent, `302` temporary, `304 Not Modified`
- **4xx** client error — `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `429 Too Many Requests`
- **5xx** server error — `500 Internal`, `502 Bad Gateway`, `503 Service Unavailable`, `504 Gateway Timeout`

> 💡 **502 vs 503 vs 504** is a top DevOps interview question:
> - **502 Bad Gateway** — proxy got an invalid response from upstream (app crashed/returning garbage).
> - **503 Service Unavailable** — server overloaded or no healthy upstreams.
> - **504 Gateway Timeout** — upstream didn't respond in time (slow app/DB).

**Key headers:** `Host`, `Authorization`, `Content-Type`, `Cache-Control`, `X-Forwarded-For` (real client IP behind a proxy), `User-Agent`.

**Tools:**
```bash
curl -v https://example.com           # verbose request/response
curl -I https://example.com           # headers only
curl -X POST -d '{"a":1}' -H "Content-Type: application/json" url
curl -w "%{http_code} %{time_total}\n" -o /dev/null -s url   # timing
wget url
```

**HTTP/1.1 vs HTTP/2 vs HTTP/3:** 1.1 = one request at a time per connection (head-of-line blocking); 2 = multiplexing over one connection; 3 = over QUIC/UDP. Know they exist.

**🎯 Interview questions.** "Difference between 502, 503, 504?" · "GET vs POST vs PUT vs PATCH?" · "What's idempotency? Which methods are idempotent?" (GET/PUT/DELETE yes, POST no) · "What does `X-Forwarded-For` do?" · "Stateless nature of HTTP — implications?".

**🛠️ Exercise.** `curl -v` a site and read every line of the handshake/headers. Reproduce a 404, 301 redirect, and inspect them with `curl -I`.

---

## 2.6 SSL/TLS

**What it is.** Cryptographic protocol that encrypts traffic (TLS is the modern name; "SSL" is the deprecated predecessor, but everyone still says SSL). Provides **encryption**, **integrity**, and **authentication** (you're really talking to example.com).

**The TLS handshake (simplified):**
1. Client Hello (supported ciphers).
2. Server sends its **certificate** (contains public key, signed by a CA).
3. Client verifies cert against trusted **Certificate Authorities**.
4. Key exchange → both derive a shared **symmetric session key**.
5. Encrypted communication using the fast symmetric key.

> 💡 Asymmetric crypto (slow) is used only to *establish* a shared symmetric key (fast) for the actual data. Common interview point.

**Certificates:** issued by CAs (Let's Encrypt = free + automated). Contain domain, public key, validity dates, issuer. **Chain of trust:** leaf → intermediate → root CA (in OS/browser trust store).

**Common operational tasks:** obtaining/renewing certs (`certbot`), TLS termination at the load balancer, debugging expired/mismatched certs.

```bash
openssl s_client -connect example.com:443 -servername example.com   # inspect cert
echo | openssl s_client -connect example.com:443 2>/dev/null | openssl x509 -noout -dates  # expiry
curl -vI https://example.com    # see TLS info
```

**Why it matters.** Expired certs cause outages constantly. Cert management/automation is a core DevOps job.

**🎯 Interview questions.** "How does TLS work / the handshake?" · "Symmetric vs asymmetric encryption — where each used?" · "What is a CA and chain of trust?" · "What's TLS termination?" (decrypt at LB, plain HTTP to backends) · "Self-signed vs CA-signed cert?" · "How do you renew certs automatically?" (certbot + cron / cert-manager in k8s).

**🛠️ Exercise.** Get a free cert with Let's Encrypt for a domain (or generate a self-signed cert), configure Nginx for HTTPS, and inspect it with `openssl s_client`.

**⚠️ Beginner mistakes.** Letting certs expire (set up auto-renewal + monitoring); mixing up SSL/TLS versions; ignoring intermediate certs (incomplete chain).

---

## 2.7 Load Balancers

**What it is.** Distributes incoming traffic across multiple backend servers for **scalability** and **high availability** (if one backend dies, traffic routes to healthy ones).

**Types:**
- **L4 (transport)** — routes by IP/port, very fast. (AWS NLB, HAProxy TCP mode)
- **L7 (application)** — routes by HTTP path/host/headers, TLS termination, smart routing. (AWS ALB, Nginx, HAProxy HTTP mode)

**Algorithms:** Round Robin, Least Connections, IP Hash (sticky by client), Weighted.

**Health checks:** LB periodically probes backends; unhealthy ones are removed from rotation. **Sticky sessions** pin a client to one backend (needed for stateful apps; avoid if you can by making apps stateless).

**Why companies use it.** Horizontal scaling, zero-downtime deploys, fault tolerance, SSL offloading.

**🎯 Interview questions.** "Why use a load balancer?" · "L4 vs L7?" · "What's a health check?" · "What are sticky sessions and their downside?" (uneven load, breaks on backend loss) · "Round robin vs least connections?" · "How do LBs enable zero-downtime deploys?".

**🛠️ Exercise.** Run two backend containers returning different responses; put Nginx in front as a round-robin load balancer; curl repeatedly and watch it alternate; kill one backend and confirm failover.

---

## 2.8 Reverse Proxies

**What it is.** A server that sits *in front of* backend servers and forwards client requests to them (clients never talk to backends directly). Nginx, HAProxy, Traefik, Envoy.

**Reverse proxy vs Forward proxy:**
- **Reverse proxy** — protects/represents the *server* (clients → proxy → servers). For TLS termination, caching, LB, routing.
- **Forward proxy** — represents the *client* (clients → proxy → internet). For corporate egress control, anonymity.

**A load balancer is a *kind of* reverse proxy.** Reverse proxies also do: caching, compression, TLS termination, request routing, rate limiting, serving static files.

**Minimal Nginx reverse proxy:**
```nginx
server {
    listen 80;
    server_name app.example.com;
    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

**🎯 Interview questions.** "Reverse vs forward proxy?" · "Is a load balancer a reverse proxy?" · "Why put Nginx in front of a Node/Python app?" (TLS, static files, buffering, security, multiple apps on one host) · "What headers must you forward?" (`Host`, `X-Forwarded-For`, `X-Real-IP`).

---

## 2.9 Firewalls

**What it is.** Controls network traffic based on rules (allow/deny by IP, port, protocol, direction). Layers: host firewalls (`ufw`, `iptables`, `firewalld`), cloud firewalls (AWS **Security Groups** & **NACLs**), network appliances.

**Host firewall basics:**
```bash
sudo ufw allow 22/tcp        # allow SSH
sudo ufw allow 443/tcp
sudo ufw deny 23
sudo ufw enable
sudo ufw status
# iptables (lower level)
sudo iptables -L -n -v
```
**AWS Security Groups vs NACLs (top cloud-networking interview question):**
| | Security Group | NACL |
|---|----------------|------|
| Level | Instance (ENI) | Subnet |
| State | **Stateful** (return traffic auto-allowed) | **Stateless** (must allow both directions) |
| Rules | Allow only | Allow *and* Deny |
| Evaluation | All rules | Numbered order, first match |

**Why it matters.** Security baseline; "can't connect" is often a firewall/SG rule; least-privilege exposure.

**🎯 Interview questions.** "Stateful vs stateless firewall?" · "Security Group vs NACL?" · "Default-deny vs default-allow — which is safer?" (default-deny) · "How would you allow only SSH from your office IP?".

**🛠️ Exercise.** On a VM, set `ufw` to default-deny inbound, allow only SSH+HTTP/S, verify with `nmap`/`nc` from another host.

**⚠️ Beginner mistakes.** Opening `0.0.0.0/0` on port 22 or databases (huge security risk); locking yourself out by enabling a firewall before allowing SSH.

---

## 2.10 VPN

**What it is.** Virtual Private Network — encrypted tunnel connecting remote users/networks to a private network securely over the internet. Types: site-to-site (connect two networks), client (remote workers), cloud VPN (on-prem ↔ VPC). Tools: OpenVPN, WireGuard, IPSec; AWS Site-to-Site VPN / Client VPN.

**Why it matters.** Secure access to private resources (databases, internal tools, bastion-free access to private subnets) without exposing them publicly.

**🎯 Interview questions.** "What's a VPN and why use one?" · "Site-to-site vs client VPN?" · "VPN vs bastion host for accessing private servers?" · "VPN vs zero-trust (e.g., AWS SSM / Tailscale)?".

---

## 2.11 Subnets, CIDR, NAT (cloud networking core)

These three together = the heart of designing an AWS VPC. Expect them in every cloud interview.

### CIDR (Classless Inter-Domain Routing)
Notation `10.0.0.0/16` — the `/16` is the **prefix length** = number of fixed network bits. The rest are host bits.
- `/16` → 65,536 addresses (`10.0.0.0`–`10.0.255.255`)
- `/24` → 256 addresses (`10.0.1.0`–`10.0.1.255`)
- `/28` → 16 addresses
- Formula: hosts = 2^(32 − prefix). (Cloud reserves a few per subnet — AWS reserves **5** addresses per subnet.)

> 💡 Smaller prefix = bigger network. `/16` is huge, `/28` is tiny.

### Subnets
Subdividing a network into smaller logical networks. In AWS:
- **Public subnet** — has a route to an **Internet Gateway** (resources can be internet-reachable).
- **Private subnet** — no direct internet route (databases, app servers).

Typical VPC design: `10.0.0.0/16` VPC, with public subnets `10.0.0.0/24`, `10.0.1.0/24` and private subnets `10.0.10.0/24`, `10.0.11.0/24` spread across **two AZs** for HA.

### NAT (Network Address Translation)
Lets instances in a **private subnet** reach the internet (for updates, API calls) **without being reachable from the internet**. In AWS this is a **NAT Gateway** in a public subnet. Outbound allowed, inbound blocked. (Also: PAT/masquerading — many private IPs share one public IP.)

**Why it matters.** This is *the* architecture you'll build with Terraform. Private DB + private app + public LB + NAT for outbound = the standard secure web app topology.

**🎯 Interview questions.** "What does `/24` mean? How many hosts?" (256, ~251 usable in AWS) · "Public vs private subnet?" · "What's a NAT gateway for?" (outbound internet from private subnets) · "How many addresses does AWS reserve per subnet?" (5) · "Design a VPC for a 3-tier web app." · "Internet Gateway vs NAT Gateway?".

**🛠️ Exercise.** On paper (then in Terraform later): design `10.0.0.0/16` with 2 public + 2 private `/24` subnets across 2 AZs, an IGW, a NAT GW, and route tables. Calculate usable IPs per subnet.

**⚠️ Beginner mistakes.** Overlapping CIDR ranges (breaks VPC peering); making everything public; putting databases in public subnets; one AZ only (no HA); NAT Gateway cost surprises (they're not free — see cloud module).

---

## 2.12 Packet flow: "What happens when you type a URL?" (the master question)

Putting it all together — *the* networking interview question:

1. **Browser cache / OS cache** checked for the domain's IP.
2. **DNS resolution** — recursive resolver → root → TLD → authoritative → returns IP (UDP/53), cached per TTL.
3. **ARP** resolves the gateway's MAC (Layer 2) to leave the local network.
4. **TCP 3-way handshake** (SYN/SYN-ACK/ACK) to the server IP on port 443.
5. **TLS handshake** — cert exchange, validation, session key derivation.
6. **HTTP request** sent (GET / with Host header), possibly through a **load balancer / reverse proxy** which routes to a healthy backend.
7. Backend (maybe a container on a VM in a private subnet, reaching its DB) generates a response.
8. **HTTP response** returns (status + headers + body), travels back through proxy/LB.
9. Browser **renders**; keep-alive may reuse the connection; TCP teardown (FIN) eventually.

Being able to narrate this — naming the layers and devices — signals real understanding.

---

## 2.13 Troubleshooting methodology (production playbook)

A systematic approach beats random guessing. Work **bottom-up** the OSI stack or **outside-in** the request path:

```
1. Is it DNS?        dig <host>           (does the name resolve? right IP?)
2. Is it reachable?  ping <ip>            (L3 — ICMP; note: ICMP may be blocked)
3. Is the port open? nc -zv <ip> <port>   /  telnet host port
4. Is it routing?    traceroute <host>    / mtr (where do packets die?)
5. What's listening? ss -tulpn            (is the service even up locally?)
6. Firewall?         check ufw/iptables/Security Groups/NACLs
7. App layer?        curl -v <url>        (status code? TLS error? timeout?)
8. Logs             journalctl / app logs / LB logs
```

**Tool cheat sheet:**
```bash
ping host                 # reachability (L3)
traceroute host / mtr     # path + where it breaks
dig host                  # DNS
nc -zv host 443           # is a port open
ss -tulpn                 # local listening sockets
curl -v url               # full app-layer request
tcpdump -i any port 443   # capture packets
nmap -p 1-1000 host       # port scan (auth only!)
```

**Real production scenarios & how you'd reason:**
- **"Users get 504s intermittently."** → LB → upstream timeout. Check app latency/DB slow queries, undersized instances, connection pool exhaustion, recent deploy.
- **"Can't SSH to a new EC2 instance."** → Security Group allows 22 from your IP? Correct key? Instance in public subnet with public IP + IGW route? `ssh -v` output?
- **"App can't reach the database."** → Same VPC/SG rules (DB SG allow app SG on 5432)? Right endpoint/DNS? DB up? Connection limit reached?
- **"Site loads for some users, not others."** → DNS propagation/caching, CDN edge issue, or regional outage.
- **"Certificate error in browser."** → expired cert, wrong domain (SAN mismatch), incomplete chain (missing intermediate).
- **"Connection refused vs timeout."** → *Refused* = reached host, nothing listening / port closed. *Timeout* = packet dropped, usually a firewall/SG/routing issue. (Great interview distinction.)

**🎯 Interview questions.** "App is unreachable — walk me through debugging." · "Connection refused vs timeout?" · "ping works but curl fails — what now?" (DNS/app/port issue, not L3) · "How do you check if a remote port is open?" (`nc -zv`).

---

## Module 2 capstone
Design and (later, in Terraform) build a VPC for a 3-tier app: public ALB → private app servers → private RDS, with NAT for outbound, SGs locked down, across 2 AZs. Then write a one-page troubleshooting runbook for "users report the site is down" walking the request path end-to-end.

## Module 2 checklist
- [ ] Recite OSI layers and place TCP/IP/HTTP.
- [ ] Explain TCP vs UDP and the 3-way handshake.
- [ ] Walk through DNS resolution and record types.
- [ ] Explain HTTP methods and 502/503/504.
- [ ] Explain the TLS handshake and cert chain of trust.
- [ ] Explain L4 vs L7 load balancing and reverse vs forward proxy.
- [ ] Explain SG vs NACL (stateful vs stateless).
- [ ] Compute hosts from CIDR; design public/private subnets + NAT.
- [ ] Run a full network troubleshooting flow with the right tools.

Next → [03-git.md](./03-git.md)
