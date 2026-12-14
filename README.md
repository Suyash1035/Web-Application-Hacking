# Cybersecurity Practical Learning Portfolio

![App Demo](https://github.com/Suyash1035/Web-Application-Hacking/blob/main/Real-Time%20Web%20Security%20Workflow.png)

A structured, evidence-driven cybersecurity portfolio covering **web application security, vulnerability research, security lab design, and Hack The Box methodology**.

> **Learning-first portfolio:** this repository contains a safe local-lab learning plan, reusable documentation templates, original diagrams, and assessment checklists. It does not claim that a real-world vulnerability has been found, that a company has accepted a report, or that any HTB flag has been captured.

## Project tracks

![App Demo](https://github.com/Suyash1035/Web-Application-Hacking/blob/main/Cybersecurity%20Workflow%20Infographic.png)

| Track | What you will build | Evidence of completion |
|---|---|---|
| A. Web exploitation lab | A local, intentionally vulnerable web application lesson with progressive challenges | Screenshots, notes, completed challenge matrix, remediation |
| B. Bug bounty methodology | A repeatable workflow for selecting and testing an explicitly authorized program | Scope review, test log, submitted report ID and final program response (only if obtained) |
| C. HTB Medium machine | A documented methodology report for an eligible active machine | Your own session evidence, notes, flags redacted from public docs |
| D. HTB Insane machine | An advanced methodology report after prerequisite skills are demonstrated | Your own session evidence, custom tooling where appropriate, lessons learned |

**Tasks 1, 3 and 6 from the original brief are duplicates** and are consolidated into Track B. Tracks C and D remain separate because their difficulty and reporting requirements differ.

## Recommended learning order

1. Complete Track A in a local, isolated lab.
2. Practice the same methodology against intentionally vulnerable training targets.
3. Begin Track B only after reading and recording the exact scope and rules of an active disclosure program.
4. Attempt an eligible HTB Medium machine.
5. Attempt an Insane machine only after building confidence with enumeration, exploit analysis, scripting and privilege escalation.

## Repository map

```text
.
├── README.md
├── START-HERE.md
├── docs/
│   ├── project-roadmap.md
│   ├── safety-and-scope.md
│   ├── lab-design.md
│   └── evidence-standard.md
├── labs/
│   ├── web-exploitation/
│   └── linux-privilege-escalation/
├── reports/
│   ├── bug-bounty/
│   └── htb/
├── templates/
│   ├── bug-bounty-report.md
│   ├── htb-writeup-private.md
│   ├── post-mortem.md
│   └── test-log.csv
├── scripts/
│   └── local_http_headers_audit.py
├── assets/
│   ├── diagrams/
│   └── tool-logos/
└── evidence/
    └── screenshots/
```

## Quick start

1. Read [`START-HERE.md`](START-HERE.md).
2. Read [`docs/safety-and-scope.md`](docs/safety-and-scope.md) before testing anything.
3. Follow [`docs/lab-design.md`](docs/lab-design.md) to build the local learning environment.
4. Keep original notes and screenshots in `evidence/`.
5. Use the report templates. Clearly distinguish **observed facts**, **hypotheses**, and **confirmed findings**.

## Tools covered

Kali Linux, Nmap, Burp Suite, OWASP ZAP, Wireshark, Metasploit Framework, Nuclei, ffuf, Subfinder, httpx, Python, Docker/Podman, VirtualBox, Linux, Git and GitHub.

Tool logo reference: [`assets/tool-logos/README.md`](assets/tool-logos/README.md). The included contact sheet is an original text-based reference graphic, not a reproduction of official trademarks. Use official brand assets only under their respective terms.

## Important limitations

- A vulnerability report is successful only when the program confirms it according to its own process. Severity is decided by the program, not by the researcher.
- A public VDP may accept reports without offering rewards. Read the policy carefully.
- Do not assume an asset is in scope because it belongs to the same company.
- HTB machine status, difficulty and write-up eligibility can change. Verify these immediately before starting.
- Never publish flags, credentials, private program data, customer information, or details prohibited by platform rules.
- Do not upload secrets, API keys, VPN configuration, private keys, or unredacted sensitive evidence to GitHub.

## Progress tracker

Use the checklist in [`START-HERE.md`](START-HERE.md). Replace placeholders with genuine evidence as you complete each activity.
