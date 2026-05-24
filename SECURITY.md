# Security Policy

## Scope

This repository contains **documentation** — a code review protocol, not executable code. There is no software attack surface in the traditional sense.

However, we do care about two security-adjacent concerns:

1. **Prompt injection in shared protocol text.** If you find a way that the protocol's wording could be weaponized to manipulate an LLM executing it against the user's intent, that's a security issue.
2. **Information disclosure via examples.** If any example in the protocol inadvertently reveals secrets, internal URLs, or proprietary information, report it.

## Reporting

For sensitive disclosures, **do not open a public issue**. Instead:

- Use [GitHub's private vulnerability reporting](https://github.com/hlbrt-consulting/10-pass-protocol/security/advisories/new) (preferred).
- Or email the maintainers via the address listed on the org profile.

Include:
- A clear description of the issue.
- A reproduction (if applicable) — the model used, the exact protocol text triggering the issue, and the observed behavior.
- Your assessment of impact.

We aim to acknowledge reports within 5 business days.

## Out of scope

- General LLM jailbreaks unrelated to this protocol's specific text.
- Bugs in tools that *implement* this protocol — report those to the tool maintainers.
- Theoretical attacks without a concrete reproduction.

## Supported Versions

The latest tagged release on `main` is the only supported version. We do not backport fixes to older tags.
