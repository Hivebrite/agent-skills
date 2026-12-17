---
name: mentoring-programs
description: Run Hivebrite mentoring programs — spot stalled matches that never got started, clear the unmatched-mentee backlog, review mentor and mentee applications, create matches one by one or in bulk, recruit mentors from eligible members, manage a program's automatic emails, and report program health. Use when the user asks about mentoring, mentors or mentees, matches or pairings, applications, a program's emails, its health or backlog, stuck or inactive pairs, or wants to match people or invite mentors.
metadata:
  category: Events and programs
---

# Mentoring programs

Answer in the names the admin sees: mentoring programs, members, groups, community, and the
program's own labels for mentors and mentees.

**Before setting up a program, a matching round or a health review**, ask "What should a mentee be
able to do after the program?" (land a first job, change sector, launch a project). The outcome
numbers are **matches that completed** and **the result for the mentee**, never matches created.
The tools have no `completed` status and no mentee results: count pairs that ran their agreed
length (from `accepted_at` to `ended_at` on an ended relationship), and agree with the admin where
the mentee result comes from (an end-of-program survey, a question on the mentee form). Record
today's values (`hivebrite-getting-started`, "Outcome first, then proof"). Creating one match
skips this.

Three things shape every workflow:

**1. Everything after the program list works inside one program.** `list-mentoring-programs` lists
every program of the community, its own and its groups', in one call. Pick the program, then pass
its id as `id` to every mentor, mentee, relationship, question and email tool. Ids are strings.

**2. Mentor and mentee ids are PROFILE ids, not user ids.** A relationship row carries `mentor_id`
and `mentee_id`, which are **mentoring-profile** ids, distinct from the person's `user_id` *and* from
the relationship's own `id`: three different numbers for one pairing. On a mentor or mentee row the
profile id is the row's `id`, next to `user_id` and `user.name`. Passing a `user_id` where a profile
id is expected is refused as not found, or names the wrong person, so keep the mapping straight.

**3. Emails go out unless you say otherwise.** Every write that can email a member sends it by
default; `suppress_notifications: true` skips it for that call. State, before each write, who will be
emailed (see "Who gets an email").

**Relationships already carry the names.** Each relationship row has `mentor_user.name`,
`mentee_user.name`, `mentor_user_id` and `mentee_user_id` next to the profile ids, plus `accepted_at`,
`declined_at`, `ended_at` and `ended_by` (mentee, mentor or admin). A report on pairs needs no
profile lookups and no `get-user` calls.

**Paging.** Mentor, mentee, relationship, program and eligible-member lists page with `limit` (up to
100) and `offset`; `pagination.total` is the count. Profile questions and emails come in one
unpaginated list. Lists can trail a write by a few seconds: the write's own answer is the read-back.

## Discovering programs

`list-mentoring-programs` filters with `parent_scope` (`any`, `network` for the community's own,
`all_groups`), `group_ids` (programs of these groups), `matching_mode`, `published` and `search`.
Each program carries `matching_mode`, `group_id` (null for a community program), `published` and
`published_at` (**null means a draft**; a future date means scheduled), `maximum_mentees`,
`mentor_label`, `mentee_label`, `manager_ids`, `program_url` (its mentor list), links to its mentor
and mentee sign-up forms, and live counts of active mentors, active mentees and running matches.

An admin who manages mentoring only in some groups sees only those groups' programs, and
`meta.scoped_by_permission` is then true: say so before calling a list complete.

**The matching mode determines what you can usefully do:**

| Mode | How matching works | Your role |
|---|---|---|
| `user_selected` | Mentees browse the mentor list and request a mentor | Monitor and unblock: answer requests a mentor left waiting, end stuck ones. |
| `admin_assigned` | Both sides apply; admins create the matches | Creating matches is the core job. |

**The matching mode and the group are fixed at creation.** If an admin is setting up a new program,
settle both before creating anything.

## Setting up a program

- `create-mentoring-program` takes a flat body: `name` and `matching_mode` are required, `group_id`
  makes it a group's program. Leave `published_at` out and the program is a draft; a future date
  schedules it. `manager_ids` takes **admin** ids (from `list-admins`), not member ids: program
  managers receive the emails meant for admins. Creating and publishing a program email no one.
- The program starts with every automatic email of its mode switched on, in the default wording
  (see Play 7), and with no sign-up questions.
- **Sign-up questions** (`create-mentoring-profile-question`: `role` mentor or mentee, `label`,
  `answer_type`): a `text` question needs `max_length` (for example 500), and a `select` or
  `double_select` one needs `options` (`[{"label": "Engineering"}]`). **A new question is off the form
  until enabled:** send `enabled: true` to ask it straight away. `role` and `answer_type` are fixed at
  creation.
- `update-mentoring-program` changes only what you send. `published_at` with a past date publishes
  now; null takes the program back to a draft members no longer see. `manager_ids` replaces the whole
  list, so send the full list. It also sets the mentor-list filters and card details
  (`search_filters`, `mentor_card`, `mentee_card`).
- `duplicate-mentoring-program` runs a program again (a new year, a new cohort): a draft in the same
  community or group, named "Copy of …" or the `name` you send, with the same mode, labels, form
  texts, mentee limit, program managers, cover picture, emails and sign-up questions. It has no
  mentors, mentees or matches.

Show the program's values (or the copy's name) and confirm before each create or update. Before an
update, keep the current values of each field you change (from `get-mentoring-program`, or
`list-mentoring-profile-questions` for a question) as the backup, and show old → new: a question's
`options` and a program's `manager_ids` are replaced whole. Send an `Idempotency-Key` with every
write so a retry is applied once. A program stays until removed in the back office.

**Answers on a profile.** On `create-mentoring-program-mentor`, `create-mentoring-program-mentee`
and their updates, `custom_attributes` is a list with one entry per question: its `id` (from
`list-mentoring-profile-questions`) and the value field of its type (`value_text`, `value_number`,
`value_date`, `value_boolean`, `value_choices`, `value_double_select`). A select answer is the
option's **label**, in a list even for one choice (`["Engineering"]`). An update changes only the
questions you send.

**Use the program's own labels.** `mentor_label` and `mentee_label` let a community rename these roles
(coach/participant, advisor/founder). If they are set, use them in your output rather than
"mentor/mentee".

## The two status vocabularies

These are different lists and they are easy to conflate:

**Relationship status:** `pending` (a mentee's request the mentor has not answered), `accepted`,
`declined`, `ended`. **There is no paused and no completed** on a relationship.

**Profile status** (mentors and mentees): `pending`, `active`, `paused`, `declined_can_reapply`,
`declined`, `ended`.

So pausing exists for a *person's profile*, not for a *pairing*. A paused mentor keeps their current
matches and takes no new ones. Worth saying out loud when an admin asks to "pause" something.

## Who gets an email

| Tool | Emails, unless `suppress_notifications: true` |
|---|---|
| `create-mentoring-program-relationship`, `bulk-create-mentoring-program-relationships` | Both members, that they were matched (a `pending` request emails the mentor; an ended import item, that it ended) |
| `accept-mentoring-program-relationship`, `reopen-mentoring-program-relationship` | Both members, that they were matched |
| `end-mentoring-program-relationship` | Both members, that it ended |
| `decline-mentoring-program-relationship` | No one |
| `create-mentoring-program-mentor` | The mentor, about the starting status (pending and paused email no one) |
| `create-mentoring-program-mentee`, `update-mentoring-program-*`, `pause-mentoring-program-*` | No one |
| `accept-mentoring-program-mentor` / `-mentee` | The member, that they were accepted |
| `decline-mentoring-program-mentor` | The mentor, and whether they may reapply |
| `end-mentoring-program-mentor` / `-mentee` | The member, and the other side of each match it ends |

A `created_at` in the past (importing history) sends no email. Each email is also governed by the
program's email switches (Play 7).

## Play 1 — Stalled matches (the highest-value one)

Unstarted matches are the biggest drop-off point in mentoring, and a nudge around day 30 recovers a
meaningful share of them.

1. `list-mentoring-program-relationships` with the program `id`, `status: ["accepted"]` and
   `limit: 100`.
2. Find pairs accepted more than 30 days ago, from `accepted_at`. A pair matched again after it ended
   carries the new date. If `accepted_at` is missing, fall back to `created_at` and say so.
3. Names come with each row: no other call is needed.
4. Report pair, days since acceptance, and who follows up (the program manager or the admin),
   longest-waiting first, capped at about ten.

In a `user_selected` program, also list `status: ["pending"]`: a request the mentor left unanswered
for weeks is a mentee waiting. The admin can answer it on the mentor's behalf (Play 3).

**Say what the data covers.** The tools return relationships and statuses; session logs and meeting
records are not part of them. So "no recorded activity" means "accepted a while ago and the status has
not moved": a proxy, not proof they never met. Say that rather than asserting the pair never
connected.

## Play 2 — The unmatched backlog

For an `admin_assigned` program, the queue is people with an active **profile** and no accepted
**relationship**.

1. **The count, in two calls:** `list-mentoring-program-mentees` with the program `id`,
   `status: ["active"]` and `limit: 1`, then the same with `relationship_status: ["accepted"]` added.
   The backlog is the first `pagination.total` minus the second.
2. **The names:** `list-mentoring-program-mentees` with `status: ["active"]`, keeping the rows whose
   `accepted_mentors_count` is 0. Each row has the name, and `status_changed_at` says since when the
   profile has been active.
3. Report the count and **how long they have been waiting**: a waiting applicant is the most
   perishable thing in the module.

Before proposing matches, read `list-mentoring-program-mentors` with `status: ["active"]`: each row
says `at_capacity` and `accepted_mentees_count` against the program's `maximum_mentees` (null means
no limit). A mentor at capacity is refused a new match, so do not suggest one.

## Play 3 — Creating a match, and changing one

**One match** (`admin_assigned`, or a direct match in a `user_selected` program):
`create-mentoring-program-relationship` with the program `id`, `mentor_id` and `mentee_id` (both
**profile** ids). It is matched (`accepted`) at once and both members are emailed. In a
`user_selected` program, `status: "pending"` instead sends the mentor a request to answer, with the
mentee's `application_message`. It is refused when a profile is not active (the mentee's too, in an
`admin_assigned` program), the mentor is at capacity, or the pair already has a relationship in any
status: then act on that one (reopen an ended match rather than creating a new one).

**Many matches** (a matching round, a list from a spreadsheet): `bulk-create-mentoring-program-relationships`,
up to 500 pairs per call, never a loop of single creates. Items apply in order and independently, so
one refused pair does not stop the others; read `failed_count` and `errors[]` and report each refused
pair by name. Two pairs for the same mentor can fill their capacity mid-batch, so check capacity
across the whole list first. The same tool imports a past program's history: each item's
`created_at` and, with `status: "ended"`, its `ended_at`; past dates send no email.

**Both profiles must already exist.** If someone has not applied, enrol them first
(`create-mentoring-program-mentor` / `create-mentoring-program-mentee` with their `user_id`). Take
that `user_id` from `list-mentoring-program-eligible-users` with the right `role`: it lists only
members who can be enrolled (active, activated account, the right to be a mentor or a mentee when
the community uses roles, in the group for a group's program, not yet enrolled in that role). A
member missing from it cannot be enrolled until the reason is fixed in the back office. Every
required question needs an answer.

Before creating, show the admin: both people **by name**, the program, the status, and **who will be
emailed**. Get an explicit yes: a match email lands in two real people's inboxes, and the match stays
until it is ended (`hivebrite-getting-started` Step 3 rule 1). Confirm a new profile the same way.

**Changing a match** is one tool per move, with the relationship's own `id` as `relationship_id`.
Before each, show the pair with its current → new status and keep the current status as the backup:

| Move | Tool | Works |
|---|---|---|
| Accept a request for the mentor | `accept-mentoring-program-relationship` | `user_selected`, from pending; refused if the mentor is at capacity |
| Decline a request for the mentor | `decline-mentoring-program-relationship` | `user_selected`, from pending; the mentee may ask again later |
| End a match, or withdraw a request | `end-mentoring-program-relationship` | From accepted in both modes, from pending in `user_selected`; frees a place under the mentor's limit |
| Match an ended pair again | `reopen-mentoring-program-relationship` | `admin_assigned`, from ended (in `user_selected` the mentee asks again) |

So in an `admin_assigned` program, ending a match can be reversed with a reopen; the history stays.
A match that reads `pending` in an `admin_assigned` program is handled in the back office.

**Say what `accepted` means.** A new match is live at once: the pair is matched and emailed. When the
admin wants to propose a pair first, agree it with both people outside the tool, then create the
match.

## Play 4 — Reviewing applications

Pending applications are the other waiting queue.

1. `list-mentoring-program-mentors` (and, for `admin_assigned`, `list-mentoring-program-mentees`)
   with `status: ["pending"]`: names, `created_at` (when they applied) and their form answers.
2. For each, the admin decides; show the person, the move and its email, then act:
   - accept: `accept-mentoring-program-mentor` / `accept-mentoring-program-mentee`
   - decline a mentor: `decline-mentoring-program-mentor`, with `can_reapply: true` if they may apply
     again (for example once a role is granted). Declining a mentee's application is done in the back
     office.
   - pause (a mentor taking a break, a mentee who cannot start yet): `pause-mentoring-program-mentor`
     / `pause-mentoring-program-mentee`; accept resumes the profile.
   - end someone leaving the program: `end-mentoring-program-mentor` / `end-mentoring-program-mentee`.
     **This also ends all their current matches and pending requests**, and emails the other side of
     each: list those matches and confirm them as part of the same yes. Accept brings the member back.
3. Keep each profile's current status as the backup before changing it.

## Play 5 — Recruiting mentors

Eligible members who completed a profile but are not mentors yet are a high-conversion segment.

1. `list-mentoring-program-eligible-users` with the program `id` and `role: "mentor"`: the members who
   can be enrolled as mentors and are not yet; `pagination.total` is how many.
2. Narrow with a completeness proxy (see `member-segmentation`), for example a non-empty
   `current_job.position` from `list-users`, matched on `user_id`.
3. Draft an invitation that references their actual experience and links to the program's mentor
   sign-up form (on the program, next to `program_url`), so they apply in one step.

**An empty eligible list means nobody holds the right.** Mentoring access is granted through
memberships or member roles ("can access", "can be a mentor", "can be a mentee"); when no role or
membership grants it, nobody can be a mentor however good a fit. That permission is set in the back
office.

Also relevant for the community's structure: **a group's program is visible only to members of that
group**, even to someone holding community-level mentoring permissions. If an admin wants outside
mentees, the answer is a community program (no `group_id`) with mentor eligibility restricted, not a
group program.

## Play 6 — Program health snapshot

Assemble from bounded calls, and label each figure with how you got it:

- Live counts: `get-mentoring-program` gives the active mentors, active mentees and running matches
  in one call
- Completed pairs: ended relationships whose `accepted_at` to `ended_at` span reached the program's
  planned length (agree that length with the admin); `ended_by` shows who ended the early ones
- Pending applications on each side: `status: ["pending"]` with `limit: 1`, `pagination.total`
- Backlog: active mentees with no accepted relationship, plus average wait (Play 2)
- Mentors at capacity: `at_capacity` on the active mentors
- Profiles on a break: `status: ["paused"]`

**Do not claim session counts or "% of mentees with at least one session".** The tools do not return
that data. If the admin asks, say so and where it is found, rather than substituting a proxy silently.

Lead the snapshot with the outcome: pairs that completed against the starting value, and the
mentee result the admin tracks ("11 of 18 pairs ran the full six months; 7 mentees changed role,
by the exit survey"), tagged *Member value*. Running pairs, backlog and wait time follow as the
signals that explain it. Keep the snapshot as the baseline and set a check-in (30 days, or the
program's end date), so the program manager can show whether the nudges and new matches moved it.

## Play 7 — The program's automatic emails

A program has one automatic email per event of its mode (14 for `user_selected`, 18 for
`admin_assigned`: matched, request received, profile accepted, ended...), each with its own switch
and wording.

1. `list-mentoring-program-emails` with the program `id`: each email's `id`, `email_type` (it reads
   as what happened, by whom, to whom, for example relationship matched by admin to mentee), `enabled`,
   `subject` and `content`.
2. **Rewording:** `update-mentoring-program-email` with the `email_id` and only what changes
   (`subject`, `content` as HTML). Emails are not translated: write them in the program's language.
3. **Switching several on or off:** `bulk-update-mentoring-program-emails`, one item per email with
   its own `enabled`; read `failed_count` and `errors[]`.

Show old → new and confirm; keep the current subject, content and switch of each email as the
backup. A switched-off email stays off for every member and admin of the program until switched on
again: to skip the emails of one import or one matching round, prefer `suppress_notifications: true`
on those calls.

## Rules

- **Profile ids, always.** The most common mistake in this module. Resolve, do not assume.
- **The program's `id` on every call.** Each call works inside one program.
- **One language per program.** Programs, questions and emails are not translated; for a multilingual
  community, agree with the admin which language the program uses.
- **Emails are on by default.** State who will be emailed before each write, and send
  `suppress_notifications: true` when the admin wants it silent.
- **Confirm every write.** Programs, questions, profiles, matches, status changes and emails are
  shown first and sent only after an explicit yes; keep the current values before an update, and
  send an `Idempotency-Key`.
- **Bulk first.** Several matches go through `bulk-create-mentoring-program-relationships`, several
  email switches through `bulk-update-mentoring-program-emails` (`hivebrite-getting-started` Step 3,
  rule 3). Profile enrolments and status changes have no bulk tool: confirm the list, then pace one
  call per person and say how many calls it takes.
- **Nudges and invitations in the admin's own name go through the User MCP.** When the admin posts
  a call for mentors or follows up with a pair **as themselves** in the community (a group post, a
  comment, a reply), use the User MCP `create-post` or `create-comment`, never the Admin MCP versions
  with their own `user_id`: those write in another member's name, and a wrong id publishes under the
  wrong person. Enrolling members and matching them stays on the Admin MCP: that is program
  management for others. If the User MCP is not connected, invite the admin to add the Hivebrite
  User connector for this same community, sign in with their own member login and ask again; draft
  the message meanwhile. If they can't or won't (or it isn't available on their community), do it
  through the Admin MCP under their own member account, as `hivebrite-getting-started` Step 2
  describes.
