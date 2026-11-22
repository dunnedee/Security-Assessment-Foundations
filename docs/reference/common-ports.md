# Common ports

Ports identify which service network traffic is meant for. Recognising the common
ones is basic fluency: it lets you read a scan result at a glance and reason about
what a system is exposing. Defaults are conventions rather than rules (a service
can run on any port), but knowing them speeds everything up.

The tables below are grouped by what the service is for. The **What it does**
column is the quick explanation, and the **Security note** column is what to think
about if you find it open.

## Web

| Port | Service | What it does | Security note |
|---|---|---|---|
| 80 | HTTP | Web traffic, unencrypted | Data in the clear; expect a redirect to 443 |
| 443 | HTTPS | Web traffic over TLS | The norm; check for weak TLS config |
| 8080 | HTTP alt / proxy | Alternate web port, proxies, app servers | Often admin panels or dev apps left exposed |
| 8443 | HTTPS alt | Alternate TLS web port | Common for appliance and management UIs |

## Remote access and management

| Port | Service | What it does | Security note |
|---|---|---|---|
| 22 | SSH / SFTP | Encrypted remote shell and file transfer | Strong if configured well; watch for weak keys or passwords |
| 23 | Telnet | Remote shell, **unencrypted** | Legacy; credentials in the clear, a finding on sight |
| 3389 | RDP | Windows Remote Desktop | Common ransomware entry point; never expose to the internet |
| 5900 | VNC | Remote desktop control | Often weak or no authentication |
| 5985 / 5986 | WinRM | Windows remote management (HTTP / HTTPS) | Used for remote admin and lateral movement |

## File sharing and transfer

| Port | Service | What it does | Security note |
|---|---|---|---|
| 20 / 21 | FTP | File transfer, **unencrypted** | Credentials in the clear; check for anonymous access |
| 69 | TFTP | Trivial file transfer, no auth | Often leaks config files and firmware |
| 139 / 445 | SMB / NetBIOS | Windows file and printer sharing | Check for anonymous shares; SMBv1 is a serious finding |
| 873 | rsync | File synchronisation | Modules can be exposed without authentication |
| 989 / 990 | FTPS | FTP over TLS | Encrypted alternative to FTP |
| 2049 | NFS | Unix / Linux network file system | Check for world readable or writable exports |

## Email

| Port | Service | What it does | Security note |
|---|---|---|---|
| 25 | SMTP | Sending and relaying mail | Check for open relay and whether TLS is offered |
| 465 / 587 | SMTPS / Submission | Sending mail over TLS | Preferred over plain 25 for clients |
| 110 | POP3 | Retrieving mail (downloads it) | Unencrypted; prefer 995 |
| 143 | IMAP | Retrieving mail (keeps it on server) | Unencrypted; prefer 993 |
| 993 / 995 | IMAPS / POP3S | Mail retrieval over TLS | The encrypted versions |

## Directory and authentication

| Port | Service | What it does | Security note |
|---|---|---|---|
| 88 | Kerberos | Authentication in Windows / AD domains | Central to AD attacks and ticket abuse |
| 389 | LDAP | Directory lookups and authentication | Check for anonymous bind; unencrypted |
| 636 | LDAPS | LDAP over TLS | Encrypted directory access |
| 3268 / 3269 | Global Catalog | Forest wide AD lookups (LDAP / LDAPS) | Reveals directory data across the forest |
| 464 | Kerberos password | Changing and setting Kerberos passwords | Part of the AD authentication surface |

## Databases

| Port | Service | What it does | Security note |
|---|---|---|---|
| 1433 | MS SQL Server | Microsoft database | Should rarely face the internet |
| 1521 | Oracle TNS | Oracle database listener | Check for default accounts |
| 3306 | MySQL / MariaDB | Open source database | Should rarely face the internet |
| 5432 | PostgreSQL | Open source database | Should rarely face the internet |
| 6379 | Redis | In memory data store | Historically no auth by default; a classic exposure |
| 27017 | MongoDB | NoSQL database | Infamous for being left open with no auth |

## Network services

| Port | Service | What it does | Security note |
|---|---|---|---|
| 53 | DNS | Resolves names to addresses (TCP and UDP) | Check for zone transfers and misconfig |
| 67 / 68 | DHCP | Hands out IP addresses automatically | Rogue DHCP is a local attack |
| 123 | NTP | Clock synchronisation | Has been abused for amplification |
| 135 | MS RPC | Windows remote procedure call endpoint mapper | Enumeration point on Windows |
| 161 / 162 | SNMP | Device monitoring and management | Default community strings leak config |
| 514 | Syslog | Centralised system logging | Should be protected and trusted |

## VPN and tunnelling

| Port | Service | What it does | Security note |
|---|---|---|---|
| 500 | IKE / IPsec | Key exchange for IPsec VPNs | Fingerprintable; check for weak config |
| 1194 | OpenVPN | OpenVPN tunnels | Check cipher and auth configuration |
| 1723 | PPTP | Legacy VPN protocol | Considered broken; a finding on sight |

## VoIP

| Port | Service | What it does | Security note |
|---|---|---|---|
| 5060 / 5061 | SIP | VoIP call signalling (plain / TLS) | See [VoIP security](../networking-infrastructure/voip-security.md) |

## Port ranges

| Range | Category | Meaning |
|---|---|---|
| 0 to 1023 | Well-known | Standard services, assigned by IANA |
| 1024 to 49151 | Registered | Assigned to specific applications |
| 49152 to 65535 | Dynamic / private | Temporary, client side connections |

## Ports and security

A few principles tie ports back to defence:

- **Every open port is attack surface.** The safest service is one that isn't
  running and whose port is closed.
- **Close or filter what you don't need.** Firewalls and host configuration
  should expose only the services that must be reachable, and only to those who
  need them.
- **Watch the legacy and unencrypted ones.** Seeing Telnet (23), FTP (21) or
  SMBv1 (139) is worth a second look; prefer the encrypted equivalents.
- **Databases should rarely face the world.** Ports like 1433, 3306, 5432, 1521,
  6379 and 27017 being broadly reachable is a common and serious exposure.
- **Audit regularly.** Know what you have open; discovery shouldn't surprise you.

!!! note "A quick self-test"
    Cover the right hand columns and see if you can name the service for 22, 53,
    80, 443, 445 and 3389. For each, say whether it is encrypted, what it does,
    and what you would check if you found it open.
