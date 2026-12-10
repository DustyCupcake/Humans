# Humans UI/UX direction — navigation, department workspaces, mobile actions, tables

**Status:** draft for discussion with the community · **Date:** 2026-12-08 · **Type:** spec only, no code

This picks up the UI half of the story started in
[`spec/tasks-teams-navigation`](https://github.com/DustyCupcake/Humans/tree/spec/tasks-teams-navigation/docs/superpowers/specs/2026-10-19-tasks-teams-navigation-prototypes)
(the Tasks model and the first navigation prototypes). That branch stays the home of the Tasks spec; this one develops
how people find their way around Humans and get things done in it.

All screenshots are static renders of clickable prototypes with **fake data**. Interactive version:
the "Group workspace layouts" design canvas (ask for the link).

**Wording.** This spec says *department* where the code says *Team*, and avoids "member". Screenshots use the
readable V1 style from §7d. The small "explored" thumbnails in §5.6 are older and keep the old labels.

**Breadcrumbs.** Most go. A page keeps a single back link only when it sits under another one (a project under its
department, a tool under its department page).

---

## 1. The idea in one paragraph

Humans has grown from a register of people into the tool that runs a participatory event. Three kinds of people use it:

| Who | How many | What they need |
|---|---|---|
| **Participants** | most people | Find tasks and shifts, claim them, see what's theirs. Never touch the operational side. |
| **People in a department** | many | Everything about *their* department in one place: what needs doing, who's doing it, the department's own tools. |
| **Operators** | a few | Reach the operational tools of several departments quickly. |

So the site is organised around **three lenses over the same modules**: *me* (Home), *my department* (the department page as a
workspace), and *manage* (a cross-department shortcut for the few who need it). A module such as Shifts, Budget or
Community calls is built once; the department page shows it scoped to that department, and Manage shows it across departments.
**Tasks are the heart:** permissions, staffing and most participation flow through them.

---

## 2. Site navigation: Participate · Event · Manage

![Top bar with the Participate menu open](screenshots/nav-desktop-participate.png)

- **Top bar:** Humans logo (= Home) · **Participate ▾** · **Event ▾** · then on the right **Manage** (only for people
  with operational access), the existing **calendar** icon, **Go to… (Ctrl K)** search, avatar.
- **Participate** = the ways to be part of the association that runs the event: Overview, Tasks, Shifts, Departments,
  Community calls, Governance (become a Colaborador/Asociado; Asociados vote). *Open: anything else?*
- **Event** = information and other ways to be involved in the event itself: Overview, Barrios, Art, Events
  (programme), City (map), Tickets, Guide.
- **Manage** lists only the operational tools *you* have access to, grouped by the department that grants it, then Admin.
  It replaces "go find the right department page" for operators and replaces the role-named admin menus for everyone else.
- **Roles are not a menu item.** Open roles are shown on the Departments page and on each department page.

| Event menu | Manage panel |
|---|---|
| ![](screenshots/nav-desktop-event.png) | ![](screenshots/nav-desktop-manage.png) |

**Phone:** the top bar keeps logo, search and avatar; a **bottom tab bar** carries Home · Participate · Event ·
Calendar · Manage. Each group opens as a sheet. Every top-level item stays visible, so this keeps the existing
"no hamburger, ever" rule.

| Participate sheet | Manage sheet |
|---|---|
| ![](screenshots/nav-phone-participate.png) | ![](screenshots/nav-phone-manage.png) |

---

## 3. Participate and Event landing pages

Clicking **Participate** or **Event** itself lands on a dashboard that summarises its sections and orients newcomers.

![Participate landing](screenshots/participate-desktop.png)

- **Participate:** a personal strip (next shift, open tasks, actions needed), one card per section with a key figure
  and one line of orientation, **open roles** across departments ("See all roles"), and **working groups** with
  their goal and end date. "New here? Start with…" is collapsed at the bottom.
- **Event:** dates and days to go, cards for Barrios, Art, Events, City, Tickets, Guide, and a key-dates line.

| Event landing | Participate on a phone |
|---|---|
| ![](screenshots/event-desktop.png) | ![](screenshots/participate-phone.png) |

---

## 4. Departments index: your departments and open roles

![Departments index](screenshots/departments-index-desktop.png)

Your departments first (with an "actions needed" count), then **Open roles across all departments** with an obvious
"See all roles" button, then the directory grouped by cluster, then **working groups** (goal, end date, affected
departments, "join by taking a task").

---

## 5. The department page as a workspace

### 5.1 Department home: it changes with your involvement

The page shows what fits the viewer, and each view has one main action. (The canvas has a switcher to compare them.)

| Visitor | Involved | Coordinator |
|---|---|---|
| ![](screenshots/dept-visitor-desktop.png) | ![](screenshots/dept-involved-desktop.png) | ![](screenshots/dept-coordinator-desktop.png) |

Cards keep a fixed home in every view; only which side card comes first changes (§6.2).

- **Visitor** (not involved yet): "Get involved" and Follow; the **contact point first in the side column**; "How you can help" with
  open roles and tasks; Projects; Next meeting (open to all). No timeline, tools or task lists.
- **Involved** (holds a task or role here): a slim **"Needs you"** strip with at most two actions here and "All your
  tasks →" to the personal Tasks page, instead of a full My tasks list. Then the **timeline** of who's needed and
  Projects. Tools, meeting and contact sit in the side column.
- **Coordinator:** "Review 2 requests"; **department tools first**, then Needs you, timeline, Projects and Roles
  ("See all roles").
- **Timeline:** tasks from now to the event, by staffing: filled, partly filled ("1 of 2"), unfilled ("needs 1"),
  each with an icon, word and pattern; recurring tasks as repeated blocks; today line and event marker. Click an
  unfilled bar to claim it:

  ![Claiming from the timeline](screenshots/department-home-desktop-claim.png)

### 5.2 Department tools open as their own pages

Universal modules (Tasks, Shifts, Budget, Roles, Map placement, later Inventory) and department-specific ones
(Community calls for Comms; applications and grants for Creativity; placement for Barrio Support) open as pages under
the department, keeping the rail. **Every module page also lists that module's own tasks**, so the module drives the tasks:
scheduling a community call creates its "Host the call" task.

| Tasks tool: list (staffing lives here) | Tasks tool: board |
|---|---|
| ![](screenshots/department-tasks-list-desktop.png) | ![](screenshots/department-tasks-board-desktop.png) |

![Community calls, a Comms-only module](screenshots/department-calls-desktop.png)

### 5.3 On a phone

| Visitor | Involved | Coordinator |
|---|---|---|
| <img src="screenshots/dept-visitor-phone.png" width="250" alt="Visitor on a phone"> | <img src="screenshots/dept-involved-phone.png" width="250" alt="Involved on a phone"> | <img src="screenshots/dept-coordinator-phone.png" width="250" alt="Coordinator on a phone"> |

The first side card sits right after the header: the contact point for a visitor, the next meeting for someone
involved, the tools for a coordinator. The other side cards follow the main content. The timeline becomes a "next 8 weeks" list.

### 5.4 Same shell for barrios and art projects

Barrios and art projects are groups with people, roles, tasks and tools, like departments. Barrio Support manages barrios
the way Creativity would manage art projects (applications, grants, placement, communication). Since a project
is now a task list (§5.5), art projects, which have their own people, applications and grants, fit better as an
**Art** module in Creativity, like barrios.

### 5.5 Departments, projects, working groups and clusters

The community structure doc ("How the community runs itself", the agreed starting point) defines these units.
Humans models departments and working groups as **teams with a kind**, projects as **lists of tasks**, and clusters
as a light grouping:

| Unit | In Humans | Notes |
|---|---|---|
| **Department** | A top-level team, kind *Department* | Standing. Its six core tasks (Coordination, Recruitment, Contact point, Reporter, Meeting organiser, Panel representative) come from a template; "no coordinator" raises a flag. Coordinator is a role. |
| **Sub-team** | A child team of a department, as today | What Peter calls a "project" in budgeting: an internal **account** that pays for things (water, container moves). Kept as sub-teams; not a project in the UI. |
| **Project** | A **list of tasks** with a goal, a Lead, an owner department and **contributing departments** | Dani's model. A task can be in several projects. Has its own overview page (goal, lead, progress, its tasks on a timeline) and shows on the owner's and contributors' department pages. Some are yearly, some one-off. |
| **Working group** | A top-level team, kind *Working group* | Goal, end date, affected departments, status Proposed → Active → Closed with an outcome (Done / Adopted / Recurring project / New department). Adopted work becomes a project of a department; becoming a department = change of kind. |
| **Cluster** | A grouping of departments (and optionally single projects) | No authority, tasks or permissions: navigation, cluster meetings and shared milestones. Waits for Dani's mapping. |

- **Why projects aren't teams:** a task in several lists, shared across departments, with no membership list of its
  own, is a grouping of tasks, not a group of people. "People on this project" = the people holding its tasks.
- **Naming:** "project" means Dani's task lists in the UI; Peter's budget accounts stay sub-teams. Needs Peter's OK,
  since his code may already use the word.
- **Access:** the default is that access comes from the tasks and roles that need it, not from belonging to a
  department. Whether a department can instead give access by membership (as today's Google group sync does) is to
  be discussed; it could be the coordinator's choice per department.
- **UI:** Participate → Departments lists departments grouped by cluster, then working groups. A department page has
  a Projects section (its own and the ones it contributes to). Working group pages show a banner with goal, end
  date and expected outcome.
- **Not in this spec:** endorsement, yearly re-affirmation, concerns and panels. Humans needs them, as a separate
  project; they will add to the department page later.

### 5.6 Alternatives we explored

| A · tabs replace everything | B · tabs + persistent rail | C · grouped module sidebar |
|---|---|---|
| ![](screenshots/explored-a-small.png) | ![](screenshots/explored-b-small.png) | ![](screenshots/explored-c-small.png) |

| T1 · tasks + module tabs | T2 · tasks always, tools as pages |
|---|---|
| ![](screenshots/explored-t1-small.png) | ![](screenshots/explored-t2-small.png) |

T2 was preferred; the department home then became the timeline overview above, with the task list/board moved into the
Tasks tool.

---

## 6. Actions buried in side columns on phones

About ten detail pages (Department, Camp, Profile, governance pages, …) put their primary actions in a `col-md-4` side
column. On a phone that column stacks **below** the main content, so Join/Leave on a department comes after the whole
list of people. The earlier branch planned the fix; we keep it:

1. **Primary actions go in the page header.** Base already has a `<page-header>` with an actions slot that wraps
   at every width, and DESIGN.md already prescribes it. Pilot: Department details (Join / Request / Leave, Calendar) and
   Camp details (Contact). No new component, contract or CSS.
2. **A shared main / glance / aside layout** (CSS only): on phones the glance cards sit right after the header and
   before the main content; on desktop they top the side column. The rule that keeps it predictable:
   - **Every card has a fixed home**, main column or side column, the same for every viewer. A card never jumps
     between columns depending on who's looking.
   - **What varies by viewer is only which cards show and the order of the side cards.** A page declares that
     order per involvement (visitor / involved / coordinator).
   - **Desktop:** side cards in that order. **Phone:** the first side card goes in the glance slot right after the
     header (compact), then the main column, then the remaining side cards in order.
   - So the thing a viewer most needs is always in the same place for them: top of the side column on desktop,
     top of the page on a phone. Department page: visitor → contact point, involved → next meeting, coordinator →
     department tools.
3. **Secondary cards collapse** on phones (`<details>`).
4. **Later, only if still needed after 1–3:** a sticky action bar and jump chips on long pages. (We dropped the
   swipeable "at a glance" carousel from the earlier prototype.)

See the earlier branch's `phone-comparison.jpg` and `phone-team-*.jpg` for the before/after.

---

## 7. Tables

The shared `_Table` partial (`TableModel.For(rows)…Build()`) is used by about 140 views and is the right foundation,
but three problems make it hard to work with:

| Problem | Today |
|---|---|
| **Changing several rows** | Every row action is its own form POST → full page reload → scroll position, sort and filter are lost. Changing ten rows means ten reloads and ten scrolls. No bulk select. |
| **Phones** | Tables only scroll sideways (`.table-responsive`), which breaks the rule for everyday pages "no sideways scroll at 390px". Admin pages stay desktop-first: there are far too many to make all of them phone-ready. |
| **Coverage** | Was 82 hand-written tables; Peter is moving most of them onto `_Table` now, so improvements will reach nearly every page. |

Directions for discussion (progressive enhancement: everything still works without JS):

1. **Act in place.** Row action forms keep posting normally, but a small enhancer submits them with the existing
   `Humans.postForm` helper and swaps in the re-rendered row (or shows the error on that row) with a toast. No reload,
   so sort, filter and scroll survive.
2. **Bulk select + action bar.** A checkbox column and a sticky bar: "3 selected · Approve · Decline · Message".
   One request, per-row results shown inline.
3. **Rows become cards on phones, where it matters.** Only for the pages people actually use on a phone: shift
   check-in and signups, rosters, tasks, barrio and art contact. Columns declare a priority (primary / key / detail). Under ~768px each row renders
   as a card: primary column as the title, two or three key fields, the row's actions as buttons, details in a
   collapsible. Filters move into a sheet.
4. **Inline edit for simple fields** (a status, a slot count) saved on change, with an undo toast.
5. **Finish the migration** of the last hand-written tables onto `_Table` (mostly done).

These are changes to shared Base surface, so they need Peter's sign-off, a widget-gallery card each, and should land
one at a time behind the existing builder API.

---

## 7b. Carried over from the earlier branch (not yet built)

These UI ideas from `spec/tasks-teams-navigation` are still open and belong to this direction. (Its Tasks-feature
ideas stay with the Tasks spec.)

**Navigation details**
- **Go-to search over pages:** Ctrl K / `/` opens a search that only lists pages you're allowed to open (built from
  the nav and admin-nav contributions, checked against their policies). Before you type it shows your pinned and
  recent pages.
- **Home pins and recents:** pin up to six pages to Home; recently visited pages beside them. Browser-only storage
  first, so no new personal data is kept server-side.
- **Local strip per section:** a section's own sub-pages (e.g. Events: Browse, Mine, Calendar) as a strip under the
  top bar while you're in that section.
- **Personal-only avatar menu:** profile, my data and privacy, language, sign out. Everything else moves into
  Participate / Event / Manage.
- **Menu entries carry a one-line description;** groups with nothing visible to you are hidden; an item not yet
  assigned to a group still appears in a fallback group.
- **Two-click rule:** any page you can use is reachable in at most two clicks from any other page.
- **Raise a concern:** a permanent, low-key entry (avatar menu and footer) once the Concerns section exists.

**Phone and accessibility rules**
- The bottom tab bar hides when scrolling down and returns when scrolling up.
- Respect phone safe areas (notch, home indicator); all tap targets at least 44px.
- Menus and sheets are real dialogs: focus moves in and back out, Esc closes, arrow keys move between items, counts
  and changes are announced (live regions); `/` never fires inside a text field.
- A build check that flags primary action buttons placed in a side column, so §6 doesn't regress.

**The department page by involvement**
Now drawn in §5.1 (visitor, involved, coordinator). Still to add: each view's designed empty state (no tasks yet,
no meeting scheduled, no open roles) that says what to do next.

---

## 7c. Sending messages: one button, one compose screen

**Today.** A person's profile shows its own "Send message" button, plus one "Message as <Team>" (today's wording) button for every
department the viewer coordinates. A coordinator of five departments sees six buttons. Each button picks the identity *before*
the compose page, and the page itself can't switch. Department, camp, shift and profile messages each have their own page,
though they share one composer partial and one email template. "Sending as a department" only means replies go to the
department's group address; the message itself always comes from Humans. Humans has no inbox, and that's fine for now.

**Proposal.**

- **One "Message" button wherever messaging makes sense:** a person's profile, a department page, a shift or task roster,
  a barrio or art project page, a role's holders, and in Manage ("Send a message"). No identity-specific buttons.
- **It opens one compose screen** with three fields:
  - **To:** pre-filled from where you came (this person, this department's people, this shift's volunteers, this
    task's holders). You can add or remove people and groups you're allowed to message. A line under the field shows
    the reach: "24 people · 2 have turned off messages and won't get it".
  - **From (send as):** a single dropdown. "You" is always there. Below it come the departments and roles you may speak
    for: departments you coordinate, and roles or tasks that grant sending for their department. The default follows where you
    came from, e.g. "Comms" from the Comms page and "You" from a profile. It says what the recipient will see:
    "Replies go to comms@…".
  - **Message**, with a space reserved for personalising the content per recipient (their name, their shift, their
    task). That's a separate topic; the screen just leaves room for it.
- **Big sends ask once:** above a threshold the Send button reads "Send to 180 people" and asks for confirmation.
- **Where it sits in the new UI:** there's no Messages menu item while there's no inbox. You reach compose from
  context, plus "Send a message" in Manage for operators. Later, a personal "Sent" list could live in the avatar menu,
  and an inbox would join it there if Humans ever receives messages.

**How it connects to the rest:**
- **Permissions (§8):** which identities you may send as becomes a department permission (e.g. "message as this department").
  A coordinator role holds it, and a role or task can carry it, like "Send the event-week reminders".
- **Opt-outs, audit and rate limits** move from each caller into the one compose flow, so every entry point follows
  the same rules.
- **Code:** most of it exists (shared composer partial, one email template that already takes a reply-to address,
  uniform audit). The new piece is a seam where sections contribute "identities you may send as" and "recipient
  groups from this page". That's new shared surface, so Peter needs to approve it.

---

## 7d. Readability and accessibility

**Why.** People told us Humans takes a lot of effort to read ("the colours, fonts… I need to dedicate loads of
attention"), and one person had to switch to a screen reader. An audit against WCAG 2.2, the W3C guidance for
cognitive and learning disabilities, and dyslexia style guides backs this up. Body text passes (12:1), but:

| Barrier | Today |
|---|---|
| Tiny, faint secondary text | 28 CSS rules under 12px; ~1,000 `.small` and ~1,400 `.text-muted`; nav, table headers and labels in letter-spaced capitals |
| Display serif doing UI work | Cormorant Garamond (hairline strokes, small x-height) on every form label, card header, tab and notification title, 11.5–17px |
| Status colours fail contrast | white on warning 3.0:1 (107 views), warning text 2.7:1 (42), white on success 3.6:1 (91), nav badge 2.9:1; outline borders 1.5–2.3:1 |
| Adaptations hard to reach | High contrast only behind the avatar menu after login; no text size or plain-font option; no forced-colors support |
| Screen-reader noise | 1,175 of 1,240 icons not hidden; 52 icon-only buttons unnamed; unlabelled top nav; card titles as h5/h6; axe only run by hand |

**Direction (V1 "Warm, readable").** Keep the Humans warm palette, fix how it's used:

- Text at least 16px; nothing under 14px. Body line height 1.5.
- Every text colour at least 7:1 on its background; borders and focus rings at least 3:1. Sepia is never used for text.
- Sentence case everywhere, no letter-spaced capitals, no italics for information.
- Cormorant only for page titles (28px and up); everything else Source Sans 3.
- Status is never colour alone: an icon and a word, and on the timeline a pattern too (unfilled = dashed + hatch,
  partly filled = half fill). The timeline also has a "view as a list" alternative.
- At most three button styles (primary, secondary, text link). Gold primary buttons carry a dark border.
- Real heading order, decorative icons hidden, every icon-only button named.
- The side column stays on desktop; on phones the **contact point comes right after the header**, so someone new
  can act first.

![Department home, V1](screenshots/department-home-desktop.png)

**Display settings.** An "Aa" icon button in the top bar, styled like the calendar icon so it doesn't compete with
Manage, opens a panel for everyone, including guests and the login page: text size (100 / 125 / 150%), contrast
(standard / high), font (standard / easy-read, e.g. Atkinson Hyperlegible) and motion. Defaults follow the device
(`prefers-contrast`, `prefers-reduced-motion`, `forced-colors`). On phones it is also a row in the avatar menu. This
replaces the high-contrast toggle in the avatar menu; no third-party overlay.

| Panel open | 150% text + high contrast | Phone |
|---|---|---|
| ![](screenshots/display-panel-desktop.png) | ![](screenshots/display-panel-desktop-150-high.png) | ![](screenshots/display-panel-phone.png) |

**Making it stick.** Run axe in CI on key pages; test with VoiceOver and NVDA, ideally with the person who raised it;
a rule in DESIGN.md and the look-check rubric for the numbers above.

**Order.** (1) tokens: text sizes, muted colour, status colours, fonts — mostly CSS, lands everywhere at once;
(2) screen-reader fixes: one icon helper, names, landmarks, headings; (3) the Display panel; (4) layouts per page
as the workspace work reaches them.

## 8. Next: permissions (outline only)

The community agreed that taking on a role or task should grant the access it needs. Main already has most of this:
department roles carry permission keys through the Permissions section. The proposed bridge, to be written up separately:
tasks become a permission source; Admin sets a per-department ceiling of keys that roles and tasks can carry; each section's
global `*Admin` role gains a department-permission equivalent so day-to-day power lives in the department; barrios and art
projects become owners. Any automatic grant needs Peter's explicit approval before it is built.

---

## 9. Suggested order (lowest risk first)

1. Readability tokens and screen-reader fixes (§7d) — CSS and shared partials, lands everywhere.
2. Header actions pilot on Department and Camp (§6.1) — no new surface.
3. Move admin-only links out of everyday menus.
4. Shared layout utility + header actions rollout (§6.2–6.3).
5. Tables: act in place, then cards on phones, then bulk select (§7).
6. Nav regroup to Participate / Event / Manage, with landing pages (§2–3).
7. Department workspace: department home, tools as pages, module-tasks link (§5).
8. Permissions bridge (§8), behind Peter's approval.

## 10. Open questions

- Participate: what else belongs there? Event: are Tickets and Guide right there?
- Manage: replaces `/Admin` or sits beside it?
- How much may a department arrange its own page (which tools, order, a pinned note)?
- Should one module be mountable on several departments' pages (yes for Budget/Shifts/Tasks), and how is that configured?
- Which admin and coordinator pages make the phone priority list?
- Department access: membership-based or task/role-based, chosen per department? (§5.5)
- Clusters: Dani's mapping of departments to clusters is needed before they go into Humans.
- Timeline: group by priority or by module by default?
