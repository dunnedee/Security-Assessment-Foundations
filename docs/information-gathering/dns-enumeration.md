# DNS enumeration

## The concept

The **Domain Name System (DNS)** translates human readable names like
`example.com` into IP addresses and other records. Because DNS describes an
organisation's internet facing infrastructure, it is a rich source of
information, both for legitimate assessment and, when misconfigured, for
attackers.

Querying public DNS is passive and generally fine. Asking a target's own name
server to do things like a zone transfer is active, so keep it inside an
authorised scope.

## Common DNS record types

A quick reference for the records you will meet most:

| Record | Purpose |
|---|---|
| **A** / **AAAA** | Maps a name to an IPv4 / IPv6 address |
| **MX** | Identifies the mail servers for a domain |
| **NS** | Lists the authoritative name servers |
| **TXT** | Free text records, often holding email security policies (SPF, DKIM, DMARC) |
| **CNAME** | An alias pointing one name at another |
| **SOA** | Administrative information about the zone |
| **PTR** | Reverse lookup, maps an IP back to a name |

## What DNS enumeration reveals

By querying public DNS, an assessor can learn:

- **Subdomains**, which often map to distinct services such as mail, VPN, admin
  portals and development environments. Each is a potential point of interest.
- **Mail infrastructure** via MX records.
- **Third-party services** an organisation uses, revealed by where its records
  point.
- **Email security posture**, from the presence or absence of SPF, DKIM and
  DMARC policies in TXT records.

Most of this is simply public. DNS exists to answer these questions.

## Tools and example commands

The core DNS tools are small, standard and worth knowing by hand before you lean
on the automated ones.

| Tool | What it does |
|---|---|
| `dig` | Detailed DNS record enumeration, the tester's workhorse |
| `nslookup` | Basic DNS queries, available almost everywhere |
| `host` | Quick forward and reverse DNS lookups |
| `whois` | Domain registration information |
| `dnsenum` | Automated DNS enumeration |
| `dnsrecon` | DNS enumeration and configuration checks |
| `amass` / `subfinder` | Subdomain enumeration across many sources |

### dig

```bash
# Look up the A record
dig example.com A

# Mail servers
dig example.com MX

# Name servers
dig example.com NS

# TXT records (SPF, DKIM, DMARC policies live here)
dig example.com TXT

# Everything the resolver will return
dig example.com ANY

# Short, just the answer
dig +short example.com

# Reverse lookup from an IP
dig -x 93.184.216.34
```

### nslookup and host

```bash
# Basic lookup
nslookup example.com

# Query a specific record type
nslookup -type=MX example.com

# host: forward and reverse in one simple tool
host example.com
host -t ns example.com
host 93.184.216.34
```

### whois

```bash
# Registration details: registrar, dates, name servers, sometimes contacts
whois example.com
```

### Subdomain enumeration

Finding subdomains is often the most valuable part of DNS recon, because each
one can be a separate application or service. A reliable passive route is
certificate transparency, since every TLS certificate issued is logged publicly.

```bash
# Passive: pull subdomains from public sources
subfinder -d example.com

# Passive and active sources combined
amass enum -d example.com

# Automated enumeration
dnsenum example.com
dnsrecon -d example.com

# Certificate transparency, viewable in a browser at https://crt.sh/?q=example.com
```

## The zone transfer misconfiguration

DNS has a legitimate mechanism, a **zone transfer (AXFR)**, for one name server
to replicate a full copy of a zone's records from another. It is meant to be
restricted to authorised secondary servers only.

When it is **misconfigured to allow anyone** to request it, a single query hands
over the organisation's entire list of DNS records at once, every subdomain and
host the zone knows about. That turns slow, piecemeal discovery into a complete
map, and often exposes internal sounding hosts (`vpn.`, `admin.`, `dev.`) that
were never meant to be advertised.

```bash
# Test for an unrestricted zone transfer (active, authorised scope only)
# 1. Find the name servers
dig +short NS example.com

# 2. Ask one of them for the whole zone
dig AXFR example.com @ns1.example.com
```

If the server answers with the full zone, that is the finding. On a correctly
configured server the request is simply refused.

> *Example:* An assessor finds that a name server permits unrestricted zone
> transfers and retrieves the full set of records in one go, including
> subdomains pointing at administrative and remote access services that broaden
> the attack surface.

This is a classic, well known misconfiguration and a staple finding precisely
because it is both impactful and easy to fix.

## Remediation themes

- **Restrict zone transfers.** Allow AXFR only to specifically authorised
  secondary name servers, not to the world.
- **Mind what DNS advertises.** Avoid needlessly publishing internal host names
  in public DNS, and separate internal and external DNS where appropriate.
- **Set strong email security records.** Proper SPF, DKIM and DMARC policies in
  TXT records reduce email spoofing.
- **Review periodically.** DNS accumulates stale records, and old entries can
  point at forgotten or decommissioned systems (a route to subdomain takeover).

!!! note "Check your understanding"
    - What legitimate purpose does a zone transfer serve, and why is an
      unrestricted one a problem?
    - Which record type would tell you where an organisation receives email, and
      which holds its SPF policy?
    - Why is certificate transparency such a reliable way to discover subdomains?
    - Why might the subdomains discovered via DNS be more interesting than the
      main domain itself?
