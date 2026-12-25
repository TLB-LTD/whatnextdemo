# Agent rules — wn-demo

Canonical shared workflow: `dev-guides/ai-agent-guidelines/agent-working-rules.md`.

## Repository profile
- Type: `docs`
- Ecosystem: `WHATNEXT`
- Issue tracker: `TLB-LTD/whatnextweb`
- Integration branch: `main`
- Repo-local rules override ecosystem and global defaults.

## Language
- User communication and internal documentation: Vietnamese.
- Code, comments, identifiers, and commits: English.

## Delivery
- Use a dedicated task branch unless this repository explicitly documents a main-only docs/demo workflow.
- Run the repository's own lint, typecheck, test, and build gates before shipping.
- Do not deploy production without the user's approval.
- When a choice is not spelled out, follow `PRODUCT.md` of `wn-web` (one product, one file). Security notes are in `SECURITY.md`.
- Run and try the demo before merge, following `.claude/skills/verify/SKILL.md`.
