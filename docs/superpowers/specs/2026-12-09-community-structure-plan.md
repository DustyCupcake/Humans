# Community structure in Humans: plan

**Status: proposed vision, for Peter's plan check and the Humans & IT Infrastructure Updates WG. Nothing here is built.** Written 9 Dec 2026, revised 10 Dec, by Cupcake and Claude. It replaces the earlier goal-state specs on `spec/tasks-teams-navigation` and the first-version plan on `tasks-mvp`. `2026-11-28-tasks-projects-design.md` (not merged) stays as the basis for projects. Those stay as history. Where they disagree with this plan, this plan wins until Peter says otherwise.

## Sources

| Source | Weight |
|---|---|
| "How the community runs itself", Parts 1 to 4 (adopted by community vote) | **What** Humans must support. Implementation detail is open, but the structure is not up for renegotiation. Paid setup and strike leads (Part 4, section 3) are being revisited and are out of this plan |
| Same document, Part 5 (mock-ups) | Not voted. The WG owns it, so this plan and the UI/UX direction fill it in |
| UI/UX direction, 8 Dec (`spec/ui-ux-direction`) | Our design for how people find and use all of this |
| Peter's `main` at `6349c7921` | What exists: Tasks PRs 1 to 5 and MCP tools, Roles, Permissions, `teams.move-roles` designed but not built |

The proposal says changes to permissions, public pages and roles need the maintainer's sign-off first. We read that as sign-off on **how**, not on **whether**.

## The model

| Proposal | In Humans | State |
|---|---|---|
| **Department** | A top-level team | Built (Teams) |
| **Core tasks** (Coordination, Recruitment, Contact point, Reporter, Meeting organiser, Panel representative) | Six standard **roles** per department, seeded from a template. Coordination is the coordinator role | Roles built; template not |
| **Coordinator** | The coordinator-flagged role on a department | Built, but filled only by Admin and RolesAdmin (see C5) |
| **Task** | `TaskItem` on a team | Built |
| **Project** | A **task list**: a goal, an owning department, and tasks from any department. A task can be in several projects. Its contributing departments are those whose tasks are in it (see C1) | Not built. Spec: `2026-11-28-tasks-projects-design.md` |
| **Lead** | A flagged task in the project (see C11). Its fill mode can be Confirmed or Endorsed, as the proposal says leads are chosen | Not built |
| **Sub-team** | An existing level-2 team. It stays what it is, including the internal account Peter calls a "project" (it pays for water, container moves and the like) | Built (Teams) |
| **Working group** | An owner kind, not a team (see C2) | Workgroups register built; no tasks or roles on it |
| **Cluster** | A grouping of departments for navigation, meetings and shared milestones. No authority | Not built; waits on Dani's mapping |
| **Shared calendar, milestones** | Dated milestones linked to departments, with a status and the tasks that lead up to them | Not built |
| **Open / Confirmed / Endorsed** | A fill mode on each task and role | Tasks has only a needs-approval switch |
| **Yearly re-affirmation, endorsement, interim appointment** | Selection machinery for roles and tasks | Not built |
| **Backstop (PM team)** | A computed state on critical tasks, with the reason shown | Not built |

Words: the screen says *department*, *Coordinator* (see C3) and *shared calendar*. Code keeps `Team`.

## Stages

Each stage is several PRs. A stage needs Peter's sign-off before any piece that touches permissions, roles or public pages.

**Stage 0: on paper, now**
- Ask this year's Coordinators whether they take the Coordinator role for 2027, as the first yearly re-affirmation. Offer the five other roles to split off. A tracked survey works with what is built (an Identified Surveys invitation per person). The deadline is still open in the proposal. A role nobody confirms stays open on `/Roles`.
- Recruit R&R, which several later steps depend on.

**Stage 1: foundations**
1. `teams.move-roles` (Peter's 29 Nov design) and the Roles section's independence from Teams.
2. Seed the five standard roles on every active department, and show the six on its page.
3. Projects as task lists: the 28 Nov design (link table, computed progress, hidden flag, lead task), built after Tasks PR 5. Two PRs: projects, then project bulk load (C1).
4. Working groups as an owner kind for tasks and roles (C2).

**Stage 2: tasks the way the proposal fills them**
5. A **fill mode** on tasks: Open, Confirmed, Endorsed. Critical tasks and tasks with requirements start as Confirmed.
6. **Requirements** on tasks: a qualification, a signed agreement, a consent check.
7. **Proposed tasks:** a department accepts or declines what the PM team or another department proposes. Anyone can propose a task on a department's page.
8. **Unanswered requests** pass to the Coordinator after N days, then to R&R.
9. **Notes and a handbook** per task and department, and a handover note when someone lets go.
10. **Copy to the next event**, tasks and projects.
11. **Track record** shown on a request, with optional automatic confirmation.

**Stage 3: selection machinery** (one design, used by roles and tasks; C6 places it)
12. Vacancy flag and advertising, candidacy, endorsement with a note and a public count, the endorser pool as a setting.
13. Interim appointment by R&R after 14 days, published, lapsing at re-affirmation, no self-appointment.
14. **Yearly re-affirmation** in the app, with a lapse list. This replaces the Stage 0 survey from the next cycle.
15. Rules and settings visible to everyone, changes announced and recorded, held by a dedicated task.

**Stage 4: reporting and the shared calendar**
16. Milestones, shared and department, with status, linked to departments and to the tasks that lead up to them.
17. Dependency risk flagged on both sides (C8).
18. The department timeline as the home view, the cross-department calendar, and the "no Coordinator" flag.
19. Backstop: a computed "needs more input" state on critical tasks, shown with its reason, with the yearly count and share.

**Stage 5: how it looks** (the UI/UX direction, lowest risk first)
20. Header actions on phones, tables that act in place and become cards on phones.
21. Participate / Event / Manage navigation and landing pages.
22. The department page as a workspace: tools as pages, projects, roles, timeline.
23. One compose screen for messages, with "send as".

**Stage 6: permissions bridge** (needs Peter's explicit approval, as both documents say)
24. Tasks as a permission source. A per-department ceiling on the keys roles and tasks can carry. A department-level equivalent of each section's `*Admin` role.
25. Access to Google groups, drives and email lists follows holdings, not membership (C4).

**Stage 7: concerns and panels.** The proposal's Part 2, section 2 is still being developed. Rework the concerns spec once it settles. Humans has no Concerns section yet.

Stages 1 to 3 do not depend on Stage 5. Stage 6 can start whenever Peter signs off.

## Contradictions and clarifications

"Who" is whoever must decide. Recommendations are ours.

| # | Conflict | Recommendation | Who |
|---|---|---|---|
| **C1** | **What is a project?** Peter uses "project" for an internal account that pays for things, and calls it a level-2 team. The proposal and Dani mean a group of related tasks that can be shared between departments, with a task able to sit in several lists. The UI/UX direction (8 Dec) modelled a project as a sub-team and needs changing | A project is a **task list**, built as in the 28 Nov design: an owning department (required), tasks from any department through a link table, progress and span computed, a hidden flag that hides only the project. The department-level and cross-department "lists" the proposal describes fall out of that. The account stays a sub-team. Peter's word collides with ours, so ask him to keep "project" free in code and screens or name his side. A project that outgrows its owner is promoted by creating a department and moving its tasks | Peter (the word), Cupcake |
| **C2** | **Working groups.** The proposal and the UI/UX direction say they are teams. Peter's Workgroups section is a register that "does not wrap a Team", with its own membership, meetings and documents. Peter has named `workgroup` as an owner kind | Keep the register. Make `Workgroup` an owner kind so tasks and roles can hang on it. The proposal's status steps (Proposed, Active, Closed with an outcome) map to the register's lifecycle | Peter |
| **C3** | **The Coordinator's name.** Our docs say "Coordination Lead". The proposal text uses "Coordinator" and marks the name OPEN. Code and the UI/UX direction say Coordinator | Use Coordinator. The planned rename across seven cultures is not needed until the community decides | Community |
| **C4** | **Access.** The proposal says access comes from the task, and belonging to a department gives none. Humans ties Google groups, drives and many checks to membership. Our earlier decision was to keep membership for now. The UI/UX direction leaves it open | Stage it: membership-based access stays until Stage 6. Then sync reads holdings. The proposal's wording stands as the target. Needs a date, since the community voted for it | Peter, Cupcake |
| **C5** | **Filling a coordinator role.** The proposal fills it by endorsement (and interim appointment, and yearly re-affirmation). Peter's Roles allows only Admin and RolesAdmin to fill it, and a coordinator cannot add a co-coordinator | Build the endorsement path in Roles. Admin and RolesAdmin stay as the emergency route. Allow two or more holders of the coordinator role, since the proposal says ideally two per department | Peter |
| **C6** | **Where does selection live?** Endorsement serves roles and tasks. Roles and Tasks each own their holders | One small owner for candidacies and endorsements, asked by both, so the rules exist once. This is a new section. Alternative: build it in Roles and let Tasks call it | Peter |
| **C7** | **Fill modes.** Proposal: Open by default, Confirmed for critical and access tasks, Endorsed as a third way. Built: one needs-approval switch, off by default, with "approval is not about priority" | The switch becomes a three-way mode. Critical and requirement-bearing tasks are pre-set to Confirmed on the form, which a department can change. This keeps Peter's reasoning and the proposal's default | Cupcake |
| **C8** | **At risk.** The proposal flags both sides when dependency dates clash. Peter's design dropped the computed "at risk" flag | Bring it back as a computed flag on links, for tasks and milestones. It is voted | Peter |
| **C9** | **Proposed tasks.** The proposal has a department accept tasks proposed to it. Built bulk load needs `Tasks.Manage` on every team in the payload and creates tasks directly | Add a Proposed state. Anyone can propose, a department accepts or declines. It needs a new permission, so Peter's yes | Peter |
| **C10** | **Is the core "tasks" or "roles"?** The proposal says core tasks, and also that roles are re-affirmed yearly. The UI/UX direction says both ("six core tasks from a template" and "Coordinator is a role") | Roles, from a template. They are standing and re-affirmed. Tasks are one-offs. Both can carry permission keys | Cupcake |
| **C11** | **Lead.** Our decision: a flagged task in the project. The proposal: leads are chosen by the department, Confirmed or Endorsed. UI/UX assumed a role on a sub-team | Keep the flagged task. Once fill modes exist (Stage 2), the lead task can be Confirmed or Endorsed like any task, which is what the proposal asks. Its holder may add and remove tasks on that project, and that narrow rule moves onto task-granted permissions at Stage 6 | Cupcake |
| **C12** | **Roles in the menu.** UI/UX removes Roles from navigation and shows open roles on the Departments pages. Peter put `/Roles` and `/Tasks` in the main nav | Keep Peter's until Stage 5, then follow the regrouped nav. Needs his sign-off | Peter |
| **C13** | **Who owns milestones.** Calendar, or Tasks | Tasks: a milestone is a dated target tasks point to, with a status and department links, and it reuses dependencies. Calendar shows it | Peter, Cupcake |
| **C14** | **Permissions bridge.** Peter's 29 Nov design said nothing new in Permissions, for that move only. The UI/UX direction wants tasks as a source, a ceiling and department equivalents of `*Admin` | Needs his explicit approval before Stage 6. Not before | Peter |
| **C15** | **Request visibility.** Requests show only to a task's managers. The proposal has R&R see which requests are waiting, with no per-person reply record | A count of waiting requests per department for R&R, with no names and no timings | Peter |
| **C16** | **Milestone status.** The proposal has people mark Not started, In progress, Done and Overdue. We computed task states | Keep the first three stored, set by the reporter or Coordinator. Overdue is computed | Cupcake |

## Still open with the community

Taken from the proposal: the Coordinator's name and the deadline to confirm, endorsement thresholds and the endorser pool, how many days before a request is passed on, how long a silence triggers a check-in, how panels form, how a department decides when it is split, requests between departments, clusters (Dani's mapping), how departments are created and closed, and whether rule changes need Board approval. Paid setup and strike leads are revisited and out of this plan.

Also open for the WG's own design: whether endorsement notes are visible to anyone besides the candidate (the proposal says only the count is public), and how a department arranges its own page.

## Supersedes

| Replaced | By |
|---|---|
| Goal-state specs on `spec/tasks-teams-navigation` | The stages above |
| `tasks-mvp` first-version plan and overview | Peter's `2026-11-22-tasks-section-design.md`, now built |
| `2026-11-28-tasks-projects-design.md` | Kept as the basis for projects (C1, C11). To update: no stored contributors list (computed from the tasks' teams), and the lead task takes a fill mode once Stage 2 lands. The UI/UX direction §5.5 changes to match |
| Roles-in-Teams assumptions (standing roles and `Take part`) | The Roles section and Stage 1 |
