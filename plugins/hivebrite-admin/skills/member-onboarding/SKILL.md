---
name: member-onboarding
description: Get new Hivebrite members from signup to contributing — clear the join-request approval queue, find and rescue members who never activated their account, activate accounts directly, and run a first-week sequence that places newcomers in a relevant group. Use when the user asks about join requests, pending approvals, signups, activation, members who never logged in, welcoming or onboarding new members, or why someone cannot access the community.
metadata:
  category: Engage and grow
---

# Member onboarding

**Group admins:** call `get-me` before the first read; when it answers `admin_type: "group"`,
sign-up approvals, account activation and the member directory are for the community's admins. A
group admin can welcome newcomers into their own groups (`add-group-members`, with the group right
to add members). Never retry a refused call or reach the same data through another tool.

The funnel has three distinct leaks, and they need different fixes:

1. **Waiting for approval** — a request nobody actioned
2. **Approved but never activated** — an account that exists and was never used
3. **Activated but never engaged** — logged in once, joined nothing

Diagnose which one before proposing anything. They look similar in a member list and need
different fixes.

**Before an onboarding review or a welcome sequence**, ask "How quickly does a new member get
their first real value?" The outcome numbers are **days from joining to a first meaningful action**
(a group joined, from `joined_at` in `list-user-groups`; a first event attended or post made) and
**members still engaged after 90 days**: the cohort who joined 90 to 120 days ago (`confirmed_at`
`is_between`) with `last_seen_at` `is_in_last_n_days` 30, read from `pagination.total`. Record
today's values (`hivebrite-getting-started`, "Outcome first, then proof"). Approving one request or
activating one account skips this.

Answer in product names: members (`user` in the tools), groups (`topic`), clusters, email campaigns.
Every approval, invitation, group placement and send in this skill is a write and is final: confirm
each one with the admin first, showing who and how many (see `hivebrite-getting-started`, Step 3
rule 1).

## Leak 1 — The approval queue

`list-approvals` lists the **pending** requests by default; **`status`** (`pending` | `approved` |
`rejected` | `joined` | `linked` | `open_signup` | `manual_archived`, several allowed) lists others.
Page with `page_size` and the `after` cursor. Each row is the full request (profile fields,
`cluster_ids`, custom answers), so `get-approval` is rarely needed.

**This is the only blocking queue in the toolset.** Someone is waiting, and every day costs
enthusiasm. Report it first in any onboarding review, and **put the oldest first**: a request
waiting for a week needs attention before five from this morning.

Act with `approve-approval` / `reject-approval`, and `link-approval` where the request should attach to
an existing member record rather than create a new one. `archive-approval` sets a request aside
without a decision, for good. No email goes out unless the admin picks one (`send_email`: `default`
or `custom`): ask. For someone approved who never activated (`status: approved`),
`resend-approval-email` sends the approval email again; every call sends one.

**Never batch-approve on your own judgement.** Present each request with who it is and how long they
have waited, then take the admin's decision **one at a time**, acting only on an explicit yes for
that request. A decision is final: approval is a real access grant, and rejection is visible to the
requester.

If the queue is empty, say so plainly — it is a good result, not a missing answer.

This queue is **requests to join the community**. Requests to join a private group are not in it,
and they are reviewed in the back office (see `group-management`).

## Leak 2 — Created but never activated

**Usually the largest leak, and the easiest to miss.** It is common for about one record in ten to
have never been activated: **547 member records, 494 activated, say, is 53 members who exist and
have never activated.** That is a real, actionable segment that a total member count hides.

Find them with `list-users` and:

```json
{"conditions": [{"field": "confirmed_at", "operator": "is_empty"}]}
```

Set `per_page: 1` and read `pagination.total` for the count; page a small number to work the list.

**Do not confuse the two flags.** `confirmed_at` is account activation. `is_active` / `active` is the
admin's enable/disable switch. They are unrelated, and reporting one as the other gives a wrong
member count.

Now split the segment, because the right action differs. **No tool says whether an invitation was
ever sent** (neither `get-user` nor `list-users` carries it), so ask the admin how these members were added (an import without invitations, a
self-signup) and use `created_at` as the hint: a bulk of records created the same day is usually
an import.

- **Probably never invited** (imported quietly). → Send one: `notify-user` sends the community's
  invitation email (choose the address with `recipient_type`). It carries no message of your own.
  Confirm the list and its count with the admin first: it emails every member on it, and a sent
  email cannot be recalled.
- **Invited, never acted.** → A second, more personal nudge, from a person rather than the system.
- **Paid before joining** (an entry payment or membership recorded, still unactivated) → **the highest
  priority in this whole skill.** They showed intent with money and then stopped at activation.
  That is an onboarding step to fix, not a motivation problem, and it is very recoverable. See
  "Paid the entry fee, never signed in" below.

## Paid the entry fee, never signed in

Members who paid to join in the last N days (the admin picks N, for example 30) and never came in.

1. **Who paid:** `list-receipts` with `filter[product_type]: membership` and `created_since` N days
   ago gives the payer's `user_id` and the payment date (`created_at`). Memberships added by
   an admin may have no receipt: add `list-memberships` rows from the same window
   (`updated_after`, keeping rows whose `created_at` is in it; `added_by_admin` marks them).
2. **Who never signed in:** `list-users` with the advanced search `last_seen_at` `is_empty`
   (add `confirmed_at` `is_empty` or `is_not_empty` to split never-activated from activated), and
   match on those `user_id`s locally. Before contacting anyone, check `sign_in_count` in `get-user`:
   imported members can sign in with no last visit recorded.
3. **Report** member, plan, payment date and **days since payment**, oldest first. Flag anyone
   **silent 14 days or more for a personal call** from a person, not a template.
4. **Draft a three-step welcome**, each step driving one first action:
   - Day 0: activate and sign in (with `notify-user` to resend the invitation if they never
     activated).
   - Day 3: join one named group that fits their profile.
   - Day 7: register for one named upcoming event (`list-events` with `starts_after` today).

   Drafts only: show the text, the recipients and the count; the send follows the email campaign or
   push route in "A first-week sequence" below, after an explicit yes.

The outcome to record: how many of them sign in and take that first action, and in how many days,
checked again two weeks on.

## Activating an account directly

`activate-user` — path `id`, with an optional **`key`** of `external_id` | `previous_id` to look up by
an alternate identifier.

**It has prerequisites, and is refused if any is missing:**

- an **SSO identifier**
- a valid **`live_location`**
- **all required profile fields** populated

So `activate-user` fits communities that use SSO and have complete records. On a community without
SSO it is refused, and the invitation is the route to use. For members still to be imported, the
cheap win is to set `sso_identifier` and `live_location` in the import itself (see
`member-data-operations`), so they can be activated directly later.

**Check before calling**: `get-user` shows `sso_identifier` and `live_location`. When it is refused,
the error names the first missing prerequisite (for example "User
must have an SSO ID to be activated by admin"); pass that on rather than retrying. Use
`list-user-data-fields` to see which fields are required, and `get-user` to see what the member
actually has. Often the answer is: the member needs to activate through the normal
invitation flow, and what they need is the invitation resent.

## Leak 3 — Activated but never engaged

Members who confirmed and then did nothing. The first week decides whether someone becomes a
contributor or an occasional visitor, so this has a **short shelf life** — run it weekly on a recent cohort or not
at all.

Find them by combining activation with absence:

```json
{"conditions": [
  {"field": "confirmed_at", "operator": "is_not_empty"},
  {"field": "last_seen_at", "operator": "is_empty"}
]}
```

For recent joiners specifically, add `created_at` `is_in_last_n_days`.

Then the intervention that actually works — **get them into a group**:

1. `list-user-groups` per member to confirm they are in none (the answer lists no groups).
   Before contacting anyone from the "never signed in" list, check `sign_in_count` in `get-user`:
   imported members can have no last visit recorded and still sign in (a member can have hundreds
   of sign-ins and no last visit).
2. Read their profile — headline, job, interests, cluster.
3. Match against `list-groups` with `published: true` (the list otherwise includes drafts and test
   groups) and `limit: 10` or less: group rows are heavy and no field can be left out. Each row
   gives `member_count` but no activity, so ask the admin which groups are lively rather than
   guessing.
4. **Suggest two specific groups with a reason each.** "You mentioned product management — the PM
   Circle and the Founders group both have regular discussions" works; "join a group" does nothing.
5. `add-group-members` once the admin approves the list (each member, the group, and the count):
   one call per group, with the group's `id` and the members' `user_ids`. **The group's welcome email
   goes out by default** (`send_confirmation_email: true`); ask the admin, and send `false` to add
   them without an email. This stays on the Admin MCP because it places other members; a group the
   admin joins themselves is the User MCP `join-group`. Several groups take one call each.

Members in at least one group stay markedly longer than isolated members. This is the single
highest-leverage onboarding action available.

## A first-week sequence

When the admin wants something repeatable:

| Day | Action | Tool |
|---|---|---|
| 0 | Approve the request | `approve-approval` |
| 0 | Invitation | `notify_after_create: primary_email` (or another email field) on import, or `notify-user` to resend |
| 2 | Place them in two groups | `add-group-members`, one call per group (with the group welcome email) |
| 5 | Point at one upcoming event | `list-events`, then a push (`create-push-notification` with their `user_ids`) for app users |
| 7 | Resend the invitation if still unactivated | `notify-user` |

**`notify-user` resends the invitation email only.** It carries no welcome text, group suggestion
or event link, so never promise a personal message through it. For a written welcome: a push
reaches members with the mobile app, and a welcome email is an email campaign (`emailing`), drafted
with `create-emailing-campaign` and sent to a user list of the new members (see
`comms-and-campaigns`). Get a yes before creating the list (its title and the members on it) and another before each send.

**Direct messages and automatic welcomes are set up outside the assistant.** A direct message
from the admin's account is sent from the community, and an automatic message on sign-up is
configured in the back office. Draft the welcome text for the admin to use in either.

## Reporting the funnel

Lead with the outcome, then the funnel that explains it: "new members took 9 days to a first
action (14 last month); 61% of the March cohort still engaged at 90 days (54% at the start)",
tagged *Member value* (and *Organization outcome* for paid members kept), with the next check-in
date. Approvals, invitations and placements are supporting signals.

```markdown
## Onboarding funnel

| Stage | Count | Action |
|---|---|---|
| Pending approval | 4 | Oldest waiting 6 days — decide today |
| Created, never activated | 53 | 12 have a membership → priority |
| Activated, never signed in | 18 | Group placement |
| Activated, in no group | 31 | Two suggestions each |
```

State how each number was derived. "53 (`confirmed_at is_empty`, from `pagination.total`)" is
verifiable; "about 50 never-activated members" is not.

Keep the funnel and the two outcome numbers as the baseline and set a check-in in 30 days: days to
a first action and the 90-day figure, measured the same way, with how many of the 53 activated and
how many of last week's joiners are now in a group as the signals behind them.

## Rules

- **Approvals first.** It is the only queue where someone is actually waiting.
- **One approval at a time**, on the admin's explicit decision.
- **`confirmed_at` ≠ `is_active`.** Never report one as the other.
- **Paid-but-unactivated is the priority segment.** Money spent, value never received.
- **Check `activate-user` prerequisites** before calling; explain a refusal rather than retrying.
- **Confirm every write** (approval, invitation, placement, send): who, how many, and that it is
  final.
- **Group placement beats messaging.** A relevant group in week one outperforms any welcome email.
- **This work decays.** A two-month-old "new member" is not a new member. Say so if the admin is
  sitting on a stale list.
