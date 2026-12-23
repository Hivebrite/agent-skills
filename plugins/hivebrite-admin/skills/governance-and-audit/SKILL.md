---
name: governance-and-audit
description: Answer governance questions about a Hivebrite community — who did what and when, which admins hold which permissions, what is waiting for approval, and what was deleted — using the audit log, approvals queue, admin roster and roles. Use when the user asks who changed or deleted something, wants an audit trail, asks about admin permissions or roles, wants to clear the approvals queue, asks what AI or the MCP has done in their community, or needs evidence for a compliance or security question.
metadata:
  category: Data and governance
---

# Governance, audit and approvals

**Group admins:** call `get-me` before the first read; when it answers `admin_type: "group"`, the
audit log, the admin roster, roles and sign-up approvals are for the community's admins; a group
admin's calls here are refused, so suggest asking a community admin. Never retry a refused call or
reach the same data through another tool.

The governance tools are where an admin goes when something needs explaining or someone senior is
asking a question. Precision matters more than helpfulness here: "the log does not show that" is a
better answer than a confident guess about who deleted a member.

Answer in the names the admin sees in the back office: members, groups, organizations, custom
fields, opportunities, projects, even where the tools say `user`, `topic`, `company`,
`customizable_attribute`, `business_opportunity` or `venture`.

**Reviews and clean-ups start from the outcome.** When the admin wants a recurring governance
review (clearing the approvals queue, an admin roster audit, a check of what the assistant does
for the team), ask "How much time did we save the admin, and on what?" and agree the number:
admin hours saved per month on that work. Measure it as the recorded actions taken through the
assistant (the audit log, `surfaces: mcp_admin`, see below) times the minutes each takes in the
back office, agreed with the admin, and for approvals the days the oldest request has waited.
Record today's values (`hivebrite-getting-started`, "Outcome first, then proof"). Investigating
one incident or answering one question skips this.

## First, check access to the audit log

The audit log (`list-audit-logs`) is part of the **Audit log add-on**, available to communities that
have purchased it, and reading it also takes the admin's audit-log permission. Start any
who-did-what question with one small call (`page_size: 1`):

- **It answers:** the add-on is active, carry on below.
- **It is refused with "This feature is not enabled for this community"** (`403
  forbidden_entitlement`, with `required_entitlement: audit_log`): the add-on is not active on this
  community. Tell the admin plainly and suggest they ask their account manager about the Audit log
  add-on.
- **It is refused another way:** this admin's account may lack the audit-log permission. Suggest a
  colleague who holds it.

Without the audit log, most of this skill still works: the **approvals queue**, the **admin roster
and member roles**, **trusted domains**, **deleted members, experiences, educations and
organizations** (`list-deleted-records`), and the records themselves (each content list tool shows
what exists now, with its author and `created_at`). What needs the add-on is the who-changed-what
trail and the list of actions taken through an assistant.

## The audit log

`list-audit-logs` returns who did what, newest first: each record has the actor (type, id, email,
name), the action, the resource and its parent, the group it happened in, and the **surface** it came
from.

**Two constraints:**

1. **Page with a cursor.** Set `page_size` (1 to 100, default 50; 101 is refused), then pass the
   previous page's `end_cursor` as `after`; `has_next_page` tells you when to stop. A wide investigation is
   many pages, so filter tightly rather than paging. Start at 10–25: each record is small, but fifty
   of them is rarely what the question needs.
2. **Dates are ISO 8601**, like everywhere else: `created_at_from` and `created_at_until` take a date
   and time such as `2025-03-04T08:50:00Z`. Always send that full form. Text such as "last week" is
   refused, and an `until` before the `from` is refused ("invalid_date_range"), but a bare date and a
   slashed date such as `01/11/2025` are both accepted without an error, and how a slashed date is
   read (1 November or 11 January) is not shown.

Filters are **lists of values**; several values in one filter match any of them, and different
filters must all match: `actor_types` (user, admin, super_admin, system), `actor_ids`,
`actor_emails`, `actor_external_ids`, `actions`, `resource_types` with `resource_ids`,
`parent_types` / `parent_ids`, `group_ids`, `impersonator_ids`, `event_types`, `surfaces`.

**`resource_types` takes lowercase entity names, and an unknown one is refused** ("Unknown
resource_types value"). Accepted: `user` (members), `post`, `comment`, `forum_discussion`, `group`
(not `topic`), `news`, `network_event`, `admin_event`, `user_event` (there is no bare `event`),
`network_event_rsvp`, `admin_event_rsvp`, `company` (organizations), `membership`,
`mentoring_relationship`, `mentor_profile`, `customizable_attribute` (custom fields), `role`. Refused:
`topic`, and the types for membership plans and subscriptions, email campaigns, opportunities, media
files and donations. For those, filter by date, actions and surface instead and read the resource
type on each record.

**Actions are more than create, update and delete.** The log also holds reads ("read") and named
actions such as "login", "approve", "notify", "join_group", "show_profile", "search",
"search_people_directory", "ai_search_global", "menu_click", "join_waitlist" and "mint_token" (with
`event_type: custom_action`). Filter `actions` with these lowercase verbs. **For "what changed",
always pass `actions: create, update, delete, notify`** (and `approve` if approvals matter): member
reads and searches are logged too, and without a filter the first pages are all reads. Leaving
`notify` out drops every "member notified" write, which is a change too. With `surfaces` set to
`mcp_admin` alone you need no `actions` filter, since Admin MCP reads leave no record.

**A new entry can take up to a minute to appear.** If the admin asks about a change made seconds ago
and it is missing, wait and look again before saying it is not there.

## The surface — the most useful filter

The surface tells you **where** an action came from: `backoffice`, `frontoffice`, `mobile`,
`api_admin`, `api_user`, `system`, a communication channel (`email`, `whatsapp`, `slack`, `teams`,
`google_chat`, `discord`, `telegram`, `hivebrite_messaging`), and the two MCP surfaces.

**MCP-originated writes are tagged distinctly:** `mcp_admin` for the Admin MCP and `mcp_user` for
the User MCP. That is what makes "what has the AI done in my community?" a question you can start
from — filter `surfaces` to `mcp_admin` and `mcp_user` and you get the recorded actions taken
through an assistant, separable from back-office (`backoffice`) and API (`api_admin`) activity.

What the filter shows: Admin MCP writes and named actions (a "notify", for example) appear under
`mcp_admin`, and its plain **reads** (listing members, reading the log itself) leave no record. On the
User MCP, reads and searches are recorded too ("read", "search", "ai_search_global" under `mcp_user`),
so filter `actions` to create, update and delete there.

**Some Admin MCP writes are not recorded.** A few kinds of write made through the Admin MCP (a forum
discussion, a membership type, a subscription, an email campaign, an event) can leave no row, and
the list is not complete. So an empty `mcp_admin` result does not mean "the assistant did nothing".
Before giving that answer, check the log against a write you know happened (one the admin remembers,
or a record whose `created_at` and author you can read): if that write is missing too, that kind of
change is not recorded in the log, and you say so. Then check the records themselves (the list tool
for that content, newest first) rather than the log. "What has the assistant looked at" is not
answerable on the Admin MCP.

This comes up in two situations, and both deserve a straight answer:

- **A security or compliance review** asking what the MCP integration can and has done. Answer with
  the filtered log, and add the structural facts: MCP actions carry their own surface when they are
  recorded (not every Admin MCP write is, see above), and the Admin MCP exposes no delete tool
  except `remove-trusted-external-domain`. One more worth stating: disconnecting an assistant does
  not cut it off at once; its current access keeps working until it expires.
- **An admin who wants reassurance** after connecting an AI assistant. The filtered log shows what
  was recorded, attributed to their account. Say that some Admin MCP writes may not appear in it,
  and check the content itself for anything they want to confirm.

The impersonator on a record matters too (filter with `impersonator_ids`): it reveals actions taken
while impersonating a member, which explains many "but I didn't do that" questions.

## Investigating an incident

Work from the narrowest filter outwards:

1. **Know the record?** Filter `resource_types` + `resource_ids`. Fastest possible path.
2. **Know the person?** Filter `actor_ids` or `actor_emails`, with a tight date window.
3. **Know only roughly when?** Filter `created_at_from` / `created_at_until` plus `actions` (for
   example create, update and delete).
4. **Suspect a surface?** Add `surfaces`. On `mcp_admin`, an empty answer may be an unrecorded kind
   of write, not inactivity (see above).

Then report as a timeline: **when, who, from where, what changed**. Quote the record's details where
they show the before/after rather than paraphrasing them.

**A worked trail:** after a member update made through the assistant (`find-user` by email,
`get-user` to read the current values and keep them as the backup, then `update-user`, confirmed
with the admin first), `list-audit-logs` filtered on that member as the resource and
`surfaces: mcp_admin` shows the change, attributed to the admin, within about a minute. Use the same
check to show an admin exactly what an assistant changed.

**What the log does not tell you:** why someone did something, or anything from before the Audit log
add-on was activated on that community. Do not fill either gap with inference.

## Deleted records

`list-deleted-records` covers the "where did that member go?" class of question, and only for
**members, experiences, educations and organizations** (`item_types`). It names the admin who deleted
(`action_by`) and leaves it empty when someone other than an admin did. Anything else (a post, an
opportunity, a project) is not in it: the audit log filtered to `actions: delete` is the record for
those, when the add-on is active (a member deleting their own opportunity or project through the
User API appears in the log and not in `list-deleted-records`). The Admin MCP exposes no delete
tools (apart from removing a trusted domain), by design, so **anything deleted was deleted
elsewhere**: the back office, the API, the member themselves (members can delete their own stories
and forum discussions, including through the User MCP), or an automated process. With the audit
log, cross-reference the delete action to find who and from which surface.

## Approvals

The approvals queue is the only governance surface that is **blocking**: members are waiting on it.
Treat it as the highest-priority item in any briefing. It does not need the audit log add-on.

- `list-approvals` — pending by default, bounded `page_size`, cursor with `after`
- `get-approval` — one request; each list row already holds the full request
- `approve-approval` / `reject-approval`
- `link-approval` — attach the request to a member who already exists
- `archive-approval` — set it aside without a decision (final)
- `resend-approval-email` — an approved request whose person has not activated yet; every call sends an email
- `list-group-join-requests` and `approve-group-join-request` / `reject-group-join-request` /
  `archive-group-join-request` — the requests to join one group

**Never batch-approve on your own judgement.** Present the queue with what each request is, who from,
and how long it has been waiting, then take the admin's decision **one at a time**: name the request
and the decision ("approve Jane Doe's membership request, and send the activation email?") and act
only on an explicit yes. A decision is final: approving a membership or content request is a real
access grant, and a rejection is visible to the requester; neither can be reversed from the
assistant (see `hivebrite-getting-started`, Step 3 rule 1).

Put the oldest items first. A request waiting for a week needs attention before five from this
morning.

## Admins, roles and permissions

- `list-admins` / `get-admin` — the roster: name, email, `admin_type` (`network` for a global admin,
  `topic` for a group admin) and `managed_topic_ids` for group admins, plus the linked member
  account. `per_page` is capped at 25. Read the type from these two: `get-me` can return
  `admin_type: global` and, for a super admin, an id that is not on the roster (`get-admin` answers
  404). Find the signed-in admin by email in `list-admins` instead. `admin_type` and
  `managed_topic_ids` can disagree (a global admin with groups listed, a group admin with none):
  report both.
- `list-roles` / `get-role` — the **member** roles (the default one is "Member"), not admin
  permission sets.

**New admins are global admins.** `create-admin` takes a name, an email, an optional SSO
identifier and linked member, and nothing else: every admin it creates is a **network-wide** admin,
with no group scope or permission set. Say so before creating one, and set a narrower scope or
permissions in the back office afterwards. For a security review, this is worth stating.

**Admin permissions are managed in the back office.** Neither `list-admins` nor `get-admin` returns
which back-office rights an admin holds. Through the assistant you can say who is a global admin and
who manages which group; "who can export members" or "who can send email campaigns" is answered in
the back office's admin settings. Say so rather than inferring rights from a name or a role.
- `list-trusted-external-domains` — plus `add-trusted-external-domain` and
  `remove-trusted-external-domain`, the one delete tool on the Admin MCP. Show the domain and ask
  before adding or removing one.

Useful audits:

- **Admins who have not signed in recently** — take the linked member ids from `list-admins`
  (`user.id`) and make one `list-users` call with `user_ids` set to them and `visited_since`: the
  ones missing from the answer have not signed in to the community since. Two limits to state: many
  admin accounts have no linked member (`user.id` empty) and cannot be checked this way, and
  back-office sign-ins are not in the audit log either (admins have no "login" records).
  Dormant admin accounts holding live permissions are a real risk.
- **Access concentration** — who holds network-wide access versus group-scoped (`admin_type`).
- **Group-admin overload** — see `group-management`.

**Two points to state plainly:**

**Which modules and add-ons a community has is not readable here.** There is no feature or plan
tool. So when a tool is refused, "the module or add-on is not active" and "this admin lacks the
permission" can look the same. Say both are possible (the audit log is the exception: its refusal
names the missing add-on) and point to the account manager or the back office, rather than guessing.

**Field-level data-access restrictions are not applied to tool answers.** Where an admin *role* is
configured to hide certain member fields, the tools return them anyway, so a scoped admin can see
more through the assistant than the back office shows them. On a community with strict field-level
data policies this is a finding to report to whoever asks the governance question.

## Closing a review

Lead with the time saved for the admin team (*Admin gain*), against the starting value: "about 6
hours this month: 140 approvals and member updates through the assistant at about 2.5 minutes
each; oldest pending request down from 9 days to 1". Say how it was counted, and that it is a
floor: some Admin MCP writes are not recorded, and the log covers only the window searched. Then
the findings (dormant admin accounts, access concentration), each with a decision, and a check-in
date. Without the Audit log add-on, count the work done in the conversation instead and say so.

## Rules

- **Check audit log access first**, with one `page_size: 1` call; when the refusal names the
  `required_entitlement: audit_log`, say the Audit log add-on is not active, suggest the account
  manager, and carry on with the parts that work without it.
- **ISO dates and a cursor in the audit log:** `created_at_from` / `created_at_until`, `page_size`
  up to 100, `after` from the previous page's `end_cursor`.
- **Quote the log, do not summarize it away.** For governance answers, the raw entry is the evidence.
- **Absence of a record is not evidence of absence** — the log starts when the add-on was activated,
  some Admin MCP writes are not recorded, and entries take up to a minute. Say which window you
  actually searched.
- **One approval at a time**, with the admin's explicit decision on each; confirm before adding or
  removing a trusted domain.
- **Answer MCP-scope questions directly.** Recorded MCP actions carry the `mcp_admin` or `mcp_user`
  surface, though some Admin MCP writes leave no row (check against a known write); the only delete
  is removing a trusted domain; permissions are enforced on the MCP path.
- **"What changed" means `actions: create, update, delete, notify`**, or reads fill the first pages
  and notifications are missed.
