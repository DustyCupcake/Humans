# Humans communication — messages, bundled sends, and forms

**Status:** draft for discussion · **Date:** 2026-12-09 · **Type:** spec only, no code

This spec describes the *machinery* for how Humans talks to people and how people talk back. It deliberately
leaves open which use cases are worth building first; each use case in §10 is an example the machinery should
make cheap, not a commitment.

It grew out of the UI/UX direction spec (`spec/ui-ux-direction`, §7c "one button, one compose screen"). That
spec owns *where* messaging appears in the interface. This one owns what happens behind the button, and adds
what §7c does not cover: sends whose content is assembled from several departments, forms, and how participant
reports reach the people who handle them.

**Wording.** *Department* where the code says Team; *volunteers* or *people*, not "member". *Ask* means one
department asking something of another; Tasks already uses "request" for a claim waiting for approval, so the
word is not reused.

---

## 1. Why now

Needs expressed by several departments:

1. **Personalised volunteer messages.** Comms and Volunteer Coordination want one message to volunteers where
   parts change by the shift or department each person was with, and where departments supply their part.
2. **Messages to people holding barrio roles.** Google groups (`barrios-{year}-{role}@`, department shift lists)
   carry this today and get abused: reply-all, unsubscribe links, no control over who may write.
3. **Registration information to the right people.** A barrio or art application whose sound questions go to
   one department and placement needs to another, repeating every year. Departments also need to give their own
   placement needs each year.
4. **Questions between departments.** A department needs a structured answer from another.
5. **Participant reports.** A person reports something (a sound incident) and it must reach whoever handles it,
   without sending everyone through Malfare or a spreadsheet that gets shared around.

## 2. Where Humans stands (audited against code, 2026-12-09)

| Area | Today |
|---|---|
| Composer | One shared `_EmailComposer` partial, used by four separate send pages: personal relay (Email), send-as-department (Teams), contact a barrio's leads (Camps), coordinator messages to a rota or department (Shifts). Each has its own page, audience logic and audit. |
| Per-recipient content | Shifts lists each recipient's own shifts (optional checkbox). Campaigns substitutes `{{Name}}` and `{{Code}}`, for code distribution only. |
| Sender identity | Always From: Humans. "Sending as a department" only sets Reply-To to its group address. One email per recipient, so no reply-all. |
| Audiences | Computed inside each sender. Barrio role audiences exist only as Google groups, resolved by `CampRoleService` (with the barrio-lead stand-in when a role is unfilled). |
| Opt-out | `MessageCategory`: System and CampaignCodes are always on; VolunteerUpdates and TeamUpdates default on and can be turned off. |
| Surveys | Typed, branching, six cultures, three anonymity tiers; audiences Team, AllActiveMembers, TicketHolders, ShiftParticipants, LoggedInSince, Asociados; public slug; Board/Admin approval to open. One answer pool per survey, answers tied to a person, never to a barrio or project. Workgroups can link a survey. |
| Barrio registration | Not a form. `CampSeason` has fixed typed fields (`SoundZone`, `ElectricalGrid`, `SpaceRequirement`, kids, performance…) that City Planning reads through `ICampService` and `/api/camps/{year}/placement`. A new question is a code change. |
| Placement | City Planning places barrio polygons and containers. A generic map-feature model was declined (nobodies-collective/Humans#521). |
| Art | No section. Creativity grants run through Preapprovals; art applications and placement live outside Humans. |
| Tasks | Built (`Humans.Tasks`): team-owned tasks with slots, claims and approval requests, due dates, dependencies, timeline, bulk load. No field links a task to a form or message block, and holding a task grants no access yet; `Tasks.Manage` is the only key. |
| Issues | Routes to the roles of a declared section queue, with a reporter↔handler thread. Scoped to bugs, features, questions. |
| Concerns | A draft only (`spec/tasks-teams-navigation`, 2026-10-19). Not on main. |

## 3. Principles

- **Humans sends; nobody reply-alls.** Mail is one email per recipient from Humans with a Reply-To naming the
  accountable sender. Google groups are not a delivery channel for anything operational.
- **Who may send to whom is explicit and owned.** Reach is granted by the department that owns an audience,
  never implied by holding a role.
- **Every send is visible.** Sender, identity, audience, count, queue decisions and edits are audited.
- **Machinery first.** Audiences, identities, blocks, delivery modes and routing are generic; use cases are
  configuration on top.
- **One engine for questions; different things happen after submit.** See §5.
- **Sections keep their data.** The pipeline asks sections for audiences through contracts and writes nothing
  into their tables (§9).

---

## 4. Messaging machinery

### 4.1 The parts of a send

A **Message** is one send. It has:

| Part | Meaning |
|---|---|
| **Identity (From)** | Who the recipient sees as accountable: "You", or a department or role you may speak for. Sets Reply-To and the signature line. Specified in UI/UX §7c. |
| **Audience (To)** | A set of people, resolved at send time from one or more audience sources (§4.2). |
| **Content** | A frame plus ordered blocks (§4.4), rendered per recipient. |
| **Delivery mode** | *Send now* or *Submit for bundling* (§4.5). |
| **Category** | Decides opt-out and footer (§4.6). |

Every entry point in the UI (a profile, a department, a rota, a role's holders, a bulk-select bar) opens the
same compose screen with identity and audience pre-filled. The screen adds the delivery mode when the chosen
audience requires it.

### 4.2 Audiences

An **audience source** is contributed by the section that owns the underlying facts, as a read contract
returning people (DTOs), never entities. Examples:

| Source | Owner | Resolves to |
|---|---|---|
| People on a rota / department / shift | Shifts | Volunteers with a Pending or Confirmed signup (existing filter rules) |
| Holders of a role in a department | Roles | People holding that role |
| Holders of a barrio role, for a year | Camps | Assignees of the role in barrios of that year, with the existing barrio-lead stand-in when the role is unfilled |
| Holders of a task | Tasks | People confirmed on a task |
| Ticket holders | Tickets | Ticket holders |
| A person | Users | One human |

Rules:

- An audience resolves at send (or, for bundles, at bundle time), never from a stored copy. Tombstoned or merged
  accounts resolve to the surviving human, once.
- The compose screen shows reach before sending: how many people, and how many will not receive it and why.
- Audience sources are combinable (union, and "minus") within what the sender is allowed to reach.
- The same sources answer "who may respond" and "who may read" for forms (§5).

### 4.3 Who may send: two grants

Today only *identity* is modelled. Operational audiences need a second grant.

- **Send-as grant:** which identities a person may speak for (a coordinator holds their department's; a role or
  task can carry it). Already in UI/UX §7c and §8.
- **Reach grant:** which audiences an identity may address, and in which delivery mode.

**Barrio roles are the first case, and Barrio Support owns it.** Barrio Support already defines barrio role
definitions (e.g. LNT lead, power contact). Defining a role would also define its **senders**: a list of
identities (departments or roles), each marked *direct* or *via Barrio Support*. LNT is *direct* to the LNT
lead role; every other department that needs to reach barrio leads is *via Barrio Support*. No grant means no
reach, and the compose screen doesn't offer the audience.

Where it is stored is open (§11): Camps owns role definitions, so either the grants are a field on the role
definition, or the messaging section owns grant rows keyed by audience and the role-definition page shows a
card contributed by it. The second keeps Camps free of messaging concepts.

Other audience owners get the same capability for their own audiences: any department that owns an audience
can say who may reach it.

### 4.4 Content: frame, blocks and merge fields

A message body is a **frame** (Markdown) plus ordered **blocks**.

- **Merge fields:** recipient's name, their shifts, their department(s), their barrio, their role. Shifts'
  "include my shifts" is the first merge field; the machinery generalises it.
- **Block:** a piece of content with
  - a **visibility rule** over the recipient (everyone; has a shift in department X; has a shift of type Y; is
    in barrio Z; holds role R);
  - an **author**: the sender, or someone else asked to write it;
  - a **state**: empty, drafted, approved.
- At send, each recipient gets the frame plus the blocks whose rule they match, in frame order. A person with
  shifts in three departments gets three blocks.
- **Unfilled blocks** are configured per block: *skip silently*, *use default text*, or *hold the send*.
- Preview shows the message as a chosen sample recipient, and lists which blocks reached how many people.

**Where block content comes from** is intentionally open. Three shapes, mixable in one message:

1. **Sender-written:** the sender writes every block (e.g. a department messaging its own shifters, one block
   per shift type). No one else is involved.
2. **Contributed by asking:** the sender asks named departments to write their block. **The ask is a task** on
   the department, using Tasks as it is today (slot, due date, timeline, the manager's things to do). The one
   new piece is a link from the task to the block, so the task completes when the block is submitted. Until that
   link exists, the task description carries the link and a person marks it done.
3. **Standing blocks:** a department keeps a block current ("Cantina arrival instructions") that any message
   can include; changing it changes future sends.

Who approves the final result for a contributed message is the message's owner (e.g. Comms).

### 4.5 Delivery modes and the bundle queue

- **Send now:** queue one email per recipient immediately. Large sends ask for confirmation once ("Send to 180
  people").
- **Submit for bundling:** the message goes to the **queue owned by the audience's owner** (Barrio Support for
  barrio leads). Nothing is sent to recipients yet.

The queue works like this:

- Each submission records sender, identity, audience, content, and a note to the queue owner.
- On a schedule the owner sets (e.g. daily, or weekly in the run-up), the queue **bundles pending items into one
  email per recipient** listing only the items addressed to them, each attributed to its identity with that
  identity's Reply-To contact.
- **Automatic with approval and edit power:** the owner can approve, edit, hold, reject (with a reason back to
  the sender) or send early. A bundle goes out on schedule; whether unreviewed items auto-approve after a
  timeout is a setting per queue (§11).
- The sender sees the item's state: waiting, approved, edited, held, bundled and sent, rejected.
- Bundles are a delivery mode, not a different content model: a bundled item is an ordinary Message that was
  held back.

### 4.6 Category, opt-out and safety

- **Role-addressed operational mail is non-opt-out.** Barrio roles are critical to a safe and legal event; a
  person who does not want the messages should not hold the role. A new always-on category (name open, e.g.
  *Role operations*) carries it: no unsubscribe footer, no preference toggle.
- Because it cannot be opted out of, **sending is the control**: reach grants (§4.3), the bundle queue,
  per-sender and per-audience **rate limits**, and big-send confirmation.
- Opt-outable audiences (volunteer updates) keep today's category rules and unsubscribe footer.
- **Audit:** every send, queue submission, approval, edit, hold and bundle writes an audit entry (sender,
  identity, audience key, recipient count, subject; never the body).
- **GDPR:** drafts, queued items and edits hold personal data (recipient resolution, free text). They need an
  export contributor and a deletion path, and drafts and queue items expire.
- **Google groups:** Humans messages replace the role groups and shift lists as the operational channel. The
  groups' fate (retire, or keep announce-only) is decided later, once the replacement works (§11).

---

## 5. Forms and what happens after submit

Surveys is a strong engine for one author collecting answers into one pool. The needs in §1 (3–5) differ from
that in what happens *after* someone submits. There are three result shapes, and one question engine under them.

### 5.1 One question engine

The engine is what Surveys already has (typed questions, translation, branching, anonymity tiers, answers) plus:

- **Blocks with an author department and any number of reader departments.** The author writes and maintains
  the block. Readers see only the answers to blocks they read. A question such as sound zone is authored by
  Sound and read by Sound and City Planning.
- **An optional subject.** A submission can belong to a person (as Surveys does) or to a subject such as a
  barrio-year, an art project or a department-year.
- **Typed answers read by key.** A question has a stable machine key and, for choices, stable option values. A
  section that needs the answer in software reads it by key through a read contract and a change notification;
  it never receives the table, and the engine never writes into another section's tables.
- **A question is a promise once a section reads it.** Its author may reword it, but changing its key or option
  values needs agreement with its readers. Only the author department changes or removes a shared question.
- **Departments add their own questions** to a form they are a reader of, under a permission such as
  "author blocks for this department", and the form's owner publishes the combined form.
- **Asking people to answer** (invitations, reminders, who has not answered) uses the messaging pipeline (§4)
  and Tasks.

Surveys becomes the aggregate use of this engine. What remains of Surveys after assembly votes moved to
Governance (the `IsAsociadoVote` flag) is to be confirmed before deciding its fate. Approval to open moves to a
capability rather than Board/Admin only (already proposed in the tasks spec).

### 5.2 Three things that happen after submit

| Shape | What it is | Where it lives |
|---|---|---|
| **Aggregate** | Many people answer; the author analyses the pool. | Surveys, on the engine. |
| **Subject record** | One living answer set per subject per year: editable until a deadline, prefilled from last year, read by several departments, some answers read by software. | With the subject's owner: Camps for barrio registration, the art section for art projects, the owning department for a department's yearly needs. It embeds department-authored blocks and keeps its own typed core fields. |
| **Case** | A submission opens something with an owner, status, conversation, sensitivity and retention. | Concerns (§6). The engine supplies only the intake form. |

### 5.3 Subject records: registration and yearly needs

- **Barrio registration.** Camps keeps its approval flow and its typed core fields for now. The sound, power,
  placement and other department questions become blocks owned by those departments on the barrio form. Camps'
  current eight typed fields are not migrated by this spec; moving them into the engine is a separate decision
  (§11), and until then two homes exist.
- **Art projects.** A new section like the barrios one: art projects per year with leads, a season record and a
  registration form on the same engine. This gives sound, power and placement answers the same path as barrios,
  and lets Creativity manage applications and placement inside Humans.
- **Departments' yearly needs.** Each department gets a yearly form of its own (placement needs, power, water,
  structures…), a subject record keyed to the department and the year. The same blocks route to the departments
  that read them, so a department states a need once and City Planning and Power read it.
- **Placement.** Placing art and department installations in Humans, as barrios and containers are placed
  today, would reopen the declined generic map-feature model (nobodies-collective/Humans#521). Whether placement
  stays typed per kind (barrio, container, art, department) or becomes a shared model is a City Planning
  decision to make with Peter; this spec only notes that the forms feed it.
- **Prefill and repeat.** Next year's form starts from last year's answers and asks what changed; a form is
  opened for a year and closed at a deadline. Who has not answered is visible to its owner.

### 5.4 Asks between departments

A structured ask from one department to another is **a task on the receiving department with a linked form**:
the task's slot holder answers on the department's behalf, the form is the answer, and the task completes when
it is submitted. It needs the same new task-to-item link as contributed message blocks (§4.4). It is not a
message, because messages here are one-way and Humans has no inbox.

---

## 6. Participant reports: extend Concerns

The draft Concerns design already has the right case shape: a category routes to a **handling task**, with
private or public visibility, recusal, a case log and a documentation checklist, and it rejects Surveys and
Issues as the engine for case handling. It is built around concerns about people in roles, tasks and teams.

Proposal: **extend Concerns rather than build a third thing.**

- Add a **subject kind** for situations (a place, a barrio, an incident), beside task, team and person in a role.
- A **category carries an intake form** from the engine (§5.1): a sound incident category asks its own questions
  and routes to the sound handling task; a consent incident keeps its own, more sensitive pathway.
- **Routing is a handling task**, as Concerns already specifies, and Tasks is built.
- **Anonymous reporters.** The draft leaves anonymous reporting open; reports need it. An anonymous reporter
  cannot be followed up with, so a reply-token (the reporter keeps a link to the thread and Humans never learns
  who they are) is the option to consider.
- Panels and decisions that remove someone from a role stay as designed and are simply not used by situation
  reports.
- Visibility: a report about a situation is private to its handlers by default; reporter identity is visible
  only to handlers.

This needs the Concerns draft updated and moved onto main; what has changed since 2026-10-19 is to be added by
its author. Issues stays for product bugs, features and questions.

---

## 7. How the pieces share machinery

| Shared piece | In messages | In forms and reports |
|---|---|---|
| Audience sources (§4.2) | Who receives | Who may respond, who may read |
| Block with author and visibility rule | A department's part of a message | A department's questions, and who reads their answers |
| Ask someone to contribute | A task to write a block | A task to fill in a form |
| Anonymity and sensitivity | Not needed | Reports |
| Notifications | Ask, approval, queue events | New answer for a reader |

This is a reason to design the block and audience pieces once, not a decision to build one module.

## 8. Relationship to UI/UX §7c

Unchanged: one Message button wherever messaging makes sense; one compose screen with To, From and Message;
big sends ask once; opt-outs, audit and rate limits live in the one flow.

This spec adds to §7c:

- **A delivery mode** on the compose screen (*Send now* / *Submit to <department>*), shown only when the
  chosen audience requires bundling.
- **Reach, next to send-as,** as a permission kind; the To field offers only audiences the identity may reach.
- **The reserved personalisation space becomes blocks and merge fields** (§4.4), not a free hole.
- **A "Contribute" view** for people asked to write a block, and a queue page for audience owners.
- UI/UX §7c would shrink to the entry points and layout, pointing here for behaviour.

## 9. Fit with the architecture rules

- Messaging needs its own tables (messages, blocks, queue items, grants), so it is a **section**, not an
  orchestrator. Email stays transport only; crosscuts never call sections, so audience resolution is done by the
  messaging section through section contracts.
- Audience sources, the identity and reach seams, the question engine's read contract and the task-to-item link
  are **new public surface** and need Peter's sign-off, with the existing options considered and rejected
  (Shifts' composer, Teams' send-as, Camps' contact, Surveys) as the first adopters, not parallel copies.
- The engine is a section that absorbs Surveys' data over time. Subject records stay with their subject's
  section, which holds a reference to the submission, not a copy of the answers.
- Avoid the word *campaign* (Campaigns is code distribution). Campaign waves could later be one client of the
  messaging pipeline.
- Existing senders migrate to the shared pipeline one at a time; the old pages keep working until each is moved.

## 10. Example use cases (to evaluate, not committed)

1. Comms sends an event-week reminder to all confirmed volunteers; each department adds a block for its own
   shifters (contributed through a task).
2. A department messages its own shifters with a block per shift type (sender-written).
3. LNT messages the LNT lead of every barrio (direct).
4. Any department with news for barrio leads submits it; Barrio Support's daily bundle carries it
   (via Barrio Support).
5. A post-event thank-you to everyone who worked, with their shifts omitted.
6. A barrio registration where sound questions go to Sound and City Planning, placement to City Planning, and
   power to Power.
7. An art project registration on the same path, with Creativity managing applications and placement.
8. Each department fills a yearly needs form; City Planning and Power read the placement and power answers.
9. Sound asks Creativity a structured question; it arrives as a task with a form.
10. A participant sound report reaches whoever handles sound, without opening the sensitive consent pathway.

## 11. Open questions

**Messaging**
- Where do reach grants live: on the barrio role definition (Camps) or as rows in the messaging section with a
  contributed card on the role page?
- Queue timeout: do unreviewed items go out on schedule, wait, or expire, per queue?
- Category: one *Role operations* category for all role-addressed mail, or one per audience owner?
- Volunteer broadcasts: opt-outable (VolunteerUpdates) always, or can a sender mark a message critical?
- Standing blocks: worth building in the first version, or later?
- Rate limits: what numbers, and per sender, per audience, or both?
- Google groups: retire role groups and shift lists, or keep them announce-only? Decide after the replacement
  works.

**Forms and subject records**
- Where do typed answers live long term: only in the engine, read by key, or do some stay typed in the subject's
  section? What happens to Camps' eight existing fields?
- Who owns a question that two departments both depend on? Proposed: the department that wrote it; the others
  read.
- Is the new art section its own spec? What are art's subjects, leads and approval flow?
- Placement of art and department installations: typed per kind, or a shared model (reopening #521)?
- One engine section absorbing Surveys, or a new section beside it that Surveys later migrates into?
- What remains of Surveys once assembly votes are in Governance?

**Reports and asks**
- Concerns: what has changed since 2026-10-19, and does a situation subject fit its model?
- Anonymous follow-up through a reply-token: yes or no?
- The task-to-item link (§4.4, §5.4): a field on `TaskItem`, or owned by the linked section?

## 12. Suggested order

1. Reach grants and audience sources, with one existing sender (Shifts coordinator message) moved onto the
   shared pipeline: proves the seam with no new feature.
2. Barrio role audiences and the direct mode (LNT to LNT leads), with the non-opt-out category, rate limits
   and audit.
3. Bundle queue for Barrio Support, replacing the role groups' use.
4. Merge fields and sender-written blocks.
5. Task-to-item link; contributed blocks through tasks.
6. Question engine with department-authored blocks, first on barrio registration.
7. Art section and department yearly needs forms on the same engine.
8. Concerns updated and extended for situation reports.
