# Code of Conduct

## 1. Purpose

This Code of Conduct establishes standards for respectful collaboration and technical accuracy within the **General Engineering Notes** repository (`general_engineering_notes`). Everyone contributing to or editing this vault (human authors and automated tools alike) is expected to follow both the community conduct rules and the vault authoring standards documented in `gen-notes-audit.md`.

## 2. Community Standards

Contributors are expected to:
- Communicate constructively, respectfully, and collaboratively.
- Welcome feedback and corrections on mathematical, scientific, and formatting accuracy.
- Refrain from harassment, personal insults, discriminatory language, or disruptive behavior.

## 3. Vault Authoring & Verification Rules

All note edits and additions must strictly follow `gen-notes-audit.md`:
1. **Verify Textbook Citations:** For Mathematics (`content/math/`), every definition, lemma, theorem, corollary, proposition, example, and numbered equation cited must be verified directly against the course textbook (*Math 1a Textbook*, DTU Mathematics 1a) with exact numbering (e.g., `Lemma 4.6.1`, `Theorem 5.4.1`, `Definition 13.0.1`, `Appendix A.2`). Never fabricate or extrapolate theorem numbers.
2. **Maintain Appendices:** Reference sheets (such as `content/math/appendix/differentiation-and-integration-rules.md`) must live under `content/<subject>/appendix/`, be indexed in `appendix/index.md`, and be linked from the subject root `index.md`.
3. **Preserve Formatting & Link Integrity:**
   - Do not use em dashes (`—`) anywhere in note body prose (allowed only in YAML `title` and `# H1` headers).
   - Wrap YAML `title` values in double quotes whenever they contain a colon (`:`), and ensure `title` matches the `# H1` header.
   - Store all images flat in `content/assets/` and embed them via `![[filename.png]]`.
   - Use shortest unique slugs for intra-subject links and full paths when filenames collide across lectures (e.g., `index`, `core-formula-sheet`) or across subjects.
4. **Verify Builds:** Before finalizing changes, verify there are no broken links, invalid frontmatter entries, missing assets, or Quartz build failures (`npx quartz build`).

## 4. Scope

This Code of Conduct applies to all contributions, commits, pull requests, issues, and automated edits in this repository.
