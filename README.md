# 🛡️ PhishGuard

A browser-based phishing link & email scanner built for a school competition.

## What it does

PhishGuard analyzes URLs (or full email/message text) for common phishing red flags and returns a risk score with a clear explanation of every check performed.

### Detection checks include:
- Insecure HTTP vs HTTPS
- Raw IP addresses instead of domain names
- `@` symbol tricks that hide the real destination
- Punycode (lookalike character) domains
- Excessive subdomains
- Excessive hyphens in domain names
- Known URL-shortening services
- Suspicious top-level domains (`.zip`, `.xyz`, `.tk`, etc.)
- Brand impersonation (e.g. "paypal" in the domain, but not the real paypal.com)
- Login-related keywords combined with disguised domain structure
- Optional cross-check against the Google Safe Browsing API (bring your own free API key)

### Modes
- **Single Link** — paste one URL to scan
- **Scan Email / Text** — paste a full email or message; every link inside is automatically extracted and scanned

### Verdict logic
- **Safe** — zero red flags detected
- **Risky** — one or more issues found
- **Likely Phishing** — risk score ≥ 50 (multiple/serious red flags)

## Usage

Just open `phishing-detector.html` in any browser. No install, no backend, no dependencies — fully self-contained.

> Note: The Google Safe Browsing cross-check requires your own API key and only works when the page can reach the internet (e.g. opened locally or via a server) — it will not work from a statically hosted page without CORS/proxy handling.

## Tech

Pure HTML/CSS/JavaScript. No frameworks, no build step.

## Disclaimer

Built for educational purposes as part of a school competition project. Not a substitute for enterprise-grade security tooling.
