# Network protocols

## The concept

Networks run on agreed rules, called protocols, that let systems talk to each
other. Understanding them properly matters because a lot of weaknesses come not
from "bugs" but from a protocol trusting something it shouldn't, or from a
service being reachable somewhere it shouldn't be. If you understand how the
normal conversation is meant to go, you can spot where it can be abused.

## The OSI model

The OSI model is a seven layer way of thinking about how communication is
built up. You don't need to recite it, but you should be able to place a problem
at the right layer, because a weakness in how a local segment trusts addressing
is a very different thing from a flaw in web application logic.

| Layer | Job | Examples |
|---|---|---|
| 7 Application | What the user and app actually use | HTTP, DNS, SMTP |
| 6 Presentation | Formatting, encoding, encryption | TLS, character encoding |
| 5 Session | Setting up and tearing down sessions | RPC, NetBIOS sessions |
| 4 Transport | End to end delivery, ports | TCP, UDP |
| 3 Network | Addressing and routing between networks | IP, ICMP |
| 2 Data Link | Addressing on the local segment | Ethernet, MAC, ARP |
| 1 Physical | The actual signal | Cabling, Wi-Fi radio |

Data is **encapsulated** as it goes down the stack (each layer wraps the one
above in its own header) and unwrapped on the way back up. A useful shorthand is
that the four layer **TCP/IP model** collapses this into Application, Transport,
Internet and Link, which is closer to how the real protocols are grouped.

!!! tip "Why layers help in an assessment"
    When you find an issue, ask which layer it lives at. ARP spoofing is layer 2
    and only works on the local segment. A weak TLS configuration is layer 6. An
    injection flaw is layer 7. The layer tells you where the fix belongs and how
    far the problem can reach.

## IPv4 and IPv6

The Internet Protocol handles addressing and getting packets from one network to
another.

| | IPv4 | IPv6 |
|---|---|---|
| Address size | 32-bit (e.g. `192.168.1.1`) | 128-bit (e.g. `2001:db8::ff00:42:8329`) |
| Address space | About 4.3 billion, effectively exhausted | Vast |
| Notable points | Universal, uses NAT heavily | Huge space, modern design, IPsec defined in the standard |

A few IPv4 ideas worth being comfortable with:

- **Private ranges** are not routable on the internet and sit behind NAT:
  `10.0.0.0/8`, `172.16.0.0/12` and `192.168.0.0/16`. Seeing these tells you
  you're looking at internal addressing.
- **CIDR notation** (the `/24` on the end of an address range) says how many
  bits are the network portion. A `/24` is 256 addresses, a `/16` is 65,536.
  Reading CIDR lets you size a scope at a glance.
- **NAT** lets many internal hosts share one public address. It is not a
  security control in itself, though it does hide internal addressing.

From a security standpoint IPv6 deserves special attention for one practical
reason: it is often **present but unmanaged**. Hosts may have IPv6 enabled and
reachable while the monitoring and firewalling were only ever built for IPv4,
which quietly creates a blind spot. An address family you aren't watching is one
someone else might use.

## TCP and UDP

Both live at the transport layer, but they behave very differently.

- **TCP (Transmission Control Protocol)** is connection oriented. It sets up a
  session with a handshake, guarantees ordered delivery and retransmits anything
  lost. It is used where reliability matters, such as web, email and file
  transfer.
- **UDP (User Datagram Protocol)** is connectionless. It just fires off
  datagrams with no handshake and no delivery guarantee. It is faster and
  lighter, and is used where speed beats reliability, such as DNS, VoIP media,
  and SNMP.

### The TCP three-way handshake

Before any data moves, TCP sets up the connection in three steps. The client and
server agree they are both there and ready, and synchronise sequence numbers.

![The TCP three-way handshake: SYN, SYN-ACK, ACK](../assets/images/tcp-handshake.svg)

This matters for assessment because the handshake is exactly what a port scan
plays with. How a host responds (or doesn't) to the opening SYN is what lets a
scanner decide whether a port is:

- **Open:** the service answers and the handshake can complete.
- **Closed:** the host actively refuses (a TCP reset).
- **Filtered:** nothing comes back, usually because a firewall is dropping it.

TCP also uses control **flags** (SYN, ACK, FIN, RST, PSH, URG). Different scan
techniques set these flags in unusual combinations to tease out how a host and
its firewall respond, which is covered more under
[fingerprinting](../networking-infrastructure/fingerprinting.md).

### Why UDP is different

UDP has no handshake and tends to trust whatever source address a packet claims.
That is exactly what makes certain UDP services prone to **spoofing and
amplification** abuse: a server may send a large reply to a forged source
address, letting an attacker reflect traffic at a victim. Services like DNS, NTP
and SNMP have all been abused this way.

## Key supporting protocols

A handful of lower level protocols come up constantly and are worth knowing:

- **ARP (Address Resolution Protocol)** maps an IP address to a hardware (MAC)
  address on the local segment. It trusts replies, which is why **ARP spoofing**
  can let an attacker on the same segment intercept traffic.
- **ICMP** is the network's diagnostics, used by ping and traceroute. It is
  often filtered, so a host not answering ping is not proof it is offline.
- **DNS** resolves names to addresses. It is both a rich source of information
  and, when misconfigured, a leak (see
  [DNS enumeration](../information-gathering/dns-enumeration.md)).
- **DHCP** hands out IP addresses automatically. Rogue DHCP servers are a known
  local attack.

## Common ports and services

Recognising common services by their default port is basic fluency and lets you
read a scan result at a glance.

| Port | Service |
|---|---|
| 22 | SSH |
| 25 | SMTP (email) |
| 53 | DNS |
| 80 | HTTP |
| 443 | HTTPS |
| 139 / 445 | SMB / NetBIOS |
| 3389 | RDP |
| 161 | SNMP |

Defaults are only conventions and a service can run anywhere, but knowing them
speeds everything up. There is a fuller list in the
[common ports reference](../reference/common-ports.md).

## How protocol weakness shows up in an assessment

At a conceptual level an assessor is interested in three questions:

- **What's exposed:** which services are reachable, and should they be?
- **What's trusted:** does a protocol accept information, like a source address
  or an ARP reply, without verifying it?
- **What's unencrypted:** is sensitive data moving in the clear where it could
  be observed?

## Remediation themes

- **Reduce exposure.** Only expose services that need to be reachable, and only
  to those who need them. Segment networks.
- **Don't rely on spoofable trust.** Where a protocol trusts source information,
  add controls that don't, such as authentication and filtering.
- **Encrypt sensitive traffic.** Protect confidentiality and integrity in
  transit.
- **Manage everything you have,** including IPv6 and services you forgot were
  switched on.

!!! note "Check your understanding"
    - Walk through the three-way handshake. Which message does a port scanner
      send first, and what does each possible response tell it?
    - Why does UDP's design make some services prone to spoofing and
      amplification where TCP based ones are not?
    - What is the difference between a closed port and a filtered port, and why
      does it matter to a tester?
    - Why is "IPv6 is enabled but unmonitored" a security problem even if nobody
      is deliberately using it?
