# Entity forms: one form per event for each barrio, department and art project

**Status:** draft for discussion, no code. **Date:** 2026-12-30.
**Section:** new, proposed name **Forms** (needs Peter's sign-off).

Replaces §5.1 and §5.3 of the communication spec (`spec/communication`, 2026-12-09) where they differ.
Code facts were checked against `main` on 2026-12-20. Lines marked **[OPEN]** are not decided.

## 1. The problem

Departments need the same facts every event from barrios, from art projects and from each other: power, sound, placement,
structures. Today a barrio question is a fixed field in Camps, so a new one is a code change. Departments' own needs and
art projects' needs are collected in spreadsheets and messages. Nobody can see who has answered, or that an
answer changed after someone planned around it.

**Goal:** each entity has one form per event. Departments put their own questions in it, the entity's own people keep it up to
date from the entity's page, and each department sees the answers it needs and controls late changes to them.

**Not this:** forms sent to individual people (Surveys), applications that are scored
(nobodies-collective/Humans#1329), or incident reports (Concerns draft).

## 2. The parts

| Term | Meaning |
|---|---|
| **Entity** | Who answers: a barrio, a department, later an art project. |
| **Block** | A group of questions written and managed by one department, for one event. |
| **Form** | Every block asked of an entity for one event, shown together. |
| **Record** | One entity's answers for one event. Living, not a one-time submission. |
| **Managing department** | Writes the block, reads its answers, decides late changes. Exactly one per block. |
| **Reader department** | Reads a block's answers without managing it. Any number. |
| **Form editor** | The department that makes one form make sense as a whole: sets its opening date, orders blocks and can hold one that causes a problem. Barrio Support for barrios, Creativity for art projects, Production for departments **[OPEN]**. |

**A block is written once and can be asked of several kinds of entity.** Power writes one Power block, asks it of barrios,
departments and art projects, then reads one table across all of them. A question can be limited to some kinds of
entity ("only barrios").

**Three responsibilities:**
- **The entity** makes sure its own form is answered: the barrio lead, the department's coordinator, the art project's lead.
- **The managing department** writes its block, follows who hasn't answered it, and checks in with them.
- **The form editor** makes sure the form reads well as a whole. It doesn't chase answers.

### Getting a block into a form

Blocks go ahead unless someone raises a problem. The editor has a veto, not an approval step.

**Each form opens once, as a whole.** The editor sets one opening date per form and event.

1. Before that date, departments add their blocks. The editor and every department with a block in the form can preview all of it.
2. The editor can reorder blocks, comment, or **hold** one with a reason: a duplicate, unclear, too long, a clashing deadline. They
   don't rewrite another department's questions.
3. On the date the form opens with every block that isn't on hold, and everyone who fills it in gets **one message**.

**After opening, changes and new blocks go live at once.** There is no waiting period and no new announcement; the editor is told and can
still hold a block. If a change needs a new answer, the block goes back to *In progress* and shows in things to do, and the usual deadline
reminders cover it.

A hold covers one form only, so a block can be live for barrios while Creativity holds it for art projects. It lasts until the editor lifts
it. While an open block is on hold, no one can fill it in or gets reminders, and answers are kept. A block nobody has placed goes at the
end.

```
Power block ──┬─ Barrio form ───── record: Barrio A, Barrio B …
              ├─ Department form ─ record: Cantina, Sound …
              └─ Art form ──────── record: each art project
```

## 3. Blocks and questions

**A block has:** title and introduction, managing department, reader departments, which kinds of entity it asks, which of
them (all, or chosen ones), optionally who looks after it (§5), a deadline, a change rule (§4), and whether it is sensitive.

**A question has:** a fixed key, text and help, a type, required or not, an optional condition ("only if you
answered yes to…"), and optional overrides of the block's deadline and change rule.

**Types:** short text, long text, yes/no, one choice, several choices, number with a unit (kW, m², people), size (length ×
width × height), date, file or link, **a person in Humans**, and information only. A person is picked, never typed as a name
and phone number, so contact details stay in one place.

**Tables,** for the same numbers across several things. Two kinds:
- **Fixed rows,** set by the department. Power asks for peak and total use per category: AC, refrigeration, sound, light,
  cooking. Every entity gets the same rows, and totals are added up.
- **Own rows,** added by whoever answers. One row per structure, each with a name, size and power need; one barrio has two, another
  has seven. **[OPEN]** Needed in the first version?

**Changing questions after the form opens:**
- Rewording is always allowed. The key and type never change.
- A new required question puts the block back to *In progress* for everyone.
- Removing a question hides it and keeps the answers.
- An option that has been chosen can be retired for new answers, not deleted.

All text is written in one language and translated to the supported cultures, as Surveys does.

## 4. Life of a record

Each block in a record has its own state, because blocks have different deadlines:

| State | Meaning |
|---|---|
| **Not started** | No answers, or only answers carried over and not yet confirmed. |
| **In progress** | Saved as people type. The department sees it marked as unfinished. |
| **Done** | Someone marked the block done; all required questions are answered. |
| **Change waiting** | A late change is waiting for the department. |
| **Overdue** | Deadline passed and the block isn't done. |

**Change rules:**

| | Before the deadline | After the deadline |
|---|---|---|
| **Normal** (default) | Saves at once; the department is notified | Becomes a change request |
| **Always approve** | First answer saves; every change to a done block is a request | Change request |
| **Locked** | Saves at once; the department is notified | Not possible in Humans |

**Change requests:**
- The approved answer stands until the department decides. Everyone who sees it also sees that a change is waiting.
- A request can hold several questions of one block, with a reason. The department approves or declines each one, and gives a
  reason when declining.
- The person asking can withdraw it. A newer request for the same question replaces the older one.
- Approval tells the person who asked and every reader department.
- An overdue block that was never done can still be filled in for the first time: it saves and is marked late, unless the rule is *Locked*.

**Exceptions.** The managing department can extend the deadline for one entity. It can also correct an answer itself; the
entity is told and the history shows who did it.

**History.** Every change to a done block keeps the old value, new value, who and when. Visible to everyone who can
see the block.

**Next event.** Each department copies its own block; the editor sets the opening date and starts from the last order. Records start from last
event's answers, marked *carried over*. Each block has to be looked at and marked done again. A question can be set
not to carry over. Entities with no earlier record start empty.

**Not taking part.** An entity that isn't coming has no overdue blocks (nobodies-collective/Humans#1331 for barrios).

## 5. Who can do what

| Who | Fill in | See answers | Decide changes | Write questions | Follow up |
|---|---|---|---|---|---|
| Barrio lead, department coordinator, art project lead | Every block of their entity | Every block of their entity | | | |
| Someone the coordinator gave the permission (departments) | Every block of their entity | Every block of their entity | | | |
| Other people in the entity | | Every non-sensitive block of their entity | | | |
| Managing department | Corrections only | Its block, all entities | Its block | Its block | Its block |
| Person looking after a block | Corrections only | That block, all entities | That block | | That block |
| Reader department | | Blocks it reads, all entities | | | |
| Holder of the barrio role named on a block | That block | Every non-sensitive block of their barrio, and that block | | | |
| Form editor | | Which blocks are done, not the answers | | | |
| Everyone else | | | | | |

The form editor sets the opening date, and orders and holds blocks in its own form. To read answers it has to be a reader of the block.

- **Nothing is public.** An answer never shows on a public page. A question's answer going public would be a separate decision.
- **Being in a department isn't enough.** "Managing department" means its coordinator, or someone whose role there carries the
  permission.
- **Sensitive blocks** are seen only by the managing department, named readers and the people who can fill it in.
- A coordinator sees every block of their own department's record, and only their own department's blocks across other entities.
- Admin can do everything; Board can read non-sensitive blocks. **[OPEN]**

### How it uses permissions

New permissions, given through roles as today:

| Key | On | Allows |
|---|---|---|
| `Forms.Fill` | the entity | Fill in every block of its record |
| `Forms.Ask` | a department | Write its blocks and questions |
| `Forms.Read` | a department | Read answers to blocks it manages or reads |
| `Forms.Edit` | a department | Set the opening date, order and hold blocks in the forms that department edits |
| `Forms.Follow` | a department | Follow up on its blocks: see who hasn't answered, remind them, decide changes, correct, extend deadlines |

A department's coordinator holds all of these automatically, as with every permission today.

**Delegating in a department** works as it does today: the coordinator puts `Forms.Fill`, `Forms.Follow` or `Forms.Edit` on a role.
Which department edits which form is a setting an Admin changes.

**Delegating one block.** Permission keys are fixed in code, so there can't be one per block. Instead, a block can name who looks
after it: a role in the managing department. That role follows up on that block only.

**In a barrio, a block can name one barrio role** that fills it in, chosen by the managing department: Power's block names Power contact.
- Camps Admins define these roles once for all barrios (`/Camps/Admin/Roles`), and leads already assign people to them. Nobody sets up
  anything extra.
- The lead can always fill in every block. If the role is empty or no role is named, it is the lead's job.
- Roles are held per event, so last event's Power contact can't edit this event's answers.
- The block points at the role by id, so renaming the role changes nothing. If the role is deactivated, the lead takes over.
- Leads can't delegate a block any other way.

**Tasks later.** "Fill in our power needs" or "Follow up on the Power block" could be a task that carries the permission for that
block and, for filling in, completes when the block is done. That needs a link from a task to a block, and tasks that carry permissions; both
need Peter's approval. Not needed for the first version.

## 6. Where people see it

There is no separate forms area to learn. The final layout waits for the UI/UX direction (`spec/ui-ux-direction`); these
are the pieces it has to place:

- **On the entity's page:** a card "Information for <event>" with blocks done, the next deadline and anything waiting. It opens
  the record as a page under that entity.
- **On a department's page**, two separate things: *Our information* (its own record) and *What we ask* (its blocks, the
  answers as a table with one row per entity, changes to review, who to follow up with).
- **For a form editor:** the opening date, blocks still missing or on hold, the order, a preview, and how far each entity is.
- **Following up:** the department's list of who hasn't answered its block, with a reminder button and the last reminder sent.
- **Things to do** on Home: blocks you can fill in with a deadline close, and changes waiting for you.

Answers can be filtered and exported by whoever may read them. The download is audited.

## 7. Notifications

| When | Who | How |
|---|---|---|
| Block added or changed after opening | Form editor | One daily summary |
| Block held, commented on or released | Managing department | At once |
| Form opens | People who can fill it in | One message for the whole form |
| Deadline in 14 and 3 days, block not done | People who can fill in the block | Once each |
| Change to a done block before the deadline | Managing and reader departments | One daily summary |
| Change request | Whoever follows up on the block | At once |
| Decision on a request | Person who asked; readers if approved | At once |

When a block names a barrio role, its holder gets these messages; the lead gets
them if the role is empty, and the last reminder either way.

## 8. Fit with the code

**A new section, not an extension of Surveys.** Surveys ties an answer to a person or to nobody, accepts it once, and is
built around anonymity. Here answers belong to an entity, are named, and keep changing. Only the question-editing ideas
carry over. Surveys stays as it is.

- **Owns:** blocks, questions, records, answers, change requests, history. Records are keyed by entity kind, entity
  id and Settings event id, never by year.
- **Entities come from their sections.** Camps, Teams and later Art tell Forms, through a contract, which entities take
  part in an event, who leads them, and who holds a given barrio role. Camps' contract gives role names only
  today; it needs to give ids. Forms never reads their tables.
- **Cards go through page slots.** The barrio page has a general one (`ICampPart`). Teams needs a new one, like the one Tasks uses.
- **Deleting an entity** removes its records. Camps already announces this (`ICampDeletionListener`).
- **Other sections read answers by key** through a read contract (City Planning, a Power section, Store). They never write to
  Forms, and Forms never writes to them. A question that software reads can't be removed without that section's agreement.
- **Audit:** opening a form, holding and releasing a block, reminders, decisions, corrections, extensions, exports, and changes to who can read a block.
- **GDPR:** export covers the changes and requests a person made and answers that name them. Erasure removes the person from
  those and keeps the entity's answer. Free text and files can hold personal data: sensitive blocks are cleared a set time after the
  event **[OPEN: how long]**. Health data must not be asked here.
- **Cultures:** the pages people fill in are translated to all seven. Admin-only pages are exempt.
- **Demo data:** a barrio and a department with blocks in each state.

**Camps' existing questions.** Sound zone, power grid, space and the rest stay in Camps for now, and Forms must not ask them
again. Moving them is a later step, one question at a time, together with City Planning, which reads them.
Camps also keeps approving registrations: a finished record doesn't admit a barrio, and an unfinished one doesn't reject it.

## 9. Building it in steps

1. **Departments.** Blocks, questions and fixed-row tables, ordering and holding, filling in, deadlines, states, history, answer table, export and following up.
   Change after the deadline: only by the managing department.
2. **Late changes and messages.** Change requests, decisions, reminders, daily summary.
3. **Barrios.** Camps as an entity source, filled in by leads and by the barrio role named on a block.
4. **Next event.** Copying blocks and carrying answers over.
5. **Answers for software.** The read contract, with the first section that needs it.
6. **Art projects,** once an Art section exists. That is the point where applications could move into Humans.

Departments go first because they already exist in the permission system and have no older copy of these questions.

## 10. Open questions

**For Cupcake and the departments**
1. Real question lists from two or three departments (Power, City Planning, Sound). Cupcake is looking for them.
2. Are tables with own rows (§3) needed from the start?
3. Who edits the form for departments? Proposed: Production.
4. Do sub-teams have their own record, or does the department answer for them? Proposed: the department answers.
5. Can a new barrio fill in the blocks while its registration is waiting for approval? Proposed: yes.

**For Peter**
1. A new Forms section, and its public contracts: the entity source, the read contract, the Teams page slot.
2. The five permission keys.
3. How this fits with a Power section (nobodies-collective/Humans#1328): Forms asks, Power plans, Store bills?
4. Can the Board and system admins see sensitive blocks?
