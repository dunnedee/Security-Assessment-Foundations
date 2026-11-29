# Metadata & exposed data

## The concept

**Metadata** is "data about data": information embedded inside files that is not
part of their visible content. Documents, spreadsheets, PDFs and images routinely
carry hidden details such as who created them, what software and version produced
them, timestamps, and sometimes more. Organisations publish these files publicly
without realising what is travelling along inside them.

This is pure passive OSINT. You are only reading files that are already public,
so nothing here touches the target's systems.

## What metadata can expose

Published files can quietly reveal:

- **Usernames and email addresses** of the people who authored them, which maps
  internal naming conventions and identifies real accounts.
- **Software and versions** used internally, which hints at what else might be
  running.
- **Internal paths and system names** embedded by the authoring software.
- **Location data**, in the case of some images with embedded GPS coordinates.

Individually these look harmless. Together they help an outsider understand an
organisation's internal naming, technology and people, which is the groundwork
for targeted attacks.

> *Example:* A document on a company's website carries, in its metadata, the
> author's internal username. That single detail reveals the account-naming
> convention, which narrows down valid usernames across the whole estate.

## Tools and examples

### exiftool

`exiftool` is the standard tool for reading (and stripping) metadata from almost
any file type.

```bash
# Read all metadata from a file
exiftool report.pdf

# Just the author and creator software
exiftool -Author -Creator -Producer report.pdf

# Pull author and software across a whole folder of downloaded documents
exiftool -Author -Creator -csv ./downloaded_docs/

# GPS coordinates embedded in an image
exiftool -GPSLatitude -GPSLongitude photo.jpg
```

### Other tools

| Tool | What it does |
|---|---|
| **exiftool** | Reads and strips metadata from documents, PDFs and images |
| **FOCA** | Finds documents on a domain and extracts metadata in bulk |
| **metagoofil** | Searches for and downloads public documents, then extracts metadata |
| **strings** | Pulls readable text, paths and comments out of binary files |

### Finding the files in the first place

Search engines index far more than home pages. Advanced search operators,
sometimes called "dorking", narrow results to particular file types on a
particular site.

```text
site:example.com filetype:pdf
site:example.com filetype:docx
site:example.com filetype:xlsx
site:example.com ext:bak
site:example.com intitle:"index of"
```

The defensive lesson is blunt: assume that **anything reachable and indexable
will be found**, so the control is to not expose it, not to hope nobody looks.

## What else gets exposed

Beyond file metadata, the same "we didn't mean to publish that" problem surfaces:

- Documents published without being intended for a wide audience.
- Exposed directory listings or backup files left on a web server.
- Login portals and administrative interfaces that were never meant to be easy
  to find.

## Why it matters

Metadata and accidentally exposed files are a reminder that an organisation's
attack surface includes **everything it has ever published**, not just its
current website. These leaks are usually accidental and entirely preventable,
which is exactly why they make such reliable findings.

## Remediation themes

- **Strip metadata before publishing.** Use the "inspect document" or "remove
  personal information" features in office software, or an automated cleaning
  step in the publishing pipeline.
- **Standardise what gets published.** Have a process for what goes public, and
  review it.
- **Avoid leaking internal naming** in public-facing content.
- **Prevent accidental exposure.** Disable directory listings, keep backups off
  web-accessible paths, and do not rely on obscurity for anything sensitive.
- **Search for your own exposure.** Periodically look for your organisation's
  files and sensitive paths the way an outsider would, and remediate what you
  find.

!!! note "Check your understanding"
    - Name three things that file metadata can reveal about an organisation.
    - Why is knowing one internal username potentially valuable to an attacker?
    - Which tool would you use to read and to strip metadata from a batch of
      documents?
    - If a sensitive file is reachable but unlinked, why is "no one will find it"
      a poor control?
