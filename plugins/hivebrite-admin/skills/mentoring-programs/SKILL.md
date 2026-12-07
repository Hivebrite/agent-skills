---
name: mentoring-programs
description: Run Hivebrite mentoring programs — spot stalled matches that never got started, clear the unmatched-mentee backlog, create matches in admin-match programs, recruit new mentors from eligible members, and report program health. Use when the user asks about mentoring, mentors or mentees, matches or pairings, a mentoring program's health or backlog, stuck or inactive pairs, or wants to match people or invite mentors.
metadata:
  category: Events and programs
---

# Mentoring programs

Two things about this module shape every workflow. Answer in the names the admin sees: mentoring
programs, members, groups (`topic` in the tools), community, and the program's own labels for
mentors and mentees.

**Before setting up a program, a matching round or a health review**, ask "What should a mentee be
able to do after the program?" (land a first job, change sector, launch a project). The outcome
numbers are **matches that completed** and **the result for the mentee**, never matches created.
The tools have no `completed` status and no mentee results: count pairs that ran their agreed
length (accepted, then terminated at or after the planned end, from `status_transition_dates`),
and agree with the admin where the mentee result comes from (an end-of-program survey, a custom
field on the profile). Record today's values (`hivebrite-getting-started`, "Outcome first, then
proof"). Creating one match skips this.

**1. Everything requires a `program_id`.** There is no community-wide view of mentors, mentees or
relationships. Start with `list-mentoring-programs`, pick the program, then work inside it.

**2. Mentor and mentee ids are PROFILE ids, not user ids.** `list-mentoring-relationships` returns
`mentor_id` and `mentee_id` that are **mentoring-profile** ids — distinct from the person's `user_id`
*and* distinct from the relationship's own `id`. Three different numbers for one pairing. Passing a
`user_id` where a profile id is expected either errors or silently matches the wrong person, so
keep the mapping straight. On profile rows the profile id is in a field named `mentor_id` or
`mentee_id` (there is no plain `id`), next to `user_id` and `name`.

**Relationships already carry the names.** Each relationship row returns mentor_name,
mentee_name, mentor_user_id and mentee_user_id as well as the profile ids, plus `status_transition_dates` (when it was accepted, terminated...). So a report on
pairs needs no profile lookups and no `get-user` calls.

## Discovering programs

`list-mentoring-programs` — filters nest under a `program` object:

- `program[parent_type]` — `"Network"` or `"Topics::Topic"` (note the literal namespace form)
- `program[parent_id]` — the group id, when scoped to a group
- `program[modes][]` — `"user_match"` or `"admin_match"`
- `program[published]` — true / false

Returns id, name, `mode`, `mentor_label`, `mentee_label`, `parent_type`, `parent_id`, `manager_ids`,
`maximum_mentees`, and `published_at` (**null means unpublished/draft**).

**The mode determines what you can usefully do:**

| Mode | How matching works | Your role |
|---|---|---|
| `user_match` | Mentees apply directly to mentors | Monitor and unblock. Do not create matches — the members drive it. |
| `admin_match` | Both sides apply; admins create the matches | Creating matches is the core job. |

**A program's mode cannot be changed after creation.** If an admin is setting up a new program,
settle this before creating anything.

## Setting up a program

- `create-mentoring-program` (body under `program`; `mode` and `name` required). Leave
  `published_at` out and the program is a draft; publishing is a later, confirmed
  `update-mentoring-program` with `published_at`. `manager_ids` takes **admin** ids (from
  `list-admins`), not member ids.
- **Profile custom fields** (`create-mentoring-customizable-attribute`, with `program_id`,
  `customizable_type` for the mentor or mentee form, `type` and `display_name`): a Text field also
  needs `text_size` (for example 500), or it is refused with "Text size can't be blank".
- `duplicate-mentoring-program` makes an unpublished copy named "Copy of …" with the same mode,
  labels and profile custom fields; profiles and matches are not copied. Rename it with
  `update-mentoring-program`.

Show the program's values (or the copy and its new name) and confirm before each create or update;
a program stays until removed in the back office.

**Custom field values on a profile.** On `create-mentor-profile`, `create-mentee-profile` and their
updates, `customizable_attributes` is keyed by each field's generated `name` (read it with
`list-mentoring-customizable-attributes`), not its display name. A Select value goes in a list, even
for a single choice (`["Engineering"]`): a plain text value is accepted but not saved. Check the
value in the answer.

**Use the program's own labels.** `mentor_label` and `mentee_label` let a community rename these roles
(coach/participant, advisor/founder). If they are set, use them in your output rather than
"mentor/mentee".

## The two status vocabularies

These are different enums and they are easy to conflate:

**Relationship status** — `pending`, `accepted`, `rejected`, `terminated`.
**There is no `on_pause` and no `completed`** on a relationship.

**Mentor profile status** — `accepted`, `pending`, `on_pause`, `rejected_can_reapply`,
`rejected_cannot_reapply`, `terminated`.

So `on_pause` exists for a *person's profile* but not for a *pairing*. A mentor taking a break is a
profile-status change; it does not pause their existing relationships. Worth saying out loud when an
admin asks to "pause" something.

## Play 1 — Stalled matches (the highest-value one)

Unstarted matches are the biggest drop-off point in mentoring, and a nudge around day 30 recovers a
meaningful share of them.

1. `list-mentoring-relationships` with `program_id` and `filters[statuses][]: ["accepted"]`.
2. Find pairs accepted more than 30 days ago, using `status_transition_dates.accepted`. It can be
   missing (pairs created already accepted, or imported): fall back to `created_at` and say so. A
   pair that was ended and restarted shows both an accepted and a terminated date; the accepted
   date is the restart.
3. Names come with each row (mentor_name, mentee_name): no other call is needed.
4. Report pair, days since acceptance, and who follows up (the program manager or the admin),
   longest-waiting first, capped at about ten.

**Say what the data covers.** The tools return relationships and statuses; session logs and meeting
records are not part of them. So "no recorded activity" means "accepted a while ago and the status has
not moved" — a proxy, not proof they never met. Say that rather than asserting the pair never
connected.

## Play 2 — The unmatched backlog

For an `admin_match` program, the queue is people with an accepted **profile** and no accepted
**relationship**.

1. **The count, in two calls:** `list-mentee-profiles` with `program_id`,
   `filters[statuses][]: ["accepted"]` and `per_page: 1`, then the same with
   `filters[relationship_statuses][]: ["accepted"]` added. The backlog is the first
   `pagination.total` minus the second.
2. **The names:** `list-mentee-profiles` with `filters[statuses][]: ["accepted"]` (it returns each
   mentee's name and acceptance date), minus the `mentee_id`s in `list-mentoring-relationships`
   with `filters[statuses][]: ["accepted"]`.
3. Report the count and **how long they have been waiting** — a waiting applicant is the most
   perishable thing in the module.

Check `maximum_mentees` on the program before proposing matches (`null` means no limit): a mentor at
capacity should not be suggested. Mentor profile rows carry accepted_mentees_count, so capacity is
one comparison per mentor.

## Play 3 — Creating a match

Only for `admin_match` programs.

`create-mentoring-relationship` — root `program_id`, body under `relationship`:

- `mentor_id` — the mentor **PROFILE** id
- `mentee_id` — the mentee **PROFILE** id
- `status` — required, and always `accepted` in an admin-match program: `pending` is refused there
  ("A relationship cannot be pending in a program where an admin assigns mentors")
- `send_notification: true` to email both parties (leave it out or `false` for no email)
- `application_message` — optional context

**Both profiles must already exist.** If someone has not applied, create the profile first
(`create-mentor-profile` / `create-mentee-profile`, with `send_notification: false` unless the admin
wants the welcome email). Two checks apply:

- A mentor must have activated their account: otherwise the answer is "This user has not activated
  their account." Activated means the member has confirmed their account (`confirmed_at` set on
  the user), not `is_active`: a member created by an admin is active but not yet activated. Ask the
  admin to get them to activate. A mentee profile has no such check.
- `create-mentee-profile` works **only in admin-match programs** ("This endpoint is only available
  for Admin Match programs"). In a user-match program mentees apply themselves in the community.

Before creating, show the admin: both people **by name**, the program, the status you will set, and
**whether notifications will fire**. Get an explicit yes — a match notification lands in two real
people's inboxes, and the match is final from the assistant: it stays until changed or removed in
the back office (`hivebrite-getting-started` Step 3 rule 1). Confirm a new profile the same way.

**Status changes afterwards follow fixed transitions** (`update-mentoring-relationship`, with the
relationship's own id and `program_id`). Before an update, show the pair with its current → new
status and keep the current values (relationship id, status) as a backup:

- In an **admin-match** program the only moves are accepted to terminated and terminated back to
  accepted. So ending a match there can be reversed (the ending message stays on the match).
  Accepted to rejected is refused ("Status Transition from accepted to rejected is not possible").
  An older match that reads `pending` in an admin-match program is managed in the back office:
  updates to it from the assistant are refused.
- In a **user-match** program a pending match can become accepted, rejected or terminated, and an
  accepted match can become terminated, which is final.

Either way, `terminated` is the closest thing to an undo, and it is visible to both.

**Say what `accepted` means.** In an admin-match program a new match is live at once: the pair is
matched, and emailed if `send_notification` is on. When the admin wants to propose a pair first,
agree it with both people outside the tool, then create the match.

## Play 4 — Recruiting mentors

Eligible members who completed a profile but are not enrolled in any program are a high-conversion
segment for growth.

1. `list-users` with a completeness proxy (see `member-segmentation`) — for example a non-empty
   `current_job.position`.
2. Exclude anyone already holding a profile in the program.
3. Keep only members who have activated their account: a member who has not activated their account cannot be made a mentor.
4. Draft an invitation that references their actual experience.

Note the eligibility constraint to warn the admin about: **mentoring access is granted via
memberships or user roles** ("can access", "can be a mentor", "can be a mentee"), so a member without
the right permission cannot apply however good a fit they are. That permission is set in the back
office.

Also relevant for the community's structure: **group-level programs are visible only to members of
that group**, even to someone holding community-level mentoring permissions. If an admin wants
outside mentees, the answer is a community-level program (`Network`) with mentor eligibility
restricted — not a group program.

## Play 5 — Program health snapshot

Assemble from bounded calls, and label each figure with how you got it:

- Completed pairs — terminated relationships whose accepted-to-terminated span reached the
  program's planned length (agree that length with the admin)
- Running pairs — relationships with status `accepted`
- Pending applications on each side — profiles with status `pending`
- Backlog — accepted mentees with no accepted relationship, plus average wait
- Mentors at capacity — each mentor profile's accepted_mentees_count against the program's
  `maximum_mentees`
- Mentors on pause — profile status `on_pause`

**Do not claim session counts or "% of mentees with at least one session".** The tools do not return
that data. If the admin asks, say so and where it is found, rather than substituting a proxy silently.

Lead the snapshot with the outcome: pairs that completed against the starting value, and the
mentee result the admin tracks ("11 of 18 pairs ran the full six months; 7 mentees changed role,
by the exit survey"), tagged *Member value*. Running pairs, backlog and wait time follow as the
signals that explain it. Keep the snapshot as the baseline and set a check-in (30 days, or the
program's end date), so the program manager can show whether the nudges and new matches moved it.

## Rules

- **Profile ids, always.** The most common mistake in this module. Resolve, do not assume.
- **`program_id` on every call.** Each call works inside one program.
- **One language per program.** A mentoring program is written in one language; for a multilingual
  community, agree with the admin which language the program copy uses.
- **Notifications are real emails.** Always state whether you will send `send_notification: true`
  before writing.
- **Confirm every write.** Profiles, matches and status changes are shown first and sent only after
  an explicit yes; keep the current status before an update.
- **Nudges and invitations in the admin's own name go through the User MCP.** When the admin posts
  a call for mentors or follows up with a pair **as themselves** in the community (a group post, a
  comment, a reply), use the User MCP `create-post` or `create-comment`, never the Admin MCP versions
  with their own `user_id`: those write in another member's name, and a wrong id publishes under the
  wrong person. Creating profiles and relationships for members stays on the Admin MCP: that is
  program management for others. If the User MCP is not connected, invite the admin to add the
  Hivebrite User connector for this same community, sign in with their own member login and ask
  again; draft the message meanwhile. If they can't or won't (or it isn't available on their
  community), do it through the Admin MCP under their own member account, as
  `hivebrite-getting-started` Step 2 describes.