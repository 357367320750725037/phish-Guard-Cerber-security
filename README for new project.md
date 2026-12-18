# PhishGuard – Phishing Awareness Training Platform

Internlytic Technologies · Track 05 · Cyber Security & Secure Coding

An interactive web portal that teaches users to recognise phishing emails, malicious URLs and social engineering.

## Features
- **Simulator:** 8 realistic safe vs phishing emails, instant educational feedback, scoring and streaks
- **URL analyzer:** detects look-alike domains, IP hosts, shorteners, risky TLDs, `@` tricks, punycode
- **Email header analyzer:** SPF/DKIM/DMARC failures, Reply-To / Return-Path mismatch, urgency cues
- **Secure coding:** input sanitization, no `innerHTML`, strict CSP, CSRF plan, safe link previews

## Tech stack
HTML, CSS, vanilla JavaScript. OWASP secure headers. Optional Flask backend.

## Run locally
1. Clone the repo
2. Open `index.html` in a browser (or run `python -m http.server 8000`)

## Project structure
```
index.html                                   # the full app
README.md
PhishGuard_Security_Documentation_and_Checklist.pdf
```

## Security
See the PDF for controls, headers and the vulnerability checklist.

## Live demo
<add your live URL here>

## Author
<your name>
