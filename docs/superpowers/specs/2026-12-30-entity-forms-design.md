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
| **Form** | The ordered blocks asked of one kind of entity for one event. |
| **Record** | One entity's answers for one event. Living, not a one-time submission. |
| **Managing department** | Writes the block, reads its answers, decides late changes. Exactly one per block. |
| **Reader department** | Reads a block's answers without managing it. Any number. |
| **Form owner** | The department that runs one form: chooses and orders blocks, opens it, follows who has answered. Barrio Support for barrios, Creativity for art, **[OPEN]** for departments. |

**A block is written once and can sit in several forms.** Power writes one Power block and places it in the barrio,
department and art forms, then reads one table across all of them. A question can be limited to some kinds of
entity ("only barrios").

```
Power block ──┬─ Barrio form ───── record: Barrio A, Barrio B …
              ├─ Department form ─ record: Cantina, Sound …
              └─ Art form ──────── record: each art project
```

## 3. Blocks and questions

**A block has:** title and introduction, managing department, reader departments, which forms it is in, which entities it
applies to (all, or chosen ones), who may fill it in (§5), a deadline, a change rule (§4), and whether it is sensitive.

**A question has:** a fixed key, text and help, a type, required or not, an optional condition ("only if you
answered yes to…"), and optional overrides of the block's deadline and change rule.

**Types:** short text, long text, yes/no, one choice, several choices, number with a unit (kW, m², people), size (length ×
width × height), date, file or link, **a person in Humans**, and information only. A person is picked, never typed as a name
and phone number, so contact details stay in one place.

**Lists.** An entity may need several of something: three structures, each with a size and a power need. A **list** question
holds rows with the same few columns. **[OPEN]** Needed in the first version? Power (nobodies-collective/Humans#1328) and
department placement probably need it.

**Changing questions after the form opens:**
- Rewording is always allowed. The key and type never change.
- A new required question puts the block back to *In progress* for everyone, and they are told.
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

**Next event.** The form owner copies the form; each department confirms its block. Records start from last
event's answers, marked *carried over*. Each block has to be looked at and marked done again. A question can be set
not to carry over. Entities with no earlier record start empty.

**Not taking part.** An entity that isn't coming has no overdue blocks (nobodies-collective/Humans#1331 for barrios).

## 5. Who can do what

| Who | Fill in | See answers | Decide changes | Write questions | Run the form |
|---|---|---|---|---|---|
| Barrio lead, department coordinator, art project lead | Every block of their entity | Every block of their entity | | | |
| Holder of a role named on the block | That block, for their entity | That block | | | |
| Other people in the entity | | Non-sensitive blocks **[OPEN]** | | | |
| Managing department | Corrections only | Its block, all entities | Its block | Its block | |
| Reader department | | Blocks it reads, all entities | | | |
| Form owner | | Every non-sensitive block of its form | | | Its form |
| Everyone else | | | | | |

- **Nothing is public.** An answer never shows on a public page. A question's answer going public would be a separate decision.
- **Being in a department isn't enough.** "Managing department" means its coordinator, or someone whose role there carries the
  permission.
- **Sensitive blocks** are seen only by the managing department, named readers, the entity's lead and the role that fills it in.
- A coordinator sees every block of their own department's record, and only their own department's blocks across other entities.
- Admin can do everything; Board can read non-sensitive blocks. **[OPEN]**

### How it uses permissions

New permissions, given through roles as today:

| Key | On | Allows |
|---|---|---|
| `Forms.Fill` | the entity | Fill in every block of its record |
| `Forms.Ask` | a department | Write its blocks and questions |
| `Forms.Read` | a department | Read answers to blocks it manages or reads |
| `Forms.Decide` | a department | Approve, decline, correct, extend deadlines |
| `Forms.Run` | a department | Run the forms it owns |

A department's coordinator holds all of these automatically, as with every permission today.

**Barrio roles are automatic.** Camps Admins define barrio roles once for all barrios (`/Camps/Admin/Roles`), so a block can say
"filled in by: Power contact" and it works in every barrio with no setup by the lead. This is a setting on the
block, not a permission key, because keys are fixed in code and can't be made per block. Barrio roles are held per event, so
last event's Power contact can't edit this event's record.

**Department roles are not shared between departments**, so a block can't name one for all of them yet. Until the planned
standard roles exist, a coordinator fills it in or gives someone `Forms.Fill`.

**Tasks later.** A coordinator could hand out "Fill in our power needs" as a task that lets its holder fill in that
block and completes when the block is done. That needs a link from a task to a block, and tasks that carry permissions; both need
Peter's approval. Not needed for the first version.

## 6. Where people see it

There is no separate forms area to learn. The final layout waits for the UI/UX direction (`spec/ui-ux-direction`); these
are the pieces it has to place:

- **On the entity's page:** a card "Information for <event>" with blocks done, the next deadline and anything waiting. It opens
  the record as a page under that entity.
- **On a department's page**, two separate things: *Our information* (its own record) and *What we ask* (its blocks, the
  answers as a table with one row per entity, changes to review, who hasn't answered).
- **For a form owner:** a grid of entities by blocks showing state, with reminders.
- **Things to do** on Home: blocks you can fill in with a deadline close, and changes waiting for you.

Answers can be filtered and exported by whoever may read them. The download is audited.

## 7. Notifications

| When | Who | How |
|---|---|---|
| Form opens, or a required question is added | People who can fill in the block | Once |
| Deadline in 14 and 3 days, block not done | People who can fill in the block | Once each |
| Change to a done block before the deadline | Managing and reader departments | One daily summary |
| Change request | Managing department | At once |
| Decision on a request | Person who asked; readers if approved | At once |

If a named role is empty in a barrio, its messages go to the lead.

## 8. Fit with the code

**A new section, not an extension of Surveys.** Surveys ties an answer to a person or to nobody, accepts it once, and is
built around anonymity. Here answers belong to an entity, are named, and keep changing. Only the question-editing ideas
carry over. Surveys stays as it is.

- **Owns:** forms, blocks, questions, records, answers, change requests, history. Records are keyed by entity kind, entity
  id and Settings event id, never by year.
- **Entities come from their sections.** Camps, Teams and later Art tell Forms, through a contract, which entities take
  part in an event, who leads them, and who holds a named role. Forms never reads their tables.
- **Cards go through page slots.** The barrio page has a general one (`ICampPart`). Teams needs a new one, like the one Tasks uses.
- **Deleting an entity** removes its records. Camps already announces this (`ICampDeletionListener`).
- **Other sections read answers by key** through a read contract (City Planning, a Power section, Store). They never write to
  Forms, and Forms never writes to them. A question that software reads can't be removed without that section's agreement.
- **Audit:** opening a form, decisions, corrections, extensions, exports, and changes to who can read a block.
- **GDPR:** export covers the changes and requests a person made and answers that name them. Erasure removes the person from
  those and keeps the entity's answer. Free text and files can hold personal data: sensitive blocks are cleared a set time after the
  event **[OPEN: how long]**. Health data must not be asked here.
- **Cultures:** the pages people fill in are translated to all seven. Admin-only pages are exempt.
- **Demo data:** a barrio and a department with blocks in each state.

**Camps' existing questions.** Sound zone, power grid, space and the rest stay in Camps for now, and Forms must not ask them
again. Moving them is a later step, one question at a time, together with City Planning, which reads them.
Camps also keeps approving registrations: a finished record doesn't admit a barrio, and an unfinished one doesn't reject it.

## 9. Building it in steps

1. **Departments.** Blocks, questions, one form for departments, filling in, deadlines, states, history, answer table and export.
   Change after the deadline: only by the managing department.
2. **Late changes and messages.** Change requests, decisions, reminders, daily summary.
3. **Barrios.** Camps as an entity source, blocks filled in by barrio roles, form owner's grid.
4. **Next event.** Copying forms and carrying answers over.
5. **Answers for software.** The read contract, with the first section that needs it.
6. **Art projects,** once an Art section exists. That is the point where applications could move into Humans.

Departments go first because they already exist in the permission system and have no older copy of these questions.

## 10. Open questions

**For Cupcake and the departments**
1. Who runs the department form: which department decides what is in it and chases answers?
2. Which departments go first, and what do they ask today? Two or three real question lists (Power, City Planning,
   Sound) would test this design better than anything else.
3. Are lists (§3) needed from the start?
4. Do sub-teams have their own record, or does the department answer for them? Proposed: the department answers.
5. Can everyone in a barrio or department see its answers, or only those who can fill them in?
6. Can a new barrio fill in the blocks while its registration is waiting for approval? Proposed: yes.

**For Peter**
1. A new Forms section, and its public contracts: the entity source, the read contract, the Teams page slot.
2. Five permission keys, or fewer?
3. How this fits with a Power section (nobodies-collective/Humans#1328): Forms asks, Power plans, Store bills?
4. Can the Board and system admins see sensitive blocks?
