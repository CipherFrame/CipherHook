# CipherHook

PhishLens Static Analyst for email, attachment, and lure triage.

## Overview

CipherHook is a static phishing analysis platform that ingests EML or MSG messages and produces a structured assessment of headers, body content, links, attachments, semantic lures, and downstream attachment risk. It is designed to help analysts decide quickly whether an email is routine spam, credential theft, BEC, malware delivery, or a more targeted social engineering attempt.

The repo name keeps the existing `Cipher...` pattern while leaning into the phishing theme without sounding disposable.

## Problem It Solves

Phishing triage is usually split across mail headers, body review, link extraction, and several attachment-specific tools. CipherHook consolidates that into one guided experience with evidence-backed scoring, normalized outputs, and analyst-friendly explanations that stay grounded in the actual message content.

## Target Tooling

- `emldump.py`
- `re-search.py`
- `zipdump.py`
- `oledump.py`
- `rtfdump.py`
- `pdfid.py`
- `pdf-parser.py`
- `base64dump.py`
- MSG parser adapter for Outlook `.msg` support
- optional local URL reputation, allowlist, and homograph checks

## Core Workflows

- Parse headers into a clean view showing SPF, DKIM, DMARC, reply-to mismatch, return-path anomalies, and routing oddities.
- Extract and normalize URLs, domains, QR links, attachments, embedded images, tracking artifacts, and hidden text.
- Automatically route attachments into the correct downstream analyzers for ZIP, OLE, RTF, PDF, OneNote, or encoded blob review.
- Add local semantic analysis that highlights urgency, payment pressure, credential theft cues, impersonation, and business-email-compromise patterns.
- Produce a final screen explaining score, evidence, disposition, and suggested blocking or hunting actions.

## Key Features

- Unified email and attachment triage workflow
- Evidence-backed phishing score with explainable findings
- Clean header analysis for operational mail auth clues
- Local semantic review without depending on cloud services
- Exportable IOC bundle and analyst narrative

## Example Use Cases

- Helpdesk forwards a suspicious user-reported email for rapid triage.
- SOC needs to separate commodity spam from higher-risk credential theft or BEC attempts.
- Analysts want one place to review headers, body, links, and attachments.
- Security awareness teams need clean examples and explainers.
- Incident response needs retro-hunt material after one confirmed malicious email.

## Proposed Architecture

```text
Message intake
  -> header and body parser
  -> link and attachment extraction
  -> downstream attachment analyzers
  -> scoring, explanation, and export layer
```

## Initial Deliverables

- EML and MSG intake
- Header and link normalization
- Attachment routing into downstream static analyzers
- Evidence-backed phishing score and narrative
- IOC export and recommended analyst actions

## Roadmap

1. Build message parsing, link extraction, and header analysis.
2. Add attachment routing and normalized downstream results.
3. Introduce local semantic scoring and explanation panels.
4. Expand URL safety checks, reporting, and hunt export quality.

## Status

Scaffold repository for the initial product definition and implementation planning.
