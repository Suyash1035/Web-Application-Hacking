# WebSec Lab Path — Practical Web Security & SOC Learning

A beginner-to-intermediate, progressively challenging web application security lab for learning reconnaissance, vulnerability validation, impact analysis, remediation, and professional reporting.

> **Safety first:** This repository is designed for systems you own or have explicit written permission to test. The included Docker setup binds services to `127.0.0.1` so they are intended to remain local to your computer. Never scan or test public systems without clear authorization.

## Project goals

By completing this project, you will learn to:

- Set up an isolated, repeatable web-security practice environment.
- Map an application's attack surface using browser developer tools and Burp Suite Community.
- Investigate common OWASP-style weaknesses in a deliberately vulnerable training application.
- Distinguish an interesting observation from a reproducible security finding.
- Explain realistic impact without accessing other users' data or disrupting a service.
- Recommend practical remediation and retest fixes.
- Produce evidence-based technical reports and a learning post-mortem.

## Lab environment

- Host: Windows or Linux
- Virtualization: optional Kali Linux VM
- Runtime: Docker Desktop or Docker Engine + Compose
- Browser: Firefox or Chromium
- Proxy: Burp Suite Community or OWASP ZAP
- Optional utilities: `curl`, `git`, Python 3

The default Compose file starts OWASP Juice Shop on `http://127.0.0.1:3000`. It is intentionally vulnerable and must remain a local training target.

## Quick start

1. Install Docker Desktop (Windows/macOS) or Docker Engine + Compose (Linux).
2. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/websec-lab-path.git
   cd websec-lab-path
   ```
3. Start the lab:
   ```bash
   docker compose up -d
   ```
4. Open `http://127.0.0.1:3000`.
5. Check container status:
   ```bash
   docker compose ps
   ```
6. Stop the lab when finished:
   ```bash
   docker compose down
   ```

If port 3000 is already in use, change the host-side port in `compose.yaml` while keeping the host binding as `127.0.0.1`.

## Learning path

| Stage | Lab | Main skill | Evidence / outcome |
|---|---|---|---|
| 0 | Environment & rules | Isolation, scope, note-taking | Working local lab + scope sheet |
| 1 | Reconnaissance | Mapping routes and technologies | Attack-surface inventory |
| 2 | Authentication | Session and login analysis | Authentication test matrix |
| 3 | Access control | Object-level authorization | Access-control test matrix |
| 4 | Injection concepts | Input handling and query behavior | Safe reproduction notes |
| 5 | Cross-site scripting | Context and output encoding | Browser evidence + fix |
| 6 | API security | API routes, methods, authorization | API inventory |
| 7 | File handling | Upload validation and storage | File-handling review |
| 8 | Reporting & retest | Severity, remediation, verification | Final report + retest record |

See `labs/` for challenge briefs and `docs/` for the methodology.

## Repository map

```text
websec-lab-path/
├── README.md
├── compose.yaml
├── .gitignore
├── LICENSE
├── docs/
│   ├── learning-roadmap.md
│   ├── rules-of-engagement.md
│   ├── testing-methodology.md
│   └── evidence-standard.md
├── labs/
│   ├── 00-environment.md
│   ├── 01-reconnaissance.md
│   ├── 02-authentication.md
│   ├── 03-access-control.md
│   ├── 04-injection.md
│   ├── 05-xss.md
│   ├── 06-api-security.md
│   ├── 07-file-handling.md
│   └── 08-report-and-retest.md
├── reports/
│   ├── finding-template.md
│   └── final-project-report-template.md
├── evidence/
│   └── screenshots/
└── scripts/
    ├── check-prerequisites.sh
    └── lab-status.sh
```

## How to use each challenge

1. Read the objective and rules before testing.
2. Write a hypothesis before trying a test.
3. Capture a baseline request/response.
4. Change one variable at a time.
5. Record the result, including negative results.
6. Stop when you have enough evidence to demonstrate the issue safely.
7. Explain the root cause and propose a fix.
8. Retest after applying or simulating the fix where possible.

Hints are intentionally progressive. Do not jump straight to a solution: try the challenge, record your reasoning, then consult the hint.

## Completion criteria

- [ ] Lab starts and stops cleanly.
- [ ] Scope and safety rules are documented.
- [ ] All eight learning challenges have notes.
- [ ] At least three findings or security observations are documented with reproducible evidence (not all observations need to be vulnerabilities).
- [ ] At least two remediation recommendations are validated or explained with a retest plan.
- [ ] Final report and lessons-learned section are complete.
- [ ] Screenshots contain no passwords, tokens, personal data, or unrelated user information.

## Important distinction

This is a **self-built learning lab**, not a claim that a real company accepted a bug bounty report, that a TryHackMe room has been published, or that an HTB flag has been captured. Those outcomes require separate real-world work and evidence. Use the relevant platform's rules and permissions for any external activity.

## References

- OWASP Top 10: https://owasp.org/www-project-top-ten/
- OWASP Web Security Testing Guide: https://owasp.org/www-project-web-security-testing-guide/
- OWASP Juice Shop: https://owasp.org/www-project-juice-shop/
- PortSwigger Web Security Academy: https://portswigger.net/web-security
- Burp Suite Community: https://portswigger.net/burp/communitydownload
- OWASP ZAP: https://www.zaproxy.org/
