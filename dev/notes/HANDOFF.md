# Session Handoff - 2026-10-05

lc-open-hw (ucla-imls-open-sci/lc-open-hw), now `life_cycle: beta`. Repo is under ucla-imls-open-sci, so the Carpentries GenAI rule does not apply.

## Accomplished
- Fixed the failing PR build: #28 (upload-artifact v3 to v4, `overwrite: true` on second `pr` upload), #29 (pr-* workflows pinned to ubuntu-22.04). All merged, main deploys green
- Merged feedback PRs: #9, #10, #11, #12, #13, #15, #18, #19, #25 (instructor notes, learner profiles, jargon-buster warm-up, Venn SVG, OSPO/tech transfer section, finding-OSH route)
- #36 prereq callout in `index.md`; #37 `life_cycle` to beta (Tim's call: March pilot + Berlin 2026-09-24 taught by non-authors + feedback worked in)
- Captured task 24 on `ospo_network`: make the iASSIST 2026 handout generic/reusable

## Pending - pick up here next session
1. #17 life cycle, QC, safety (`episodes/lesson2.md` and/or `lesson4.md`), intro level
2. #14 depositing and citing (`lesson4.md`, `introduction.md`); verify DataCite/RDA claims against sources first
3. #16 documentation as community building: Turing Way part now, leave marked gap for jcolomb's guide link (ask in #16)
4. #20 challenge audit, after #14/#16/#17 land
5. #21 running example: needs Tim's decision first
6. Fix `learners/reference.md` line 58: "Glasgow" link (eprints.gla.ac.uk/196477) is a LEGO metadata game pack, not an OSH paper
7. #11 follow-up: fill "to confirm" timings and breaks in `instructors/instructor-notes.md` from the Berlin run; episode `teaching:`/`exercises:` times unchanged
8. `update-cache.yaml`, `update-workflows.yaml` still on ubuntu-latest, likely need 22.04 pin

## Decisions made
- One PR per issue; sequence PRs touching the same file (`introduction.md`, `lesson4.md`)
- Kept SVG Venn over Mermaid: `venn-beta` rejects accTitle/accDescr, which Workbench requires
- Cited only verified sources (CERN OSPO, UW-Madison OSPO, UC OSPO iASSIST handout, Ithaka S+R)

## Files modified
- `episodes/*.md`, `index.md`, `profiles/learner-profiles.md`, `instructors/instructor-notes.md`, `episodes/fig/open-definitions-venn.svg`, `.github/workflows/pr-*.yaml`, `config.yaml` (all merged to main)

## Blockers / waiting on
- jcolomb's documentation guide link (#16); Berlin timing data (#11); Tim's call on #21
- If the iASSIST handout is renamed, update its link in `episodes/lesson5.md`
