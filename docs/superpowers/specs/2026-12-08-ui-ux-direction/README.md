# Humans UI/UX direction — navigation, team workspaces, mobile actions, tables

**Status:** draft for discussion with the team · **Date:** 2026-12-08 · **Type:** spec only, no code

This picks up the UI half of the story started in
[`spec/tasks-teams-navigation`](https://github.com/DustyCupcake/Humans/tree/spec/tasks-teams-navigation/docs/superpowers/specs/2026-10-19-tasks-teams-navigation-prototypes)
(the Tasks model and the first navigation prototypes). That branch stays the home of the Tasks spec; this one develops
how people find their way around Humans and get things done in it.

All screenshots are static renders of clickable prototypes with **fake data**. Interactive version:
the "Group workspace layouts" design canvas (ask for the link).

---

## 1. The idea in one paragraph

Humans has grown from a membership register into the tool that runs a participatory event. Three kinds of people use it:

| Who | How many | What they need |
|---|---|---|
| **Participants** | most people | Find tasks and shifts, claim them, see what's theirs. Never touch the operational side. |
| **Team members** | many | Everything about *their* team in one place: what needs doing, who's doing it, the team's own tools. |
| **Operators** | a few | Reach the operational tools of several teams quickly. |

So the site is organised around **three lenses over the same modules**: *me* (Home), *my team* (the team page as a
workspace), and *manage* (a cross-team shortcut for the few who need it). A module such as Shifts, Budget or
Community calls is built once; the team page shows it scoped to that team, and Manage shows it across teams.
**Tasks are the heart:** permissions, staffing and most participation flow through them.

---

## 2. Site navigation: Participate · Event · Manage

![Top bar with the Participate menu open](screenshots/nav-desktop-participate.png)

- **Top bar:** Humans logo (= Home) · **Participate ▾** · **Event ▾** · then on the right **Manage** (only for people
  with operational access), the existing **calendar** icon, **Go to… (Ctrl K)** search, avatar.
- **Participate** = the ways to be part of the association that runs the event: Overview, Tasks, Shifts, Teams,
  Community calls, Membership (become a Colaborador/Asociado; Asociados vote). *Open: anything else?*
- **Event** = information and other ways to be involved in the event itself: Overview, Barrios, Art, Events
  (programme), City (map), Tickets, Guide.
- **Manage** lists only the operational tools *you* have access to, grouped by the team that grants it, then Admin.
  It replaces "go find the right team page" for operators and replaces the role-named admin menus for everyone else.
- **Roles are not a menu item.** Open roles are shown on the Teams page and on each team page.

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
  and one line of orientation, and a "New here? Start with…" row.
- **Event:** dates and days to go, cards for Barrios, Art, Events, City, Tickets, Guide, and a key-dates line.

| Event landing | Participate on a phone |
|---|---|
| ![](screenshots/event-desktop.png) | ![](screenshots/participate-phone.png) |

---

## 4. Teams index: your teams and open roles

![Teams index](screenshots/teams-index-desktop.png)

Your teams first (with an "actions needed" count), then **Open roles across all teams**, then the directory.

---

## 5. The team page as a workspace

### 5.1 Team home: an overview built around tasks

![Team home](screenshots/team-home-desktop.png)

- **My tasks** at the top, with flags for what needs *you* (confirm a topic, review a pick-up request).
- **Timeline** as the main view: the team's tasks from now to the event, coloured by staffing — sage filled,
  amber partly filled ("1 of 2"), rust outline unfilled ("needs 1"), recurring tasks as repeated blocks, a today line
  and the event marker. Click an unfilled bar to claim it:

  ![Claiming from the timeline](screenshots/team-home-desktop-claim.png)

- **Roles:** who holds the standing roles, which are open ("I'm interested"), and the people pools (e.g. call hosts).
  Roles are standing; tasks are one-offs; both can grant access to the team's tools.
- **Rail:** Team tools (each with a status line), Contact point, Next meeting.

### 5.2 Team tools open as their own pages

Universal modules (Tasks, Shifts, Budget, Roles, Map placement, later Inventory) and team-specific ones
(Community calls for Comms; applications and grants for Creativity; placement for Barrio Support) open as pages under
the team, keeping the rail. **Every module page also lists that module's own tasks**, so the module drives the tasks:
scheduling a community call creates its "Host the call" task.

| Tasks tool: list (staffing lives here) | Tasks tool: board |
|---|---|
| ![](screenshots/team-tasks-list-desktop.png) | ![](screenshots/team-tasks-board-desktop.png) |

![Community calls, a Comms-only module](screenshots/team-calls-desktop.png)

### 5.3 On a phone

<img src="screenshots/team-home-phone.png" width="390" alt="Team home on a phone">

My tasks first, then the timeline as a "next 8 weeks" list with tappable unfilled pills, tools as tiles, roles,
next meeting, and the description collapsed at the end.

### 5.4 Same shell for barrios and art projects

Barrios and art projects are groups with members, roles, tasks and tools, like teams. Barrio Support manages barrios
the way Creativity would manage art projects (applications, grants, placement, communication). An **Art** module
should be added and behave much like barrios do today.

### 5.5 Alternatives we explored

| A · tabs replace everything | B · tabs + persistent rail | C · grouped module sidebar |
|---|---|---|
| ![](screenshots/explored-a-small.png) | ![](screenshots/explored-b-small.png) | ![](screenshots/explored-c-small.png) |

| T1 · tasks + module tabs | T2 · tasks always, tools as pages |
|---|---|
| ![](screenshots/explored-t1-small.png) | ![](screenshots/explored-t2-small.png) |

T2 was preferred; the team home then became the timeline overview above, with the task list/board moved into the
Tasks tool.

---

## 6. Actions buried in side columns on phones

About ten detail pages (Team, Camp, Profile, governance pages, …) put their primary actions in a `col-md-4` side
column. On a phone that column stacks **below** the main content, so Join/Leave on a team comes after the whole
member list. The earlier branch planned the fix; we keep it:

1. **Primary actions go in the page header.** Base already has a `<page-header>` with an actions slot that wraps
   at every width, and DESIGN.md already prescribes it. Pilot: Team details (Join / Request / Leave, Calendar) and
   Camp details (Contact). No new component, contract or CSS.
2. **A shared main / glance / aside layout** (CSS only): on phones the glance cards sit right after the header and
   before the main content; on desktop they top the side column.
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
| **Phones** | Tables only scroll sideways (`.table-responsive`), which breaks the member-page rule "no sideways scroll at 390px". Admin pages are declared desktop-only, but coordinators use them on site, on phones. |
| **Coverage** | 82 views still hand-write `<table>`, including the busiest coordinator pages (shift admin, signups, team roster, roles, expenses), so improvements to `_Table` don't reach them. |

Directions for discussion (progressive enhancement: everything still works without JS):

1. **Act in place.** Row action forms keep posting normally, but a small enhancer submits them with the existing
   `Humans.postForm` helper and swaps in the re-rendered row (or shows the error on that row) with a toast. No reload,
   so sort, filter and scroll survive.
2. **Bulk select + action bar.** A checkbox column and a sticky bar: "3 selected · Approve · Decline · Message".
   One request, per-row results shown inline.
3. **Rows become cards on phones.** Columns declare a priority (primary / key / detail). Under ~768px each row renders
   as a card: primary column as the title, two or three key fields, the row's actions as buttons, details in a
   collapsible. Filters move into a sheet.
4. **Inline edit for simple fields** (a status, a slot count) saved on change, with an undo toast.
5. **Migrate the hand-written tables** onto `_Table`, busiest coordinator pages first, so every improvement lands
   everywhere.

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

**The team page by involvement**
The same team page shows what fits the viewer: a **visitor** sees what the team does, open roles and how to join;
a **contributor** adds the tasks that fit them; a **task holder** sees My tasks first; a **coordinator** gets the
review and staffing cues. Each view has a designed empty state (no tasks yet, no meeting scheduled, no open roles)
that says what to do next. The screenshots above show the coordinator view.

---

## 7c. Sending messages: one button, one compose screen

**Today.** A person's profile shows its own "Send message" button, plus one "Message as <Team>" button for every
team the viewer coordinates. A coordinator of five teams sees six buttons. Each button picks the identity *before*
the compose page, and the page itself can't switch. Team, camp, shift and profile messages each have their own page,
though they share one composer partial and one email template. "Sending as a team" only means replies go to the
team's group address; the message itself always comes from Humans. Humans has no inbox, and that's fine for now.

**Proposal.**

- **One "Message" button wherever messaging makes sense:** a person's profile, a team page, a shift or task roster,
  a barrio or art project page, a role's holders, and in Manage ("Send a message"). No identity-specific buttons.
- **It opens one compose screen** with three fields:
  - **To:** pre-filled from where you came (this person, this team's members, this shift's volunteers, this
    task's holders). You can add or remove people and groups you're allowed to message. A line under the field shows
    the reach: "24 people · 2 have turned off messages and won't get it".
  - **From (send as):** a single dropdown. "You" is always there. Below it come the teams and roles you may speak
    for: teams you coordinate, and roles or tasks that grant sending for their team. The default follows where you
    came from, e.g. "Comms" from the Comms page and "You" from a profile. It says what the recipient will see:
    "Replies go to comms@…".
  - **Message**, with a space reserved for personalising the content per recipient (their name, their shift, their
    task). That's a separate topic; the screen just leaves room for it.
- **Big sends ask once:** above a threshold the Send button reads "Send to 180 people" and asks for confirmation.
- **Where it sits in the new UI:** there's no Messages menu item while there's no inbox. You reach compose from
  context, plus "Send a message" in Manage for operators. Later, a personal "Sent" list could live in the avatar menu,
  and an inbox would join it there if Humans ever receives messages.

**How it connects to the rest:**
- **Permissions (§8):** which identities you may send as becomes a team permission (e.g. "message as this team").
  A coordinator role holds it, and a role or task can carry it, like "Send the event-week reminders".
- **Opt-outs, audit and rate limits** move from each caller into the one compose flow, so every entry point follows
  the same rules.
- **Code:** most of it exists (shared composer partial, one email template that already takes a reply-to address,
  uniform audit). The new piece is a seam where sections contribute "identities you may send as" and "recipient
  groups from this page". That's new shared surface, so Peter needs to approve it.

---

## 8. Next: permissions (outline only)

The community agreed that taking on a role or task should grant the access it needs. Main already has most of this:
team roles carry permission keys through the Permissions section. The proposed bridge, to be written up separately:
tasks become a permission source; Admin sets a per-team ceiling of keys that roles and tasks can carry; each section's
global `*Admin` role gains a team-permission equivalent so day-to-day power lives in the department; barrios and art
projects become owners. Any automatic grant needs Peter's explicit approval before it is built.

---

## 9. Suggested order (lowest risk first)

1. Header actions pilot on Team and Camp (§6.1) — no new surface.
2. Move admin-only links out of member menus.
3. Shared layout utility + header actions rollout (§6.2–6.3).
4. Tables: act in place, then cards on phones, then bulk select (§7).
5. Nav regroup to Participate / Event / Manage, with landing pages (§2–3).
6. Team workspace: team home, tools as pages, module-tasks link (§5).
7. Permissions bridge (§8), behind Peter's approval.

## 10. Open questions

- Participate: what else belongs there? Event: are Tickets and Guide right there?
- Manage: replaces `/Admin` or sits beside it?
- How much may a team arrange its own page (which tools, order, a pinned note)?
- Should one module be mountable on several teams' pages (yes for Budget/Shifts/Tasks), and how is that configured?
- Admin pages "desktop only" — keep, or make coordinator pages phone-ready given on-site use?
- Timeline: group by priority or by module by default?
