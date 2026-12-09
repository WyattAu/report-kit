# AGENTS.md — report-kit

<!-- gen-agents-md v1 managed: begin (regenerate with scripts/gen-agents-md.py) -->
Generated 2026-12-09 from engineering-standards/estate.yml.

**What this is**: Trial balance and aging reports over double-entry (the estate's ledger crate). Per-currency by construction: the balance identity is checked per currency, and a ledger balanced in GBP and unbalanced in JPY is reported as exactly that. The accounting equation is a runtime check with the period's result still sitting in revenue and expense -- no closing entries are required for a truthful report. Aging buckets escalate on the promised date, never the issue date, per the item's own currency. The cut-off is a YYYY-MM-DD string comparison. Registered 2026-10-23 the day it appeared; composed the same day in estate-integration's reporting suite.

| Registry | |
|---|---|
| area | money |
| status | core |
| crates.io | `report-kit` |
| site | https://report-kit.wyattau.com/ |
| docs tier | k |

**Canon**: validation ladder and invariants live in engineering-standards/
AGENTS.md; fleet rules in ~/.config/opencode/instructions/; key pattern
in the estate-keys skill. Dogfood before writing: `gh search code --owner WyattAu`.
<!-- gen-agents-md v1 managed: end -->

<!-- hand-authored: preserved on regeneration -->
## Hard rules

- (repo-specific rules; what would break if an agent ignored them?)

## Known traps

- (lessons that cost real debugging time)
<!-- end hand-authored -->
