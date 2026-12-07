---
name: membership-growth
description: Grow and protect paid membership in a Hivebrite community — catch members lapsing before renewal, find free members worth upgrading, audit plan sprawl, and record subscriptions on a member's behalf. Use when the user asks about renewals, expiring memberships, auto-renewal, membership churn, upgrading free members, membership plans or tiers, subscription revenue, or wants to add or cancel a subscription for someone or move members to another plan.
metadata:
  category: Engage and grow
---

# Growing and protecting paid membership

Most membership churn is **passive** — people forget to renew rather than deciding to leave. That
single fact shapes this whole skill: the value is in reaching people *before* the expiry date, not
in reporting on it afterwards. Answer in the names the admin sees: memberships (plans and
subscriptions, not belonging to a group), members, groups (`topic` in the tools), community.

**Before a renewal drive, an upgrade push or a plan review**, ask "How many members do we need to
keep this year, and who is at risk?" The outcome number is the **renewal rate and the membership
revenue kept**, against the same period last year. Record today's value: the subscriptions due in
the window and their revenue (`hivebrite-getting-started`, "Outcome first, then proof"). Recording,
cancelling or moving one member's subscription skips this.

## Before you write anything: two things to know

**1. Cancelling stops the renewal, not the access.** `cancel-membership-subscription` sets
`canceled_at` and turns off renewal; the member keeps access until `expires_at`, which does not
change, whatever the tool's description says about "immediate". Ending a membership immediately (a
duplicate or a refund) is done in the back office. Say this before cancelling, and get an explicit
yes.

**2. Admin-created subscriptions are never recurring.** A subscription you create via
`create-membership-subscription` will not auto-renew, regardless of the plan's periodicity. If the
admin expects the member to renew automatically, say plainly that it will not, and that recurring
setup requires the member to subscribe themselves. A subscription created this way comes back with
`is_recurring: false` and `created_by_admin: true`.

## The data you have

| Tool | Returns | Filters |
|---|---|---|
| `list-membership-subscriptions` | user, membership_type, payment_option, `expires_at`, `canceled_at`, `is_recurring` | `parent` (`network` for the community, `topic` for a group, or `all`), `parent_id`, `user_id`, `updated_since` |
| `list-membership-types` | id, name, description, currency, periodicity, price, `recurring_mode` — **no subscriber count** | `parent`, `parent_id`, `updated_since` |
| `list-membership-payment-options` | per plan (path `id`): each option's name, price (as text), currency, periodicity, `recurring_mode`, `is_active` | — |

**There is no `state` or `status` field on a subscription.** So "expiring soon" and "active" are not
filters you can ask for — you derive them yourself from `expires_at` and `canceled_at`. Fetch with
`per_page` of 25 at most (a larger page is refused), then filter locally on the dates.

**`expires_at` can be `null`**. A null expiry is a subscription with no end
date — it is **not** expiring, and it must not fall into a "lapsing soon" bucket through a careless
date comparison. Treat null as perpetual, count it separately, and mention it if the community has many.

The response also carries useful fields: **`created_by_admin`** (which confirms whether a
subscription was recorded by staff rather than purchased), `number_of_admin_renewals`,
`number_of_user_renewals`, `payment_method`, and `manual_transactions_ids`.

And note the tool returns **ids, not embedded objects** — `user_id`, `membership_type_id`,
`payment_option_id`. Names take one `list-users` call on `user_ids`, and `list-membership-types` for the plans.

**"Add each member's expiry date to this list."** Read the subscriptions once for the whole
community (`list-membership-subscriptions`, `per_page: 25`, page by page; `pagination.total` says how
many pages first), then match on `user_id` locally. Per member, keep the latest `expires_at`, and when one of their rows has a null `expires_at` that
row wins (no end date outlasts any date); mark it
"will not renew" when that row has `canceled_at` set (access still runs to the date), write "no end
date" for a null expiry, and "no membership" when no row matches. Never call it once per member with `user_id`: a list of 500 members becomes 500
calls. If the community holds far more subscriptions than the list has members (more than about
10 pages), say so and agree the cost first. For a list of 25 members or fewer, resolve the names
with one `list-users` call on `user_ids`.

**`is_recurring` is the auto-renewal flag.** It is the most important field in the renewal workflow:
a subscription expiring soon *with* recurring on will renew itself; one *without* it will simply
lapse. Only the second group needs a human. If a response does not carry `is_recurring`, say that
auto-renewal status is unknown for those rows rather than counting them as lapsing.

## Play 1 — Renewal risk (the highest-value one)

The segment that matters: **expiring in the next 30 days AND `is_recurring` false**.

1. `list-membership-subscriptions` with `per_page` of 25 at most, then filter locally for
   `expires_at` inside the next 30 days and `canceled_at` empty.
2. Drop anyone with `is_recurring: true` — they renew themselves. Mentioning them dilutes the list.
3. Join `list-membership-types` for the plan name, and take the price from the subscription's
   `payment_option_id` in `list-membership-payment-options` (one call per plan, not per member), so
   the admin knows what is at stake per person.
4. Cross-reference activity in **one** call: `list-users` with the lapsing members' ids as
   `user_ids`, `visited_since` set to the date you choose, `per_page: 25`, and no
   `advanced_search_query` (it would drop both filters). It returns, with names and emails, only the
   members seen since that date; everyone else on the list was not. Split the list in two:
   - **Engaged: remind** (seen recently) — a reminder to renew is enough.
   - **Dormant: personal call** — **a high-paying member who has gone quiet before renewal is
     the single most recoverable churn signal there is** — worth a real person, not a template.

Present each list as: member, plan, price, expiry date, last seen. Sort by revenue, and give the
**total revenue at risk** at the top. If some rows carry no `is_recurring`, list them apart as
"auto-renewal unknown" rather than in either group. Record the count and the revenue at risk as
the starting value, and set the check-in for the day after the last expiry date: how many renewed,
and how much of the revenue was kept.

Then offer the outreach, and say up front how it goes out (see `comms-and-campaigns`): you draft
the message, put the segment on a user list after a yes on its title and count, and send the email
campaign to it after a separate, explicit yes.

## Play 2 — Free members worth upgrading

The best upgrade message is not "become a member", it is "you came to three events this year — here
is what you would unlock". So build the segment from **behaviour**, not from plan status alone.

1. Members on a free plan (price 0 in `list-membership-payment-options`) or with no subscription
   at all: the inverse of the paid subscriber list.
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
paid subscription.

## Play 3 — Entry-payment members who never arrived

Members who **paid before they ever saw the community** and never signed in are an onboarding gap,
not a motivation problem. The `member-onboarding` skill runs this play: days since payment, a
three-step welcome, and a personal call for anyone silent 14 days or more.

## Play 4 — Paying members who went quiet

High-value plans whose members stopped coming, before the renewal date makes it urgent.

1. From one subscription walk, keep current rows (`canceled_at` empty, `expires_at` in the future
   or null) on the plans the admin calls high-value (or the top price band).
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

Quarterly hygiene, read-only. `list-membership-types` does **not** return a subscriber count, so
count per plan yourself: page `list-membership-subscriptions` (`per_page` 25) once and tally
`membership_type_id`, leaving out rows with `canceled_at` set or `expires_at` in the past. Say how
many subscriptions you read; on a large community, offer to check only the plans the admin
suspects. Per plan, show:

- **Subscribers** (current rows)
- **Purchases in the last 6 months**: rows whose `created_at` falls in the window.
- **Price and duration**, from `list-membership-payment-options` (`periodicity`)
- Currency, and any **duplicate**: the same duration at different prices, or the same price at
  different durations

Recommend per plan: **keep**, **merge** (name the plan it merges into and the subscribers it moves),
or **retire** (with the members affected). Nothing is changed here: moving members is the
"Moving members between plans" step below, and retiring a plan is done in the back office.

**Close on the outcome:** the number of plans today and after the recommendations, and the
subscribers and yearly revenue they carry (that revenue must not drop when plans merge). Tag it
*Admin gain* (fewer plans to run) and *Organization outcome* (revenue kept), and set the check-in
for a month after the back-office changes: every moved subscriber still subscribed, the revenue
unchanged.

**Watch out for deactivated currencies:** a plan priced in a currency that has been deactivated in
the community produces a generic "Sorry, an error occurred" at checkout, with nothing in the plan
itself to explain why. If you spot an unusual currency, flag it for the admin to verify.

## Recording a subscription for a member

`create-membership-subscription` — body under `subscription`. Required: `user_id`,
`membership_type_id`, `payment_method_type`.

`payment_method_type` is an enum: `cash`, `card`, `check`, `direct_debit`, `bank_transfer`,
`external_institution`, `sepa_debit`, `ideal`, `bancontact`. Ask which one rather than defaulting —
it is what the finance record will say.

Optional: `payment_option_id`, `expires_at`, `notes`, and `send_confirmation_email: true` to email
the member a confirmation (ask the admin whether they want it).

Discover ids first with `list-membership-types` and `list-membership-payment-options`. Confirm the
member, plan name, price and expiry back to the admin before creating, and **restate that it will not
auto-renew**. The subscription is final from the assistant: it stays until removed in the back
office (`hivebrite-getting-started` Step 3 rule 1).

## Cancelling

`cancel-membership-subscription` — path `id`, body under `subscription` with `user_id` (which must
match the subscription owner). Add `send_email: true` to tell the member by email; leave it out to
cancel silently. The answer is empty on success: confirm with `list-membership-subscriptions`
filtered on `user_id`, where `canceled_at` is now set and `expires_at` keeps its old date. Leave such rows out of any "expiring" list.

Before cancelling: state the member's name, the plan, that renewal stops but access runs until
`expires_at` (give the date), that ending access sooner is a back-office step, and whether the member
will be emailed. Get an explicit yes. Treat it as final: `renew-membership-subscription` on a
cancelled subscription clears `canceled_at`, but it also adds a period and changes the renewal
count and notes (see "Renewing"), so it is not a clean undo. Say so rather than offering it as one.

## Renewing

`renew-membership-subscription` — path `id`, body under `subscription` with `user_id` (the
subscription owner) and optional `notes`. It changes the **same subscription**:

- `expires_at` moves on by one period of the plan (one year later on a yearly plan);
- `number_of_admin_renewals` goes up by one;
- `notes` is replaced by what you send, and cleared when you send none: carry the old notes over
  if they matter;
- a cancelled subscription is cancelled no longer (`canceled_at` is cleared).

It takes no payment and creates no receipt and no transaction. When the member paid outside Hivebrite,
log it afterwards with `create-manual-transaction` (the `finance-and-reconciliation` skill). A
subscription with no `expires_at` is lifelong and cannot be renewed. Before renewing, show the
member, the plan, the current and new `expires_at`, the notes that will be kept, and whether the
subscription is currently cancelled; save those values in a local backup and get a yes.

## Creating a plan

`create-membership-type` (body under `type`; `currency`, `periodicity` and `price` required) also
creates a **default payment option** for the new plan. Read it with
`list-membership-payment-options` before adding any with `create-membership-payment-option`, so the
plan does not end up with two options at the same price and duration. Show the plan and its
options and confirm before each create; a plan stays until removed in the back office.

## Moving members between plans

"Move everyone on the old plan to the new one" is a cancel plus a create for each member. There is
no bulk tool for either, so it is two calls a member, and both writes are permanent.

1. **Read once.** Page `list-membership-subscriptions` once and keep the rows on the old plan
   (`membership_type_id`) with `canceled_at` empty. Never call it once per member with `user_id`.
   Join names with one `list-users` call per 25 members, filtered on `user_ids`.
2. **Dry run.** Show the list: member, old plan and its expiry date, new plan and its expiry.
   Restate that cancelling the old plan only stops its renewal (the member holds both plans until
   the old one expires), that the new subscription will not auto-renew, and
   whether either step emails the member (`send_email` on the cancel, `send_confirmation_email` on
   the create; usually leave both off for a migration). Save the current subscriptions (id,
   `user_id`, `membership_type_id`, `expires_at`) to a local CSV or JSON backup and tell the admin
   where it is. Get an explicit yes.
3. **Agree the cost and the batches.** Say how many calls it will take (two a member) and work in
   batches the admin agrees (for example 25 members), checking each batch before the next.
4. **For each member:** `create-membership-subscription` on the new plan first, carrying the old
   `expires_at` over if the admin wants to keep the paid-up period, then
   `cancel-membership-subscription` on the old one. Creating first means a failure never leaves a
   member with no plan. The create answer is the new subscription: do not read it back.
5. **Check once at the end**, not per member: one `list-membership-subscriptions` pass with
   `updated_since` set to the start of the run shows every new and cancelled row.
6. Pace the calls (about 150 a minute per person at most). On "Too many requests", stop, wait about
   a minute and continue; never retry in a loop.

## Reporting

- **Headline the outcome.** Lead with the renewal rate and the revenue kept against the starting
  value and last year ("renewed 31 of 40, £9,800 of £11,200 kept; 72% at this point last year"),
  tagged *Organization outcome*, with the next check-in date. Reminders sent, opens or event
  registrations along the way are supporting signals.
- **Money at risk, not member counts.** "£4,200 across 14 lapsing subscriptions" lands; "14 members
  expiring" does not.
- **Separate will-lapse from will-renew.** Only the non-recurring group is actionable.
- **Give each row one action** — personal message, call, or let it lapse.
- **Say what you derived locally.** Since expiry status is not a server-side filter, be explicit
  that you fetched and filtered on dates, and over what page size.
