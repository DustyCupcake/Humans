# Humans communication — messages, bundled sends, and forms

**Status:** draft for discussion · **Date:** 2026-12-09 · **Type:** spec only, no code

This spec describes the *machinery* for how Humans talks to people and how people talk back. It deliberately
leaves open which use cases are worth building first; each use case in §9 is an example the machinery should
make cheap, not a commitment.

It grew out of the UI/UX direction spec (`spec/ui-ux-direction`, §7c "one button, one compose screen"). That
spec owns *where* messaging appears in the interface. This one owns what happens behind the button, and adds
two things §7c does not cover: sends whose content is assembled from several departments, and forms.

**Wording.** *Department* where the code says Team; *volunteers* or *people*, not "member".

---

## 1. Why now

Requests from several departments, all about the same gap:

1. **Personalised volunteer messages.** Comms and Volunteer Coordination want one message to volunteers where
   parts change by the shift or department each person was with, and where departments supply their part.
2. **Messages to people holding barrio roles.** Google groups (`barrios-{year}-{role}@`, department shift lists)
   carry this today and get abused: reply-all, unsubscribe links, no control over who may write.
3. **Forms between departments.** Questions that several departments need answered (a barrio or art
   application where sound questions go to one department and placement needs to another) and reports from
   participants (a sound incident) that must reach the right people.

## 2. Where Humans stands

| Area | Today |
|---|---|
| Composer | One shared `_EmailComposer` partial, used by four separate send pages: personal relay (Email), send-as-department (Teams), contact a barrio's leads (Camps), coordinator messages to a rota or department (Shifts). Each has its own page, audience logic and audit. |
| Per-recipient content | Shifts lists each recipient's own shifts (optional checkbox). Campaigns substitutes `{{Name}}` and `{{Code}}`, for code distribution only. |
| Sender identity | Always From: Humans. "Sending as a department" only sets Reply-To to its group address. One email per recipient, so no reply-all. |
| Audiences | Computed inside each sender. Barrio role audiences exist only as Google groups, resolved by `CampRoleService` (including the barrio-lead fallback when a role is unfilled). |
| Opt-out | `MessageCategory`: System and CampaignCodes are always on; VolunteerUpdates and TeamUpdates default on and can be turned off. |
| Forms | Surveys: typed, branching, six cultures, three anonymity tiers, audiences by department, ticket holders and others, public slug, Board/Admin approval to open. One result pool, owned by the author. |
| Reports | Issues routes by section (bug, feature, question). Consent has its own pathway. A Concerns design exists as a draft. |

## 3. Principles

- **Humans sends; nobody reply-alls.** Mail is one email per recipient from Humans with a Reply-To naming the
  accountable sender. Google groups are not a delivery channel for anything operational.
- **Who may send to whom is explicit and owned.** Reach is granted by the department that owns an audience,
  never implied by holding a role.
- **Every send is visible.** Sender, identity, audience, count, queue decisions and edits are audited.
- **Machinery first.** Audiences, identities, blocks, delivery modes and routing are generic; use cases are
  configuration on top.
- **Sections keep their data.** The messaging pipeline asks sections for audiences through contracts and
  writes nothing into their tables (see §8).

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
| Everyone on an event's attendee cohort | Tickets | Ticket holders |
| A person | Users | One human |

Rules:

- An audience resolves at send (or, for bundles, at bundle time), never from a stored copy. Tombstoned or merged
  accounts resolve to the surviving human, once.
- The compose screen shows reach before sending: how many people, and how many will not receive it and why.
- Audience sources are combinable (union, and "minus") within what the sender is allowed to reach.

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

Where it is stored is open (§10): Camps owns role definitions, so either the grants are a field on the role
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
2. **Contributed by asking:** the sender asks named departments to write their block. Until tasks exist, the ask
   is an in-app notification with a link and a deadline; once Tasks is available the ask becomes a task
   ("Write your part of the Event-week reminder") with the block as its linked item, and the task completes when
   the block is submitted. Dependent on the Tasks spec; do not build the second form first.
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
  the sender) or send early. By default a bundle goes out on schedule only containing approved items; whether
  unreviewed items auto-approve after a timeout is a setting per queue (§10).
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
  groups' fate (retire, or keep announce-only) is decided later, once the replacement works (§10).

---

## 5. Forms (exploratory)

Surveys is a strong engine for one author collecting answers into one pool. The needs here differ in three ways,
so this section may become its own spec and module; it is kept here because forms share audiences, blocks with
owners, routing and anonymity with messaging.

### 5.1 What is different

1. **A subject, not only a respondent.** A barrio, an art project or a department answers *about itself*, and
   a person fills it in on its behalf. Last year's answers can prefill, and the form can repeat yearly as part
   of the production plan.
2. **Blocks with owners and readers.** A form is a set of question blocks. Each block belongs to a department
   (the one that wrote it, e.g. City Planning for placement, Power for load) and names who may read its
   answers: a department, later also the holders of a task. The respondent answers once.
3. **Answers cause something.** A new answer notifies the reading department, and later creates a task or
   needs-attention item for it. Reports (a sound incident, general feedback) are the same engine with a
   different intake: a category question, public or signed-in entry, routing to whoever handles it.

### 5.2 Rules

- **Readers see only their blocks.** This is the privacy answer to shared spreadsheets: results are visible by
  role or task relationship, never by link.
- **Forms never write into another section's tables.** A form publishes its answers through a read contract
  and a change notification; a consuming section pulls what it needs into its own model. Until a consumer
  exists, a person reads the answers and a task links to them: read, then route, then act.
- **Reader audiences are selectors,** as Surveys already does (department, ticket holders, …) and later gain
  "holders of task T", so forms ship before task-based permissions and switch without a model change.
- **Anonymous reports** reuse Surveys' anonymity tiers. An anonymous reporter cannot be followed up with;
  a reply-token (the reporter holds a link to a thread, Humans never learns who they are) is an option (§10).
- **Consent reports stay outside**, on their own pathway, because their information is more sensitive and not
  visible to the Board.
- **Embedding:** a block can sit inside another department's form (creativity's own form gains the sound
  questions, labelled sound, routed to the sound readers) so people answer once.

### 5.3 Relationship to existing sections

- **Surveys:** Forms would absorb authoring, translation, branching and audiences. What remains of Surveys
  after assembly votes moved to Governance (the Asociado-vote flag) is to be confirmed before deciding its fate.
  Approval to open moves to a capability rather than Board/Admin only (already proposed in the tasks spec).
- **Issues:** stays for product bugs, features and questions.
- **Concerns (draft):** stays the case-handling layer (recusal, panels, decisions) and uses Forms as its intake.
- **Requests (tasks spec):** shrinks to "a form is a task's linked item, and the task completes when it is
  submitted".
- **Messaging (this spec):** a form can ask for answers by notifying a block's author or a form's respondents
  through the same pipeline.

---

## 6. How the two parts share machinery

| Shared piece | In messages | In forms |
|---|---|---|
| Audience sources (§4.2) | Who receives | Who may respond, who may read |
| Block with owner and visibility rule | A department's part of a message | A department's questions and who reads their answers |
| Ask someone to contribute | A task to write a block | A task to fill in a form |
| Anonymity and sensitivity | Not needed | Reports |
| Notifications | Ask, approval, queue events | New answer for a reader |

This is a reason to design the block and audience pieces once, not a decision to build one module; see §10.

## 7. Relationship to UI/UX §7c

Unchanged: one Message button wherever messaging makes sense; one compose screen with To, From and Message;
big sends ask once; opt-outs, audit and rate limits live in the one flow.

This spec adds to §7c:

- **A delivery mode** on the compose screen (*Send now* / *Submit to <department>*), shown only when the
  chosen audience requires bundling.
- **Reach, next to send-as,** as a permission kind; the To field offers only audiences the identity may reach.
- **The reserved personalisation space becomes blocks and merge fields** (§4.4), not a free hole.
- **A "Contribute" view** for people asked to write a block, and a queue page for audience owners.
- UI/UX §7c would shrink to the entry points and layout, pointing here for behaviour.

## 8. Fit with the architecture rules

- Messaging needs its own tables (messages, blocks, queue items, grants), so it is a **section**, not an
  orchestrator. Email stays transport only; crosscuts never call sections, so audience resolution is done by the
  messaging section through section contracts.
- Audience sources, and the identity and reach seams, are **new public surface** and need Peter's sign-off,
  with the existing options considered and rejected (Shifts' composer, Teams' send-as, Camps' contact) as
  the first adopters, not parallel copies.
- Avoid the word *campaign* (Campaigns is code distribution). Campaign waves could later be one client of the
  pipeline.
- Forms, if separate, is its own section; it reads audiences through the same seam and publishes answers
  through read contracts.
- Existing senders migrate to the shared pipeline one at a time; the old pages keep working until each is moved.

## 9. Example use cases (to evaluate, not committed)

1. Comms sends an event-week reminder to all confirmed volunteers; each department adds a block for its own
   shifters (contributed by asking).
2. A department messages its own shifters with a block per shift type (sender-written).
3. LNT messages the LNT lead of every barrio (direct).
4. Any department with news for barrio leads submits it; Barrio Support's daily bundle carries it
   (via Barrio Support).
5. A post-event thank-you to everyone who worked, with their shifts omitted.
6. A barrio application where sound questions go to one department and placement to City Planning.
7. A city-planning form whose power questions also reach Power.
8. A participant sound report that reaches whoever handles sound, without opening the sensitive consent pathway.

## 10. Open questions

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

**Forms**
- Which subjects exist: barrios (yes), art projects (they have no home in Humans yet), departments?
- Is a block's reader a department, a task, or both?
- Should anonymous reports allow follow-up through a reply-token?
- One Forms section absorbing Surveys, or a new section beside it that Surveys later migrates into?
- What remains of Surveys once assembly votes are in Governance?

**Shared**
- One block-and-audience design for messages and forms, or two that rhyme?
- Which spec the Forms part moves to once it matures.

## 11. Suggested order

1. Reach grants and audience sources, with one existing sender (Shifts coordinator message) moved onto the
   shared pipeline: proves the seam with no new feature.
2. Barrio role audiences and the direct mode (LNT to LNT leads), with the non-opt-out category, rate limits
   and audit.
3. Bundle queue for Barrio Support, replacing the role groups' use.
4. Merge fields and sender-written blocks.
5. Contributed blocks, first by notification, then by task once Tasks exists.
6. Forms, in its own spec, after the block and audience pieces are settled.
