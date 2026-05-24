# Contributing to the 10-Pass Protocol

The protocol evolved from production incidents, and it continues to evolve. Contributions are welcome — especially ones grounded in real failure modes you've observed.

## What we're looking for

**High-signal contributions:**

- **A failure mode the 10 passes miss.** Open an issue with a concrete production example (redacted as needed) describing the bug class and which pass would have caught it.
- **A pattern that improves detection.** A sub-check, heuristic, or rephrasing that empirically reduces a false-negative rate. Include before/after evidence if possible.
- **A model-specific adherence note.** If you've tested the protocol against a specific model (Claude, GPT, Gemini, open-weight) and found systematic gaps in instruction-following, document it.
- **Translations.** The protocol is currently English-only. Translations into other working languages are welcome — open an issue first to coordinate.

**Lower-signal contributions** (still welcome, but please discuss first):

- Wording changes for clarity.
- New passes proposed without a concrete failure-mode justification.
- Re-ordering passes.

## What we're NOT looking for

- **Theoretical additions.** "What if you added a Pass 11 for accessibility?" — only if you can show a real bug class the existing 10 miss in your codebase.
- **Tool integrations.** This is a protocol spec, not an implementation. Build your tool, link to it from a README — we'll add it to a "Tools using this protocol" section once a few exist.
- **Style nitpicks.** Pass on these unless the rephrasing genuinely improves comprehension.

## Process

1. **Open an issue first** for anything beyond a typo. Describe the failure mode, the evidence, and the proposed change. Wait for a thumbs-up before opening a PR.
2. **One change per PR.** Don't bundle.
3. **PRs that modify the protocol** must include:
   - A "Why this change" section in the PR description.
   - At least one concrete example (production bug, test case, or model run) that demonstrates the gap being filled.
4. **Style:** lowercase headings inside subsections, sentence case in titles, no trailing periods in headers. Match the existing tone — direct, specific, no marketing language.

## Code of Conduct

This project follows the [Contributor Covenant Code of Conduct](CODE_OF_CONDUCT.md). By participating, you agree to abide by it.

## License

By contributing, you agree that your contributions will be licensed under the [MIT License](LICENSE).

---

*This protocol is opinionated. Disagreement is welcome — but ground it in evidence, not preference.*
