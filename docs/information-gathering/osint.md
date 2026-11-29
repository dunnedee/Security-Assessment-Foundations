# OSINT & reconnaissance

## The concept

**Reconnaissance** is the first phase of understanding a target: gathering
information before any deeper assessment. **OSINT**, or Open Source Intelligence,
is the part of that drawn from publicly available sources. The thing that
surprises most newcomers is how much can be learned without ever touching the
target's systems.

Done well, recon is the difference between poking at a target blind and walking
in with a map of its people, technology and exposed surface already drawn.

## Passive vs active reconnaissance

The most important distinction in this whole section is whether you are touching
the target or not.

![Passive reconnaissance reads public sources and cannot be detected; active reconnaissance interacts with the target and requires authorisation](../assets/images/passive-active-recon.svg)

- **Passive reconnaissance** gathers information **without directly interacting**
  with the target's systems. You are reading what is already public: company
  records, websites, public filings, employee profiles, breach data. The target
  has no way to know you were looking.
- **Active reconnaissance** involves **direct interaction**: probing systems,
  querying their DNS, identifying services, fingerprinting what is running. It
  yields more, but it touches the target, it can be logged and detected, and it
  needs authorisation.

A tester normally starts passive, which is quiet and needs no footprint on the
target, and moves into active work only within the agreed scope.

!!! warning "The line is authorisation"
    Passive OSINT on public sources is generally fine. Active reconnaissance is
    not: probing systems you do not own or have written permission to test can
    be an offence under the
    [Computer Misuse Act](../assessment-management/legal-compliance.md). OSINT
    involving people also has to respect privacy and data protection. Only ever
    do active work inside an authorised scope.

## A reconnaissance workflow

Recon is not random. It flows from the quiet, public end toward a documented
picture of the target's attack surface, getting more hands-on as it goes.

![Reconnaissance flows from passive OSINT through DNS, service discovery, fingerprinting and content discovery to a documented attack surface](../assets/images/recon-workflow.svg)

Each stage feeds the next. Subdomains found in stage 2 become scan targets in
stage 3, services found in stage 3 get fingerprinted in stage 4, and so on.

## What open sources reveal

OSINT about an organisation can surface a surprising amount:

- **People:** names, roles and contact patterns from professional networking
  sites, which reveal the org structure and who does what.
- **Technology:** job adverts, public documents and support forum posts often
  reveal what software and systems a company runs.
- **Exposed credentials:** public breach notification services indicate when a
  company email address has appeared in a known data breach.
- **Infrastructure:** public records about domains, addresses and certificates
  (see [DNS enumeration](dns-enumeration.md)).

## Tools of the trade

These are the common, openly available tools used across the OSINT and recon
phase. Many are dual use: defenders run the exact same tools to find their own
exposure before anyone else does.

### Passive OSINT

| Tool | What it does |
|---|---|
| **theHarvester** | Gathers emails, names, subdomains and hosts from public sources |
| **Maltego** | Visual link analysis, mapping relationships between people, domains and infrastructure |
| **SpiderFoot** | Automates OSINT collection across hundreds of sources |
| **Recon-ng** | Modular recon framework for structured OSINT gathering |
| **Shodan** | Search engine for internet connected devices and exposed services |
| **Censys** | Similar to Shodan, indexes hosts, services and certificates |
| **crt.sh** | Certificate transparency search, a reliable way to find subdomains |
| **Hunter.io** | Finds and verifies the email address format an organisation uses |
| **Have I Been Pwned** | Checks whether an email has appeared in a known breach |
| **Google / dorking** | Advanced search operators to surface indexed but sensitive content |
| **Wayback Machine** | Historical snapshots of a site, including pages since removed |

### Active recon

| Tool | What it does |
|---|---|
| **Nmap** | Host discovery, port scanning, service and version detection |
| **dig / host / nslookup** | Querying DNS records directly (see [DNS enumeration](dns-enumeration.md)) |
| **dnsenum / dnsrecon** | Automated DNS enumeration and misconfiguration checks |
| **amass / subfinder** | Active and passive subdomain enumeration |
| **whatweb / httpx** | Web technology fingerprinting and live host identification |

## Examples: passive vs active

A couple of concrete examples make the distinction land.

**Passive:** looking up a domain's public registration and certificate history.
Nothing here touches the target's own servers.

```bash
# Who registered the domain, and when
whois example.com

# Subdomains that have been issued TLS certificates (via certificate transparency)
# Viewable in a browser at https://crt.sh/?q=example.com
curl -s "https://crt.sh/?q=example.com&output=json"
```

**Active:** asking the target's own name server to list its records. This talks
directly to the target, so it only happens inside an authorised scope.

```bash
# Ask the target's name server for records (active: it talks to their server)
dig example.com ANY
```

## Why it matters

Reconnaissance feeds everything that follows. From a defender's point of view it
is a reminder that **your attack surface includes what your people and your
public footprint reveal**, not just your servers. An organisation can have
perfectly patched systems and still be exposed because its public information
makes targeting its people easy.

Information gathered passively about people is very often the starting point for
social engineering and credential attacks, which is why the defensive response
is partly technical and partly about people and awareness.

## Remediation themes

- **Manage your public footprint.** Be deliberate about what is published, in
  documents, job adverts and public profiles, about your technology and
  structure.
- **Monitor breach exposure.** Track whether corporate credentials appear in
  known breaches, and respond with forced resets and awareness.
- **Watch your own certificates and DNS.** Certificate transparency and DNS are
  public, so review what they advertise about you.
- **Train people.** Since recon so often feeds attacks on people, phishing and
  social engineering awareness is a core control.
- **Enforce multi-factor authentication.** It blunts the value of leaked or
  guessed credentials.

!!! note "Check your understanding"
    - What is the defining difference between passive and active reconnaissance,
      and why does it matter for authorisation?
    - Name three things OSINT can reveal about an organisation without touching
      its systems.
    - Why does certificate transparency make hiding subdomains difficult?
    - Why is reducing a company's public information footprint a security
      control, not just a privacy one?
