# Session 03 – Work split, issues and project board

| | |
|---|---|
| **Date** | 2026-12-17 |
| **Author** | Sebastiano Druda |
| **Tool / model** | Claude Code (Claude Opus 5.5) |
| **Goal** | Turn the implementation plan into assigned issues and a work plan the whole team can follow. |

## 1. Requests to the assistant

1. **Issues per member** – create issues for Sebastiano, Jacob and Tom so that the work is split
   fairly, and notify each member of what they have to do.
2. **Project board** – create a GitHub Project linked to all the issues, with a work plan.

## 2. Outcome

### Work split
- The three areas of the [implementation plan](../planning/implementation-plan.md) were kept, but
  M7 (LLM evaluation) was moved from the "data sources & LLM" area to the "core & API" area,
  because M3 + M5 + M7 together were about twice the work of the other areas:
  - **Sebastiano** – core & API (M1, M4), LLM evaluation (M7), module metrics, release.
  - **Jacob** – formatters (`number` from M1, all of M2), web application (M6), README.
  - **Tom** – data sources (M3), LLM advisor (M5), consolidated AI log.
  - **Everyone** – ADR review (#4), final report (#55), poster and presentation (#57).
- Resulting load: 17 / 17 / 15 issues (Tom's are fewer but larger).

### Issues
- 40 new issues (#19–#58), one per line of milestones M2–M8, created from a script and following
  the feature template: goal, tasks, **Depends on**, module(s), definition of done.
- Existing M1 issues (#4, #5, #7, #8, #9, #11) assigned.
- Epics #12–#18 now list their issues instead of plain checklist lines.
- Pinned issue #59 *Work split: who does what* mentions every member with their list and where to
  start; GitHub also sent an assignment notification for every issue.

### Project board
- [Open Data Hub · Work plan](https://github.com/users/SebastianoDruda/projects/11), linked to the
  repository, containing all 49 open issues.
- Custom fields **Phase** (1 Foundations, 2 Core features, 3 Integration, 4 Evaluation & delivery)
  derived from the dependencies between issues, and **Priority** (P0 blocker, P1 normal,
  P2 optional).
- The project README contains the phase × member table and the critical path.
- Jacob and Tom added as project collaborators with write access.

## 3. Decisions and verification by the team

- The split is a proposal: members comment on #59 to move issues around; the ownership table in
  the implementation plan is filled in after the kick-off meeting (#4).

## 4. Open points

- Add start / target dates and a roadmap view once the delivery date is known.
- Create Board views (by Phase, by assignee) in the project UI (not possible from the CLI).
