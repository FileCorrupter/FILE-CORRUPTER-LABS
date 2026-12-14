# FC-LAB-004 | OSINT Investigation

**FILE CORRUPTER LLC** | THINK. HACK. DEFEND.

| Difficulty | Duration | Environment |
|---|---|---|
| Intermediate | 30–45 minutes | Browser or text editor; no tools required |

## Mission

A fictional organization, Northstar Research, asks you to analyze a suspicious lookalike domain. Your job is to correlate evidence, determine what is supported, and produce a concise threat intelligence report.

**Scope:** All records below are invented for training. The `.example` domain names and documentation IP addresses are placeholders. Do not query, scan, contact, or attempt to access real infrastructure or people for this lab.

## Learning objectives

- Distinguish passive OSINT from active reconnaissance.
- Correlate DNS, registration, certificate and mail evidence.
- Construct a timeline and assign confidence to analytical judgments.
- Avoid confusing shared infrastructure with actor attribution.

## 1. Evidence packet

All timestamps are UTC. These are simulated observations, not live tool results.

| ID | Time (2026-11-18) | Source | Observation |
|---|---|---|---|
| E01 | 09:00 | Approved asset inventory | Official domain: `northstar.example`; approved IP: `192.0.2.20` |
| E02 | 09:10 | Simulated registration snapshot | `northstar-help.example` created at 08:45; registrant redacted |
| E03 | 09:15 | Simulated passive DNS | `northstar-help.example` resolved to `198.51.100.42` at 09:05 |
| E04 | 09:20 | Simulated certificate record | Certificate for `northstar-help.example` logged at 08:58 |
| E05 | 09:30 | Sanitized email report | Message displays “Northstar Support”; link host is `northstar-help.example`; no confirmed clicks |
| E06 | 09:40 | Simulated passive DNS | Unrelated `demo-shop.example` also resolved to `198.51.100.42` |
| E07 | 09:45 | Approved asset inventory | `northstar-help.example` is absent from the organization's approved domain list |

## 2. Map the relationships

```mermaid
flowchart LR
    A[Approved asset inventory] --> B[Official domain]
    C[Reported email] --> D[Lookalike domain]
    D --> E[Documentation IP 198.51.100.42]
    F[Unrelated domain] --> E
    G[Certificate record] --> D
```

The diagram shows recorded relationships, not proof of malicious control. Shared IPs may be a consequence of shared hosting, proxies or other legitimate infrastructure.

## 3. Build an investigation timeline

Sort the events by when they happened, not just when the analyst received them.

| Event time | Event | Evidence ID |
|---|---|---|
| 08:45 | | |
| 08:58 | | |
| 09:05 | | |
| 09:30 (report received) | | |

For each event, distinguish source observation time from underlying event time. Do not assume the message was sent at 09:30; that is when the report was recorded.

## 4. Assess the evidence

Use this rubric: **High** = direct, corroborated evidence with few plausible alternatives; **Moderate** = credible evidence with important gaps; **Low** = limited or ambiguous support. Confidence expresses strength of evidence, not a numerical probability.

Complete the assessment before opening the answer key.

| Claim | Supporting IDs | Confidence and explanation |
|---|---|---|
| The reported message links to an unapproved lookalike domain. | | |
| The domain is potentially being used for phishing. | | |
| The same attacker owns both domains on the shared IP. | | |
| Credentials were stolen. | | |

## 5. Write a defensive intelligence report

Use this structure:

```text
Title: Suspected Northstar impersonation
Scope: Synthetic OSINT training dataset
Executive summary:
Key findings and evidence IDs:
Confidence and alternative explanations:
Indicators (synthetic only):
Known unknowns:
Recommended defensive actions:
```

Recommended actions for a real authorized incident could include checking internal email logs, reviewing domain ownership records with the appropriate team, validating the reported message through a trusted channel, and applying narrowly scoped defensive controls after validation. Avoid blocking a shared IP without assessing collateral impact. Never claim that credentials were compromised without supporting evidence.

## Knowledge check

1. Does a valid TLS certificate prove a site is trustworthy?
2. Does a shared IP prove common ownership?
3. Why preserve timestamps and evidence IDs?
4. Which evidence would help confirm credential compromise?

<details><summary>Answer key and model assessment</summary>

- Timeline: E02 domain creation; E04 certificate logging; E03 DNS resolution; E05 message report.
- High confidence: E01, E05, E07 establish the reported link is a lookalike outside the approved list in this fictional dataset.
- Moderate confidence: E02, E03, E04, E05 and E07 support suspected phishing; page content and intent remain unverified.
- Low confidence/unsupported: E03 and E06 show IP reuse, not ownership or attacker identity.
- Unsupported: no confirmed clicks, submissions or unauthorized account activity are provided.

Knowledge check: (1) No; TLS does not establish benign intent. (2) No. (3) They support reproducibility and chronology. (4) Authorized identity, email, endpoint and relevant application logs could corroborate compromise.

</details>

## References

- [RFC 5737: IPv4 Address Blocks Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc5737)
- [RFC 2606: Reserved Top Level DNS Names](https://www.rfc-editor.org/rfc/rfc2606)

Copyright © 2026 FILE CORRUPTER LLC. Educational use in authorized environments only.
