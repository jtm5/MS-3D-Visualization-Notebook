# AI Usage Log: Meteor Scatter 3D Explorer

This log records every substantive AI-assisted session on the project "Meteor Scatter 3D Explorer".

Required by the HamSCI Generative AI Use Agreement, and by any institutional or funder policy
that applies to this project (see `.claude/rules/ai-governance.md`).

**This log is the source of truth for what AI did on this project.** A disclosure paragraph in a
manuscript, poster, or software release summarizes this log truthfully. Keep it current: an
entry written from memory weeks later is not a record.

## Entry format

```
## [YYYY-MM-DD HH:MM TZ]
- **Tool**: Claude (Anthropic), <exact-model-id>
- **Session Purpose**: What the session set out to accomplish
- **Sections/Files Affected**: Specific files, sections, or documents touched
- **Nature of Contribution**: Draft / Edit / Analysis / Code generation / Research / Scaffolding
- **Human Review Status**: Reviewed and verified / Partially reviewed / Pending review
- **Git Hash**: 8cc03fb on branch `complete-template-setup` (PR to be opened by Tom via GitHub web)
```

The date and time come from the system clock via `date`, never from an estimate. The `/commit`
command produces this format and appends it in the right order.

---

<!-- Append new entries below this line, newest at the bottom. -->

## [2026-11-24 17:18 UTC]
- **Tool**: Claude (Anthropic), claude-opus-5-5
- **Session Purpose**: Adopt the HamSCI `ai_project_template` (commit a09f960) into this
  repository: AI governance rules, `/commit` and `/template-sync` workflows, session-start
  template check, AI usage log, issue templates, CITATION.cff, and getting-started guide. Fill in
  project placeholders derivable from the README; leave lead, institution and funder fields for
  the maintainer.
- **Sections/Files Affected**: `.claude/` (new), `.github/ISSUE_TEMPLATE/` (new), `CLAUDE.md`,
  `CITATION.cff`, `ai/ai_usage_log.md`, `docs/GETTING_STARTED.md` (all new), `.gitignore`
  (the original four entries kept first, in their original order, after review feedback that
  the reordered diff looked like a deletion; the template's entries follow). Template `README.md`, `LICENSE` and
  `.claude/rules/latex-writing.md` not adopted.
- **Nature of Contribution**: Scaffolding
- **Human Review Status**: Reviewed and verified
- **Git Hash**: see the commit adding this entry on branch `adopt-ai-project-template`

## [2026-11-24 17:40 UTC]
- **Tool**: Claude (Anthropic), claude-opus-5-5
- **Session Purpose**: Fill in the template placeholders left open by PR #1, from answers given
  by N. A. Frissell (W2NAF) on Tom's behalf: lead, collaborators, working group, institution,
  funder, project period, disclosure name, citation author and license.
- **Sections/Files Affected**: `CLAUDE.md` (project details, repo tree), `.claude/rules/ai-governance.md`
  (Tiers 2 and 3 removed; disclosure name), `CITATION.cff` (author, license), `LICENSE` (new, MIT),
  `.claude/template.json` (`LICENSE` and `ai-governance.md` now customized).
- **Nature of Contribution**: Edit
- **Human Review Status**: Reviewed and verified
- **Git Hash**: see the commit adding this entry on branch `fill-template-placeholders`

## [2026-11-26 18:29 EST]
- **Tool**: Claude (Anthropic), claude-sonnet-5-5
- **Session Purpose**: Review the remaining template setup tasks, add an AI disclosure to the README,
  create the `notes/` folder with a session note, and diagnose a missing-map problem and a
  firewall prompt (no code changed).
- **Sections/Files Affected**: `README.md` (AI disclosure section), `notes/2026-11-26_template-completion.md`
  (new). Tom's own edits in the same commit: `CITATION.cff`, `CLAUDE.md`, `ai/ai_usage_log.md`
  (review status of the two earlier entries), `docs/GETTING_STARTED.md` (deleted).
- **Nature of Contribution**: Analysis, Edit (docs)
- **Human Review Status**: Pending review
- **Git Hash**: 8cc03fb on branch `complete-template-setup` (PR to be opened by Tom via GitHub web)

## [2026-12-15 17:16 EST]
- **Tool**: Claude (Anthropic), claude-sonnet-5-5
- **Session Purpose**: Add a readout of phi, half the angle at the reflection point between the
  directions to TX and to RX (the angle in the sec^2(phi) term of the trail duration equations),
  to the 3D page. Tom confirmed which angle the reference uses. Also commits the session note on
  the IPv6 map-tile problem diagnosed earlier (no code change for that).
- **Sections/Files Affected**: `meteor_core.py` (readout in the page template's update function),
  `README.md` (new bullet in the 3D page section), `notes/2026-11-26_ipv6-map-tiles.md` (new)
- **Nature of Contribution**: Code generation, Edit (docs)
- **Human Review Status**: Pending review
- **Git Hash**: ffd91f2 on branch `add-tx-rx-angle-readout` (PR #4)
