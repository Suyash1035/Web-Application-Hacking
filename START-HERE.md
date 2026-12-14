# Start Here — Your First 7 Sessions

This plan is intentionally incremental. Each session should produce a small artifact in the repository.

## Session 1 — Prepare the workspace
- [ ] Create a dedicated lab VM or isolated lab network.
- [ ] Take a clean VM snapshot.
- [ ] Install/update Kali Linux or your preferred testing OS.
- [ ] Install Git, Python 3 and a browser.
- [ ] Create a private GitHub repository first; publish only sanitized material.

**Deliverable:** `evidence/environment-inventory.md` with OS, VM resources, tool versions and network mode. Do not include personal IPs or secrets.

## Session 2 — Learn the web request lifecycle
- [ ] Review HTTP methods, status codes, cookies, sessions and same-origin concepts.
- [ ] Capture your own requests in Burp Suite Community or OWASP ZAP.
- [ ] Identify request parameters, headers and response behavior.
- [ ] Record one normal request/response pair from your local lab.

**Deliverable:** a sanitized request/response note.

## Session 3 — Access control and authorization
- [ ] Create two test users in a local lab.
- [ ] Compare what each user can access.
- [ ] Test only lab-owned records and accounts.
- [ ] Write down expected versus observed authorization behavior.
- [ ] Explain the fix: server-side authorization on every sensitive operation.

**Deliverable:** completed challenge 01.

## Session 4 — Input handling
- [ ] Study how the application validates and parameterizes input.
- [ ] Use the lab's safe exercises to identify SQL injection and reflected/stored XSS concepts.
- [ ] Record the root cause and defensive fix, not just the test string.

**Deliverable:** completed challenge 02 and 03.

## Session 5 — Linux privilege boundaries
- [ ] Review users, groups, permissions, services and sudo policy.
- [ ] Enumerate the deliberately misconfigured local training VM.
- [ ] Explain the misconfiguration and least-privilege remediation.
- [ ] Do not run privilege-escalation checks on a system you do not own or administer.

**Deliverable:** one privilege-boundary analysis.

## Session 6 — Report writing
- [ ] Write a concise impact statement.
- [ ] Include prerequisites, reproducible steps and evidence.
- [ ] Include a practical remediation.
- [ ] Redact secrets and personal data.

**Deliverable:** one report using a template.

## Session 7 — Review and publish
- [ ] Run the evidence checklist.
- [ ] Remove credentials, tokens, VPN files, target secrets and prohibited material.
- [ ] Verify that screenshots are genuine and unaltered except for redaction/cropping.
- [ ] Add a lessons-learned section.
- [ ] Push sanitized project files to GitHub.

**Deliverable:** first portfolio release.

## Definition of done

A task is not complete because a tool ran or a screenshot exists. It is complete when you can explain:
1. What was in scope?
2. What was the security hypothesis?
3. What evidence confirms or rejects it?
4. What is the security impact?
5. How should the issue be fixed?
6. What did you learn?
