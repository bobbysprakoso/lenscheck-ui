# Installation Guide

Clone directly into your agent's skills directory (the repo root contains `SKILL.md` and `references/`).

## Install by Platform

### Claude Code
```bash
# Project-level
git clone https://github.com/bobbysprakoso/lenscheck-ui.git .claude/skills/ui-quality-review
# Or global
git clone https://github.com/bobbysprakoso/lenscheck-ui.git ~/.claude/skills/ui-quality-review
```

### OpenCode
```bash
# Project-level
git clone https://github.com/bobbysprakoso/lenscheck-ui.git .opencode/skills/ui-quality-review
# Or global
git clone https://github.com/bobbysprakoso/lenscheck-ui.git ~/.config/opencode/skills/ui-quality-review
```

### Codex CLI
```bash
# Project-level
git clone https://github.com/bobbysprakoso/lenscheck-ui.git .agents/skills/ui-quality-review
# Or global
git clone https://github.com/bobbysprakoso/lenscheck-ui.git ~/.agents/skills/ui-quality-review
```

### Hermes CLI
```bash
git clone https://github.com/bobbysprakoso/lenscheck-ui.git ~/.hermes/skills/ui-quality-review
```

### OpenBot
Register via your local skill library or copy into `<agent-workspace>/.agents/skills/ui-quality-review/`.

## Verify
Ask your reviewer agent: *"Review this UI implementation for usability, layout, states, responsiveness, and WCAG 2.2 AA using ui-quality-review."*
