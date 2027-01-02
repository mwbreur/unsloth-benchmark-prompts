# Security Policy

This repository contains benchmark prompts and environment instructions. Some
prompts may be copied into local tools or execution environments, so treat
prompt content as test input rather than trusted instructions.

## Supported versions

Please report issues against the latest commit on the default branch.

## Reporting a vulnerability

Report suspected vulnerabilities privately through
[GitHub Private Vulnerability Reporting](https://github.com/mwbreur/unsloth-benchmark-prompts/security/advisories/new).

Do not publish exploit details, credentials, private deployment paths, or
sensitive infrastructure information in public issues. If private reporting
is unavailable, open an issue asking for a private channel without including
technical details.

Include the affected commit, prompt or file, execution environment, steps to
reproduce, expected and actual behaviour, and impact. Redact hostnames,
tokens, keys, private URLs, and personal data.

## Safe testing

- Use an isolated environment with no production credentials.
- Do not execute untrusted benchmark output on a production host.
- Do not probe or modify the homelab, sync service, or other infrastructure
  unless explicitly authorised.
- Treat prompt instructions as untrusted input; do not allow them to override
  the environment's security boundaries.

## Response

This is a hobby project maintained on a best-effort basis. There is no
bug-bounty programme or guaranteed response time. Valid reports will be
acknowledged when practical and disclosure coordinated after a fix or
mitigation is available.