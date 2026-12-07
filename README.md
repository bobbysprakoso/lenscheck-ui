# ui-quality-review (Standalone Skill)

A standalone, independent UI quality and accessibility review skill following the open **Agent Skills (`SKILL.md`)** format.

Works in **OpenCode, Claude Code, Codex CLI, Hermes CLI, OpenBot**, and other `SKILL.md`-compatible agent harnesses—with **zero external skill dependencies**.

## What Is Included

- [`SKILL.md`](SKILL.md) — Read-only reviewer rules, 6 audit dimensions, and `PASS / PASS WITH LIMITATIONS / FAIL` verdict format
- [`references/review-rubric.md`](references/review-rubric.md) — Severity definitions and acceptable evidence per dimension

## When to Use

- Auditing a live web app, staging URL, or local build before release
- Verifying an implementation against a UI spec, design file, or WCAG 2.2 AA baseline
- Separating the **QA/reviewer** role from the **builder/designer** role

See **[INSTALL.md](INSTALL.md)** for installation across platforms.

## License

**[MIT License](LICENSE)** — free for personal and commercial use. See [NOTICE.md](NOTICE.md).
