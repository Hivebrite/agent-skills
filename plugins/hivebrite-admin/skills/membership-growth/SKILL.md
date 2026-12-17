---
name: membership-growth
description: Grow and protect paid membership in a Hivebrite community — catch members lapsing before renewal, find free members worth upgrading, audit plan sprawl, and add, renew, cancel, end or move a member's membership. Use when the user asks about renewals, expiring memberships, auto-renewal, failed renewal payments, membership churn, upgrading free members, membership plans or tiers, membership revenue, renewal reminder emails, or wants to add or cancel a membership (subscription) for someone or move members to another plan.
metadata:
  category: Engage and grow
---

# Growing and protecting paid membership

Most membership churn is **passive** — people forget to renew rather than deciding to leave. That
single fact shapes this whole skill: the value is in reaching people *before* the expiry date, not
in reporting on it afterwards. Answer in the names the admin sees: membership types (plans), a
member's memberships (what admins may call subscriptions; not belonging to a group), members,
groups (`topic` in some tools), community.

**Before a renewal drive, an upgrade push or a plan review**, ask "How many members do we need to
keep this year, and who is at risk?" The outcome number is the **renewal rate and the membership
revenue kept**, against the same period last year. Record today's value: the memberships due in
the window and their revenue (`hivebrite-getting-started`, "Outcome first, then proof"). Adding,
renewing, cancelling or moving one member's membership skips this.

## Before you write anything: four things to know

**1. Cancel, terminate and update do different things.** `cancel-membership` stops the renewal:
the member keeps the membership and its rights until `expires_at`, which does not change.
`terminate-membership` ends it today and keeps the record with its dates and payments.
`update-membership` moves `expires_at` (or changes `notes`) and sends no email. Say which one you
are about to use, what it does to the end date, and get an explicit yes.

**2. Memberships added by an admin never renew by themselves.** `create-membership` gives a
membership with `recurring` false and `added_by_admin` true, whatever the plan allows, and charges
nothing. If the admin expects automatic renewal, say plainly that it will not happen and that
automatic renewal starts when the member buys the plan themselves.

**3. Most of these writes email the member by default.** `cancel-membership`,
`terminate-membership` and `renew-membership` send the member an email unless
`suppress_notifications` is true; `create-membership` emails only with `send_confirmation_email`
true; `update-membership` and manual payments email no one. Ask the admin which they want before
each write, and say it in the confirmation.

**4. Send an `Idempotency-Key` on every write.** Use a new value per intended write and the same
value when retrying it: a retried `renew-membership` then adds one period, not two, and a retried
`create-membership` returns the first membership.

## The data you have

| Tool | Returns | Filters and paging |
|---|---|---|
| `list-memberships` | `user_id`, `membership_type_id`, `payment_option_id`, `status`, `recurring`, `is_renewable`, `price`, `currency`, `payment_method_type`, `created_at`, `expires_at`, `cancelled_at`, `cancelled_by`, `added_by_admin`, `notes`, `total_paid` | `status` (one or more of `active`, `cancelled`, `expired`, `retry`), `user_id`, `membership_type_id`, `parent_scope` (`any`, `network`, `all_groups`), `group_ids`, `updated_after`. Pages with `page_size` (up to 100) and the `after` cursor |
| `list-membership-types` | the whole plan: name, description, `group_id`, `status` (draft or published), currency, `payment_options` (each option's id, name, price, duration, `recurring_mode`, `is_active`), `active_membership_count`, `has_memberships` | `parent_scope`, `group_ids`, `status`, `updated_after`. Pages with `limit` (up to 100) and `offset` |
| `list-membership-type-emails` | a plan's five automatic emails: confirmations and the three reminders, each with `enabled`, subject and `reminder_day` | the plan `id` |

**Status is a server-side filter; "expiring soon" is not.** `status` gives `active` (running and
renewing as set), `cancelled` (will not renew, runs until `expires_at`), `expired` and `retry` (an
automatic renewal payment failed and is being retried). The expiry window is yours to apply:
filter `expires_at` locally. Ids are strings. Page with `page_size` 100 and pass
`pagination.end_cursor` as `after` while `pagination.has_next_page` is true, keeping the same
filters; `pagination.total` gives the count first (`page_size: 1`).

**`expires_at` can be `null`**: a lifelong membership, **not** expiring. Keep it out of any
"lapsing soon" bucket, count it separately, and mention it if the community has many.

**Each row carries its own `price` and `currency`**, the amount the member bought it at, so revenue
at risk comes from the rows themselves, per currency. `total_paid` adds the online payments and the
ones recorded by hand. Names take one `list-users` call on `user_ids` (25 a call, as numbers); plan
names come from `list-membership-types`.

**When `meta.scoped_by_permission` is true**, the admin manages memberships in some groups only and
the list is not the whole community. Say so in the answer.

**"Add each member's expiry date to this list."** Read the memberships once for the whole
community (`list-memberships`, `page_size` 100, cursor by cursor; `pagination.total` says how many
pages first), then match on `user_id` locally. Per member, keep the latest `expires_at`, and when
one of their rows has a null `expires_at` that row wins (no end date outlasts any date); mark it
"will not renew" when that row's `status` is `cancelled` (access still runs to the date), write "no
end date" for a null expiry, and "no membership" when no row matches. Never call it once per member
with `user_id`: a list of 500 members becomes 500 calls. If the community holds far more memberships
than the list has members (more than about 10 pages), say so and agree the cost first.

**`recurring` is the auto-renewal flag.** It is the most important field in the renewal workflow:
a membership expiring soon *with* `recurring` true renews itself; one *without* it simply lapses.
Only the second group needs a person. If a row does not carry `recurring`, say that auto-renewal
status is unknown for it rather than counting it as lapsing.

## Play 1 — Renewal risk (the highest-value one)

The segment that matters: **expiring in the next 30 days AND `recurring` false**, plus the
**payments failing now**.

1. `list-memberships` with `status` [`active`] and `page_size` 100, then keep locally the rows with
   `expires_at` inside the next 30 days. Cancelled memberships are already out: their renewal was
   stopped on purpose (`cancelled_by` says by whom), and a reminder is not the answer for them.
2. Drop anyone with `recurring` true — they renew themselves. Mentioning them dilutes the list.
3. A second, small call: `list-memberships` with `status` [`retry`]. These members' automatic
   renewal payment failed and is being retried: usually an expired card. They need a short,
   practical message ("update your card"), not a renewal pitch, and they come first.
4. Revenue per row is its `price` in its `currency`; the plan name comes from
   `list-membership-types` (one call, `limit` 100).
5. Cross-reference activity in **one** call: `list-users` with the lapsing members' ids as
   `user_ids`, `visited_since` set to the date you choose, `per_page: 25`, and no
   `advanced_search_query` (it would drop both filters). It returns, with names and emails, only the
   members seen since that date; everyone else on the list was not. Split the list in two:
   - **Engaged: remind** (seen recently) — a reminder to renew is enough.
   - **Dormant: personal call** — **a high-paying member who has gone quiet before renewal is
     the most recoverable churn signal there is** — worth a real person, not a template.
6. Check `is_renewable` on the lapsing rows: when it is false, the member cannot renew by paying
   again yet (the plan's renewal window has not opened), so time the reminder for when it opens
   (`renewal_window_days` on the payment option, in `list-membership-types`).

Present each list as: member, plan, price and currency, expiry date, last seen. Sort by revenue,
and give the **total revenue at risk per currency** at the top. If some rows carry no `recurring`,
list them apart as "auto-renewal unknown". Record the count and the revenue at risk as the starting
value, and set the check-in for the day after the last expiry date: how many renewed, and how much
of the revenue was kept.

**Check the automatic reminders first.** Each plan sends its own reminders
(`membership_before_expiration_reminder`, `membership_after_expiration_reminder`,
`membership_renew_reminder`): read them with `list-membership-type-emails` for the plans on the
list, and report which are switched off and on which day each goes out (`reminder_day`). A plan
whose reminder is off explains part of the lapsing list, and fixing it helps every future renewal,
not only this drive. To switch one on, change its day or reword it, use
`update-membership-type-email` (the plan `id` and the email's `email_id`, only the fields that
change): show the current and new values, save the current subject, content, `enabled` and
`reminder_day` to a local backup file, and get a yes. It changes that plan's copy only; the
community's own templates, which new plans copy, are read with `list-membership-emails` and changed
with `update-membership-email` the same way.

Then offer the outreach, and say up front how it goes out (see `comms-and-campaigns`): you draft
the message, put the segment on a user list after a yes on its title and count, and send the email
campaign to it after a separate, explicit yes.

## Play 2 — Free members worth upgrading

The best upgrade message is not "become a member", it is "you came to three events this year — here
is what you would unlock". So build the segment from **behaviour**, not from plan status alone.

1. Members on a free plan (a payment option with no price, in `list-membership-types`, matched on
   the membership's `payment_option_id`) or with no membership at all: the inverse of the paid
   member list.
2. Keep those with **2 or more events or posts in the last 60 days**: event attendance
   (`list-event-attendees` over the window, paged with `limit` and `offset`; `list-event-rsvps`
   with `state: attending` for RSVP events) or posts (`list-posts` with `published_at.gt`).
   `list-content-comments` reads the comments of one post or article at a time, so use it only on a
   handful of posts, never to count everyone's comments.
3. For each, note **the specific thing they did**, and match it to the paid benefit it points to,
   from the paid plan's `description` in `list-membership-types` (ask the admin when the
   description does not list benefits): "three networking evenings" → member pricing on events.
4. Rank by that activity and keep **the 10 worth contacting first**, each with the behaviour, the
   benefit and one drafted message. Drafts only: the admin sends them.

Keep both sides bounded and say what window you used. This is an intersection done locally, so
scope it — recent joiners or one cluster (`sub_network` in the tools), not the whole member base.
The outcome number is upgrades: at the check-in (60 days on), count how many of the 10 now hold a
paid membership.

## Play 3 — Entry-payment members who never arrived

Members who **paid before they ever saw the community** and never signed in are an onboarding gap,
not a motivation problem. The `member-onboarding` skill runs this play: days since payment, a
three-step welcome, and a personal call for anyone silent 14 days or more.

## Play 4 — Paying members who went quiet

High-value plans whose members stopped coming, before the renewal date makes it urgent.

1. From one `list-memberships` walk with `status` [`active`, `retry`], keep the rows on the plans
   the admin calls high-value (or the top `price` band).
2. `list-users` with those ids as `user_ids` (25 a call), `visited_since` 45 days ago: whoever is
   **not** returned has not logged in for 45 days or more.
3. Upcoming bookings: `list-events` with `starts_after` today, then `list-event-bookings` and
   `list-event-rsvps` with those `event_ids`, matched on member ids locally. Drop anyone already
   booked.
4. For the rest (cap at the 10 highest-paying), what they used before going quiet:
   `list-event-attendees` with `member_id`, `list-posts` with `user_id`, `list-user-groups`.
   One call each per member, so say the cost (three calls a member) before starting.
5. Report member, plan, price, last event or post, and **one specific thing to reconnect them
   with** (the group they posted in has an event next month; the series they attended is back).
   Draft the message; the admin sends it.

## Play 5 — Plan audit

Quarterly hygiene, read-only. One `list-membership-types` call (`limit` 100, `parent_scope` `any`
to include the groups' plans) gives every plan with its options and `active_membership_count`
(members who hold it now, which can include cancelled memberships still running to their end). For
the rest, page `list-memberships` once (`page_size` 100) and tally per `membership_type_id`. Per
plan, show:

- **Current members**: rows with `status` `active` or `retry`, and apart the `cancelled` ones still
  running (leaving at their end date). Give `active_membership_count` next to your tally and say
  which you used.
- **Purchases in the last 6 months**: rows whose `created_at` falls in the window.
- **Price and duration** of each active payment option (`payment_options`: `price`, `duration`,
  `recurring_mode`), and whether the plan is a draft or published.
- Currency, and any **duplicate**: the same duration at different prices, or the same price at
  different durations; and options still offered (`is_active` true) that nobody bought.

Say how many memberships you read. Recommend per plan: **keep**, **merge** (name the plan it merges
into and the members it moves), or **retire** (with the members affected). Nothing is changed in
the audit itself; each recommendation is carried out afterwards, with its own confirmation:

- **Retire a plan**: `unpublish-membership-type` takes it off sale. Memberships already held are
  kept, run to their end and renew as before; nobody is notified and no money moves. Publish it
  again with `publish-membership-type` if needed. Deleting a plan is done in the back office, and
  only for a plan nobody ever held (`has_memberships` false).
- **Stop offering one price** of a plan: `update-membership-type` with that option's `id` and
  `is_active` false in `payment_options`. Options are never deleted.
- **Merge**: unpublish the old plan, then move its members ("Moving members between plans" below).

**Close on the outcome:** the number of plans today and after the recommendations, and the members
and yearly revenue they carry (that revenue must not drop when plans merge). Tag it *Admin gain*
(fewer plans to run) and *Organization outcome* (revenue kept), and set the check-in for a month
after the changes: every moved member still holding a membership, the revenue unchanged.

**Watch out for deactivated currencies:** a plan priced in a currency that has been deactivated in
the community produces a generic "Sorry, an error occurred" at checkout, with nothing in the plan
itself to explain why. If you spot an unusual currency, flag it for the admin to verify.

## Adding a membership for a member

`create-membership` with `user_id` (from `search-users`) and `membership_type_id` (from
`list-membership-types`; a draft plan works). Optional: `payment_option_id` (left out, the plan's
default option), `expires_at` (left out, one period of that option from today, or no end for a
lifelong option; when sent, it must be in the future), `payment_method_type`, `notes` (admins only)
and `send_confirmation_email` (false unless the admin wants the member emailed).

`payment_method_type` takes `cash`, `card`, `check`, `direct_debit`, `bank_transfer`,
`external_institution`, `sepa_debit`, `ideal` or `bancontact`. Ask which one rather than defaulting:
it is what the finance record will say.

Nothing is charged. When the member paid outside the platform, record that payment next with
`create-membership-manual-transaction` (the `finance-and-reconciliation` skill), so `total_paid`
tells the truth. A member who already holds a running, uncancelled membership of the plan is refused
(`membership_already_held`): check their rows in the dry run.

Confirm the member, plan, option and price, expiry date and whether they are emailed before
creating, and **restate that it will not auto-renew**. The membership stays until removed in the
back office (`hivebrite-getting-started` Step 3 rule 1).

## Cancelling or ending a membership

- **`cancel-membership`** (the membership `id`): renewal stops, access runs until `expires_at`.
  `status` becomes `cancelled`, `recurring` false; nothing is refunded. Refused for a membership
  already cancelled or already ended.
- **`terminate-membership`** (the membership `id`): ends it today, for a duplicate, a refund handled
  in the gateway, or before giving the member a different plan. `expires_at` becomes now and
  `status` `expired`; the record and its payments stay. Nothing is refunded. If the payment option
  has a grace period, the member keeps the rights until it ends.

Both email the member the cancellation unless `suppress_notifications` is true. Both answer with the
membership as saved: show its new `status` and `expires_at` from that answer, no read-back needed.

Before either: state the member's name, the plan, the current `expires_at` and what it becomes,
whether the member will be emailed, and save the membership's current values (`status`,
`expires_at`, `recurring`, `notes`) to a local backup. Get an explicit yes. Treat both as final. A
cancelled membership the member had bought with automatic renewal cannot be set to renew again from
the assistant: the member buys it again. For a cancelled one an admin added, `renew-membership`
clears the cancellation but adds a period; follow it with `update-membership` to put `expires_at`
back if the admin wants only the cancellation undone, and say both steps before starting.

## Renewing or changing the end date

- **`renew-membership`** (the membership `id`, optional `notes`): adds one period counted from the
  current `expires_at`, not from today, so a membership that ended long ago can still be in the past
  after one renewal. A cancellation is cleared. `notes`, when sent, replace the current ones;
  left out, they stay. The member gets the confirmation email unless `suppress_notifications` is
  true. Refused for a lifelong membership and for one bought with automatic renewal: move that
  one's end with `update-membership`.
- **`update-membership`** (the membership `id`, and only `expires_at` and/or `notes`): sets a new end
  date, which must be after today. On an expired membership a future date makes it active again
  until then; on a cancelled one it moves the end and it still does not renew. No email. Use it for
  a goodwill extension, a corrected date, or to line up a member's end date with the plan's cycle.

Neither takes a payment. When the member paid outside the platform, log it afterwards with
`create-membership-manual-transaction` (the `finance-and-reconciliation` skill). Before writing,
show the member, the plan, the current and new `expires_at`, the notes before and after, and
whether the membership is currently cancelled; save those values in a local backup and get a yes.
Send an `Idempotency-Key`, always on `renew-membership`.

## Creating and changing a plan

`create-membership-type` with `name` and `payment_options` (at least one, each with `name`,
`duration` (`{"kind": "fixed", "unit": "year", "count": 1}` or `{"kind": "lifelong"}`) and
optionally `price`, `recurring_mode` `never` or `always`, `renewal_window_days`,
`grace_period_days`). Optional on the plan: `description`, `currency`, `payment_account_id`
(needed before a paid plan can be published), `group_id` for a group's own plan (fixed at creation),
`permission_ids` (from `list-membership-type-permissions`, community plans only: what holding it
grants, as a role would), visibility (`listed_on_memberships_page`, `hidden_from_current_members`)
and `restrictions`. A community without the advanced membership options takes one payment option
per plan.

The plan is created as a **draft** only admins see, with its five automatic emails copied from the
community's. Review them with `list-membership-type-emails`, then `publish-membership-type` puts it
on sale: a plan missing something (a payment account for a paid option, a condition for a
restricted plan) is refused with the list of problems and stays a draft. Publishing notifies no one.

`update-membership-type` changes a plan: send only what changes. In `payment_options`, an item with
an option's `id` changes that option and an item without one adds an option; options left out are
kept. A new price, duration or currency applies to new purchases only. Read the plan with
`get-membership-type` first and save it to a local backup file.

Show the plan and its options and confirm before each create, publish or update; a plan stays until
removed in the back office.

## Moving members between plans

"Move everyone on the old plan to the new one" is a create plus an end for each member. There is
no bulk tool for either, so it is two calls a member, and both writes are permanent.

1. **Read once.** Page `list-memberships` once with `membership_type_id` set to the old plan and
   `status` [`active`, `retry`]. Never call it once per member with `user_id`. Join names with one
   `list-users` call per 25 members, filtered on `user_ids`. Leave out anyone who already holds the
   new plan.
2. **Dry run.** Show the list: member, old plan and its expiry date, new plan and its expiry.
   Agree with the admin how the old one ends: `terminate-membership` (ends today, so the member
   holds one plan; carry the old `expires_at` onto the new membership to keep the paid-up period)
   or `cancel-membership` (the old one runs to its date, so the member holds both until then).
   Restate that the new membership will not auto-renew, and whether either step emails the member
   (`send_confirmation_email` on the create, `suppress_notifications` on the end; for a migration
   usually no email, so `suppress_notifications` true). Save the current memberships (id,
   `user_id`, `membership_type_id`, `expires_at`, `status`, `notes`) to a local CSV or JSON backup
   and tell the admin where it is. Get an explicit yes.
3. **Agree the cost and the batches.** Say how many calls it will take (two a member) and work in
   batches the admin agrees (for example 25 members), checking each batch before the next.
4. **For each member:** `create-membership` on the new plan first, then `terminate-membership` or
   `cancel-membership` on the old one, each with its own `Idempotency-Key`. Creating first means a
   failure never leaves a member with no plan. Each answer is the membership as saved: do not read
   it back.
5. **Check once at the end**, not per member: one `list-memberships` pass with `updated_after` set
   to the start of the run shows every new and ended row.
6. Pace the calls (about 150 a minute per person at most). On "Too many requests", stop, wait about
   a minute and continue; never retry in a loop.

## Configuring the memberships page and checkout

These settings shape what members see when they buy, and each is now read and changed from the
assistant. Read first, show current → new, back up the current values, confirm, then write:

- **Settings**: `get-membership-settings` / `update-membership-settings` (whether the Memberships
  tab is published, online payment, multiple purchases, the page introduction, the success page;
  with `group_id`, a group's success page and admin notifications).
- **The form**: `list-membership-standard-fields` / `update-membership-standard-field` (ask for
  email, first and last name, and whether they are required) and `list-membership-questions` /
  `create-membership-question` / `update-membership-question` (ask an existing member profile custom
  field on the form, and require it or not; the custom field itself is created in the back office).
- **Add-ons and donations at checkout**: `list-membership-add-ons` / `create-membership-add-on` /
  `update-membership-add-on`, and `list-membership-donation-campaigns` /
  `create-membership-donation-campaign` / `update-membership-donation-campaign`. `total_raised` and
  `donations_count` on a campaign show what members gave at checkout. Add-ons also need the Events
  module and its add-ons option.

None of these notify anyone. A full spreadsheet of memberships, or of every item bought with them
(memberships, add-ons, donations), comes from `create-membership-export` with `kind` `memberships`
or `orders`: check it with `get-membership-export` until it is completed, then give the admin the
download link before it expires. An email goes out when the file is ready unless
`suppress_notifications` is true.

## Reporting

- **Headline the outcome.** Lead with the renewal rate and the revenue kept against the starting
  value and last year ("renewed 31 of 40, £9,800 of £11,200 kept; 72% at this point last year"),
  tagged *Organization outcome*, with the next check-in date. Reminders sent, opens or event
  registrations along the way are supporting signals.
- **Money at risk, not member counts.** "£4,200 across 14 lapsing memberships" lands; "14 members
  expiring" does not. Per currency, always.
- **Separate will-lapse from will-renew.** Only the non-recurring group, and the payments being
  retried, are actionable.
- **Give each row one action** — personal message, call, or let it lapse.
- **Say what you derived locally.** The expiry window is applied to the rows you read, so say which
  statuses you asked for and over how many rows.
