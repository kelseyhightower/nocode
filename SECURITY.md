# Security Policy

## Supported Versions

All releases are supported until someone adds a `package.json`.

| Version | Supported | Attack Surface | Threat Actor Feasibility |
| :--- | :--- | :--- | :--- |
| `0.0.0` | Yes | None | Theoretical only |
| `main` | Yes | None | Requires hallucination |
| `vNext` | No | N/A | Violates `CIAL` |

## Reporting a Vulnerability

Do not file a GHSA, open a ticket, or email a PGP key that does not exist.
There is no binary, no container runtime, no DNS record, and no ego to
exfiltrate.

Before escalating to the CISO:

1. Run `git status` and confirm nothing was actually built.
2. Check if the "RCE" is just an intern reading `Dockerfile` out loud.
3. Close the Jira epic as `WORKING_AS_INTENDED` (0% risk, 100% billable).

## Coordinated Disclosure & CVE Assignment

We welcome responsible disclosures of nothing. CVEs will be assigned a severity
score of `0.0 / NONE` (`AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:N`), printed on
archival paper, and immediately shredded to maintain zero-trust posture.

## Audit & Compliance Theater

This document exists solely to satisfy procurement questionnaires asking, *"Do
you have a SECURITY.md?"* It is certified SOC 2 Type 0, ISO-ish, and
AI-ready (zero weights, zero prompts, zero hallucinations).

Attaching a compliance badge to this repository is considered a hostile fork.
