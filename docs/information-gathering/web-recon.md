# Web reconnaissance

## The concept

Web servers reveal a lot about how they are built and configured, sometimes
deliberately and often by accident. Web reconnaissance is about reading those
signals to understand an application and its hosting before any deeper testing.
The goal is to map the attack surface: the applications, technologies,
endpoints, directories, files and parameters that are exposed.

Like all recon, it splits into two halves:

- **Passive:** gathering publicly available information without directly
  interacting with the target application.
- **Active:** directly interacting with the application to identify its surface,
  functionality and configuration.

!!! warning "Authorised scope only"
    Most of this page is active: it sends requests to the target. Content
    discovery and crawling in particular generate a lot of traffic. Only run
    these against systems you own or have explicit written permission to test,
    keep inside the agreed scope, and rate-limit against production. Recon
    observations should be manually validated before being reported as findings.

## Common web reconnaissance tools

| Tool | Purpose |
|---|---|
| WhatWeb | Web technology fingerprinting |
| Wappalyzer | Identifying web technologies and frameworks |
| Nmap | Web service discovery and enumeration |
| httpx | HTTP service discovery and fingerprinting |
| cURL | Manual HTTP requests and response analysis |
| Burp Suite | HTTP interception and application mapping |
| OWASP ZAP | Web application mapping and security analysis |
| Nikto | Web server configuration and known issue checks |
| Gobuster | Directory, file and virtual host discovery |
| FFUF | Directory, endpoint and parameter fuzzing |
| Feroxbuster | Recursive content discovery |
| Dirsearch | Directory and file enumeration |
| Katana | Web application crawling |
| Waybackurls / GAU | Historical and archived URL discovery |
| Arjun | HTTP parameter discovery |
| LinkFinder | JavaScript endpoint discovery |
| Retire.js | Identifying outdated JavaScript libraries |
| testssl.sh / SSLScan | SSL/TLS configuration analysis |
| Shodan | Publicly exposed service information |
| BuiltWith | Web technology identification |

## Passive reconnaissance

### Google dorking

Advanced search operators surface content that is publicly indexed but not
obviously linked.

```text
site:example.com
site:example.com filetype:pdf
site:example.com filetype:xlsx
site:example.com inurl:login
site:example.com inurl:admin
site:example.com inurl:api
site:example.com intitle:"index of"
```

### Historical URL discovery

Archived URLs can reveal legacy functionality, previously exposed endpoints and
deprecated paths.

```bash
# Waybackurls
echo example.com | waybackurls

# GetAllURLs, including subdomains
gau --subs example.com
```

## Web technology fingerprinting

Identifying the server, framework, language and components tells you what you are
dealing with and what known issues might apply.

### WhatWeb

```bash
whatweb https://example.com

# Verbose
whatweb -v https://example.com

# Save results
whatweb https://example.com --log-json=whatweb.json
```

### httpx

```bash
echo example.com | httpx

# Identify technologies, titles and status codes from a list of hosts
httpx -l hosts.txt -title -status-code -tech-detect
```

**Wappalyzer** is a browser extension that identifies content management
systems, frameworks, servers, languages, analytics and CDNs as you browse.

## Manual HTTP enumeration

A lot of recon is just making requests by hand and reading the responses. `cURL`
is the tool for this.

```bash
# Response headers only
curl -I https://example.com

# Headers and body
curl -i https://example.com

# Verbose connection detail
curl -v https://example.com

# Which HTTP methods are allowed
curl -i -X OPTIONS https://example.com

# The usual interesting files
curl https://example.com/robots.txt
curl https://example.com/sitemap.xml
curl https://example.com/.well-known/security.txt
```

### Reading HTTP response headers

Every response carries headers, which are metadata about the response and the
server. They reveal technology, and they reveal how carefully the application was
hardened. Missing security headers are not a breach in themselves, but they are a
good read on how mature a deployment is.

| Header | What it tells you |
|---|---|
| Server | Web server, sometimes with version |
| X-Powered-By | Backend technology |
| Set-Cookie | Session and cookie configuration (check Secure, HttpOnly, SameSite) |
| Location | Redirect destinations |
| Allow | Supported HTTP methods |
| Strict-Transport-Security | Whether HTTPS is enforced (HSTS) |
| Content-Security-Policy | Browser content restrictions |
| X-Frame-Options | Clickjacking protection |
| X-Content-Type-Options | MIME sniffing protection |
| Referrer-Policy | Referrer information controls |
| Access-Control-Allow-Origin | Cross-origin (CORS) configuration |

## Virtual hosts and the Host header

A single server on a single IP address commonly hosts **many** websites. It
decides which site to serve based on the **Host header** the browser sends, which
is called virtual hosting.

This matters for recon because one IP can front multiple distinct applications,
and some virtual hosts may be internal or administrative and behave very
differently from the public site. Enumerating which names a server responds to is
part of building an accurate picture, and tools like Gobuster can brute-force
virtual host names.

Because the application often *trusts* the Host header to decide what to serve or
how to build links, a server that does not validate it can behave in unintended
ways when it is manipulated. This is a recurring theme across the whole site:
**trusting client supplied input**. If a server will serve an administrative
virtual host to any request that simply claims that host name, then access
control is resting on something the client fully controls, which is no access
control at all. The defensive answer is the usual one: validate it.

## Web service enumeration with Nmap

Nmap's scripting engine can pull a lot of web detail in one pass.

```bash
# Common web ports with version detection
nmap -sV -p 80,443,8080,8443 example.com

# HTTP headers, title and allowed methods
nmap -p 80,443 --script http-headers,http-title,http-methods example.com

# robots.txt
nmap -p 80,443 --script http-robots.txt example.com

# TLS certificate and cipher detail
nmap -p 443 --script ssl-cert,ssl-enum-ciphers example.com
```

## Crawling and content discovery

### Crawling

Crawling follows links to map what the application exposes. **Katana** is a fast
crawler; **Burp Suite** and **OWASP ZAP** crawl as part of mapping an app.

```bash
katana -u https://example.com -d 2 -rl 5 -o urls.txt
```

### Content discovery

Not everything is linked. Content discovery looks for directories, files and
endpoints that exist but are not referenced anywhere, by requesting candidate
names from a wordlist.

| Tool | Capability |
|---|---|
| Gobuster | Directory, file and virtual host enumeration |
| FFUF | Flexible HTTP fuzzing (directories, parameters, values) |
| Feroxbuster | Recursive content discovery |
| Dirsearch | Directory and file enumeration |

Worth looking for, within scope: authentication pages, admin interfaces, API
endpoints, API documentation (Swagger / OpenAPI), backup files, configuration
files, development and staging resources, and status or monitoring endpoints.

> Content discovery is noisy and makes many requests. Rate-limit it and stay in
> scope, especially against production.

## JavaScript reconnaissance

Modern apps put a lot in client-side JavaScript, which often reveals API
endpoints, internal URLs, third-party dependencies and client-side logic.

```bash
# Find script references on a page
curl -s https://example.com | grep -i '<script'

# Pull API and URL references out of a downloaded script
grep -Eo 'https?://[^"[:space:]]+' app.js
grep -in 'api/' app.js
```

**Retire.js** flags known-vulnerable JavaScript libraries in downloaded
resources. When reviewing JavaScript, look for: API endpoints, library versions,
exposed source maps, hardcoded configuration or secrets, internal URLs, and
client-side validation that hints at how input is handled.

## SSL/TLS reconnaissance

Checking the TLS configuration is a standard, non-intrusive part of recon.

```bash
# Quick protocol and cipher enumeration
sslscan example.com:443

# Thorough assessment: protocols, ciphers, certificate, headers
testssl.sh https://example.com

# Certificate detail with OpenSSL
openssl s_client -connect example.com:443 -servername example.com </dev/null \
  2>/dev/null | openssl x509 -noout -text
```

| Check | Potential finding |
|---|---|
| SSLv2 / SSLv3 | Insecure protocols |
| TLS 1.0 / 1.1 | Deprecated protocols |
| RC4 ciphers | Weak encryption |
| 3DES ciphers | SWEET32 exposure |
| Expired or self-signed certificate | Invalid or untrusted certificate |
| Hostname mismatch | Certificate name mismatch |
| Missing HSTS | Insufficient HTTPS enforcement |

## API reconnaissance

Where an application exposes an API, establish how it works before testing it.

```bash
# Common discovery endpoints
curl https://example.com/.well-known/openid-configuration
curl https://example.com/openapi.json
```

| Technology | What to identify |
|---|---|
| REST | Endpoints, methods and parameters |
| SOAP | WSDL documents and operations |
| GraphQL | Queries, mutations and schema |
| OpenAPI | API definition and auth requirements |
| OAuth 2.0 / OpenID Connect | Authorisation and token workflows |

## Authentication and session reconnaissance

Before any authentication testing, understand how the application manages
identity and sessions: the authentication mechanism (forms, SSO, OAuth, SAML),
whether MFA is required, whether self-registration exists, how sessions are
tracked (cookies, JWTs, bearer tokens), the cookie attributes in use, the user
roles, session expiry behaviour, and whether there is account lockout and CSRF
protection.

## A web reconnaissance workflow

A sensible order, from quiet to hands-on:

| Phase | Activity | Typical tools |
|---|---|---|
| 1 | Passive information gathering | Google, GAU, Waybackurls |
| 2 | DNS and subdomain recon | dig, amass, subfinder |
| 3 | HTTP service identification | httpx, Nmap |
| 4 | Technology fingerprinting | WhatWeb, Wappalyzer |
| 5 | HTTP header analysis | cURL, Burp Suite |
| 6 | Manual application mapping | Burp Suite, browser dev tools |
| 7 | Automated crawling | Katana, Burp Suite |
| 8 | Content discovery | FFUF, Gobuster, Feroxbuster |
| 9 | JavaScript analysis | Retire.js, LinkFinder |
| 10 | SSL/TLS assessment | testssl.sh, SSLScan |
| 11 | Attack surface documentation | Burp site map, notes |

## What recon tends to find (and the fix)

These are the recurring observations and what each one means.

| Observation | Why it matters |
|---|---|
| Server / backend version disclosure | Information disclosure, points at known issues |
| Outdated JavaScript libraries or server software | Vulnerable components |
| Directory listing enabled | Information disclosure |
| Exposed admin interfaces | Increased attack surface |
| Exposed API documentation | Information disclosure where inappropriate |
| Verbose errors or stack traces | Information disclosure |
| Missing HTTP security headers | Weak hardening |
| Insecure cookie attributes | Weak session protection |
| Weak SSL/TLS configuration | Insecure cryptography |
| Exposed source maps | Source code disclosure |
| Sensitive HTML comments | Information disclosure |

## Remediation themes

- **Minimise information disclosure.** Suppress unnecessary version banners and
  detailed errors in production.
- **Set security headers.** Adopt the recommended protective response headers.
- **Validate the Host header** and do not let it drive access decisions.
- **Separate and protect internal and admin interfaces** rather than relying on
  them being unadvertised.
- **Remove default, sample and development content** before going live.
- **Keep TLS configuration current** and components patched.

!!! note "Check your understanding"
    - What is the difference between passive and active web reconnaissance, and
      which parts of this page are which?
    - What can HTTP response headers tell you about an application's maturity?
    - Why is content discovery able to find pages that crawling cannot?
    - The Host header is supplied by the client. Why does trusting it for access
      decisions break down?
