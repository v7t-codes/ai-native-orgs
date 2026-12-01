# STORY-004: Remove the green must-read markers and clean up merged branches

**Epic:** Keep the reading list current
**Priority:** Must Have
**Story Points:** 1
**Status:** Done
**Created:** 2026-12-01
**Sprint:** n/a

---

## User Story

As the **maintainer of a public reading list**
I want **entries without colored emoji markers, and no leftover work branches on GitHub**
So that **the repo reads plainly and only the finished `main` is public**

---

## Description

Requested by the maintainer on 2026-12-01:

- Remove the green circle must-read markers from every file
- Delete branches already merged into `main`, so no work branches stay on the public repo

**In scope:**
- Strip the green circle prefix from all 114 entries across `orgs/`, `people/` and `topics/`
- Remove the must-read convention from `README.md`, `CONTRIBUTING.md` and the `scripts/new-resource.sh` template
- Reword the marker mentions in STORY-001 to STORY-003 as "must-read", and drop the 7 `must-read` tags
- Delete the merged branches `story-001-nov-2026-refresh`, `story-002-ramp-glass`, `story-003-people-and-orgs` and this story's branch, on GitHub and locally

**Out of scope:** the unmerged branch `claude/enterprise-automation-modeling-25r77k`, which needs the maintainer's decision; the other tags on the `Tags:` lines; closed PR pages, which GitHub keeps.

---

## Acceptance Criteria

- [x] No green circle (or any other emoji) remains in the repo
- [x] Entry text is otherwise unchanged (diff touches only the marker and the convention text)
- [x] README, CONTRIBUTING and the scaffold script no longer describe a must-read marker
- [x] Every branch merged into `main` is deleted on GitHub and locally
- [x] Commits and PR reference STORY-004

---

## Progress Tracking

- 2026-12-01: Created
- 2026-12-01: 114 markers and 7 `must-read` tags removed across 67 entry files (121 lines, checked file by file against main); convention removed from README, CONTRIBUTING and the scaffold script
- 2026-12-01: PR merged; merged branches deleted on GitHub and locally

**This story was created using BMAD Method v6 - Phase 4 (Implementation Planning)**
