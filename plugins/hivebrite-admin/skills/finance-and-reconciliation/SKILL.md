---
name: finance-and-reconciliation
description: Reconcile money across a Hivebrite community — receipts spanning events, memberships and donations in one view, unpaid or failed payments, outside Hivebrite cash and cheque payments logged as manual transactions, and the payment accounts revenue routes through. Use when the user asks about payments, receipts, revenue, reconciliation, unpaid or failed transactions, refunds, cash or cheque payments, invoices, or which Stripe or payment account something goes to.
metadata:
  category: Data and governance
---

# Finance and reconciliation

**Group admins:** call `get-me` before the first read; when it answers `admin_type: "group"`, a
group admin with the group right for payments reads their groups' receipts and payment accounts, and
with the memberships right their groups' memberships; donations and community-wide revenue are for
the community's admins. Every total is "in your groups". Never retry a refused call or reach the
same data through another tool.

Revenue arrives through three separate modules — events, memberships, donations — and admins are
usually asked about it as one number. `list-receipts` is the only place all three meet.

**Stated up front: money moves through the payment gateway and the back office.** Charges, refunds
and payment retries are done there. From the assistant you read payment records and log payments
received outside Hivebrite. Say so before an admin asks you to refund someone. Answer in the names the
admin sees: memberships (membership types, or plans, and members' memberships), events, donations,
members, community.

**Before a period review or a year-end report**, ask "What did the community bring in for the
organization this year?" The outcome number is **revenue generated through the community against its
cost**: completed payments per stream and per currency (Play 1), set against the cost the admin
gives (the Hivebrite subscription, staff time, events), which the tools do not hold. Record today's
value (`hivebrite-getting-started`, "Outcome first, then proof"). Chasing one payment, logging a
cheque or fixing a receipt skips this.

## `list-receipts` — the single cross-module view

Payment records tied to donation orders, memberships and event bookings.

- **`filter[product_type]`** — `event` | `membership` | `donation`. This is what makes it the
  reconciliation tool: same shape across all three revenue streams.
- **`created_since`** — the period filter.
- **`order`** — `receipt_number`, `total_excl_tax`, `created_at`, `payment_status`, `firstname`,
  `lastname`, `email`, `id`, `updated_at`. **Inverse convention**: bare name descending, `-` prefix
  ascending.

Returns id, `receipt_number`, payer identity (`firstname`, `lastname`, `email`, `user_id`),
`total_incl_tax` / `total_excl_tax` / vat_amount, `payment_status`, `external_id`,
`payment_account_id`, and receipt_items (each with `product_type`, for example `Event`, and
product_id). Things to know:

- **There is no currency on a receipt.** Take it from the source record (the donation order, the
  event ticket, the membership type) and say so; on a single-currency community, say which one.
- **Free tickets produce receipts at 0.0**, marked `paid`. Leave zero-value receipts out of revenue
  counts, or the number of "paid" receipts is inflated.
- **Not every payment has a receipt.** Receipts come from online checkout and from donations entered
  in the back office. Donations and memberships recorded from the assistant (with
  `create-donation-order`, `create-membership` or `create-membership-manual-transaction`) have no
  receipt, and donation orders can carry `receipt_id: null`: a community can have dozens of donation
  orders and `filter[product_type]: donation` still return 0 receipts. When a stream shows no or few
  receipts, count it from the module itself (`list-donation-orders`, `list-event-bookings`,
  `list-memberships`, whose rows carry `price`, `currency` and `total_paid`) and say which source
  each figure comes from, rather than reporting the receipt total as the stream's revenue.
- **Donations given at membership checkout** are kept with their campaign:
  `list-membership-donation-campaigns` gives each one's `total_raised` and `donations_count`, per
  currency. Report them apart from the community's other donation campaigns.

**Both tax figures are exposed.** Use `total_excl_tax` for revenue reporting and `total_incl_tax` for
what the payer was actually charged — and **say which one you used.** Mixing them across a period
produces a number nobody can reconcile against their accounts.

## Play 1 — Period reconciliation

1. `list-receipts` with `created_since`, paging with `page` and `per_page` (25 at most; a larger
   page is refused).
2. Split by `payment_status`. **Only completed payments count as revenue.**
3. Split by `filter[product_type]` — run it three times with `per_page: 1` first and read
   `pagination.total` for the counts, rather than classifying locally; it is cheaper and
   unambiguous. A stream at 0 may simply not issue receipts (see above).
4. Report per stream: count, total excl tax, total incl tax, currency.
5. Headline the total revenue per currency against the community's cost and the same period last
   year when the admin wants it ("€84,200 excl tax this year against €30,000 of cost; €71,500 last
   year"), tagged *Organization outcome*, and set the next check-in (the next quarter or year-end).
   Receipt counts are supporting detail.

**Never sum across currencies.** `list-currencies` shows what the community has enabled (for example
EUR and USD). A combined total across both is not a real figure — report per currency, always.

Amounts frequently arrive as **strings** (`"400.0"`) across the finance surface. Convert before
arithmetic and never string-concatenate a total.

## Play 2 — Unpaid and failed payments

The play with money attached. Sources by module:

- **Receipts** — filter locally on `payment_status`.
- **Donations** — `list-donation-orders` (`campaign_ids` is a list of campaign ids, for example
  `[101, 102]`). `payment_status` plus `recurring_payment_enabled`.
- **Events** — `list-event-bookings` carries `payment_status` (`paid` | `not_paid` | `refunded` |
  `cancelled` | `cancelled_by_admin`) and can filter on it directly; it pages with `limit` (up to
  100) and `offset`, not `per_page`. Pay-later is a legitimate event configuration
  (`payment_flow: pay_now_or_later` or `only_pay_later`, and `public_attendees_can_pay_later` for
  guests from public pages). A booking paid outside Hivebrite can be recorded as paid with
  `update-event-booking` (`payment_status` and a `payment` block); it records the state only.
  Confirm the booking and its current → new status first, and note the current status in a local
  backup. Bookings carry their `currency`, which receipts do not.

**Distinguish "pay later, as designed" from "payment failed".** An event configured for pay-later will
have unpaid bookings by intent; reporting those as failures wastes the admin's time chasing people who
have done nothing wrong. Check the event's `payment_flow` before flagging its bookings.

**Failed recurring donations do not retry automatically.** So an unpaid recurring gift stays unpaid
until someone acts — that makes it genuinely actionable, unlike a one-off failure that the donor may
already have retried.

## Play 3 — Logging outside Hivebrite payments

`create-membership-manual-transaction` records a cash, cheque or bank-transfer payment **on an
existing membership**, as the back office "Add a manual transaction" does.

Send the membership `id` (from `list-memberships`), **`amount`** (a decimal string such as `"25.00"`,
with no more decimals than the currency has), **`currency`** (the ISO code, which must be the
membership's own `currency` as `list-memberships` or `get-membership` returns it, otherwise it is
refused with `currency_mismatch`) and **`payment_method_type`**. Optional: `paid_at` (defaults to
now) and `notes`. Send an `Idempotency-Key`, so a retry does not record the payment twice.

- **The typical sequence is `renew-membership` then `create-membership-manual-transaction`** to log
  how the renewal was paid. Doing only the second leaves a payment against an unrenewed period.
  Renewing moves `expires_at` on by one period, counted from the current `expires_at`; send
  `suppress_notifications` true if the member should not get the confirmation email.
- **A lifelong membership (no `expires_at`) cannot be renewed**, nor can one bought with automatic
  renewal: change that one's end date with `update-membership`. A membership added with
  `create-membership` without `expires_at` gets one period of its payment option, so it can be
  renewed.
- **`payment_method_type`** takes `cash`, `card`, `check`, `direct_debit`, `bank_transfer`,
  `external_institution`, `sepa_debit`, `ideal` or `bancontact`. "Cheque" is `check`.
- A manual transaction does not create a receipt, charges nothing and emails no one. The
  membership's `total_paid` includes it from then on. Read a membership's manual payments with
  `list-membership-manual-transactions` (the membership `id`; each with `amount`, `currency`,
  `paid_at`, `payment_method_type` and `notes`): that list is the backup before any correction.
- **Correcting one: always resend the amount.** `update-manual-transaction` (the transaction `id`,
  and `manual_transaction_id` with the same value in the body, under `manual_transaction`) sets the
  amount to 0 when `price` is left out, even for a change to `notes` only. Send `price` with its
  current value on every update, and `currency_id` (the currency's id from `list-currencies`, not
  its code) and `payment_method_type` with theirs, then check the amount in the answer and in
  `list-membership-manual-transactions`.
- Use `notes` for the cheque number or transfer reference. It is the audit trail of a payment made
  outside Hivebrite.
- **Which memberships changed since the last reconciliation:** recording or correcting a manual
  payment moves the membership's `updated_at`, so `list-memberships` with `updated_after` set to
  the last run finds the ones to read again.

Before writing: confirm the member, the membership, the amount, the currency and the method back to
the admin, and for a renewal the current and new `expires_at` and whether the member is emailed.
Before a correction, save the transaction's current values to a local backup file. Both writes are
final from the assistant: a manual transaction stays as recorded, and removing one is done in the
back office (`hivebrite-getting-started` Step 3 rule 1).

**A full spreadsheet for the accountant:** `create-membership-export` with `kind` `orders` (one row
per item of the membership receipts: memberships, add-ons and donations) or `memberships` (one row
per membership). Confirm before starting it: an email goes out when the file is ready unless
`suppress_notifications` is true. Check it with `get-membership-export` until it is completed, then
give the admin the download link before it expires.

## Payment accounts

`list-payment-accounts` — id, name, `gateway` (the payment provider in lower case, such as
`stripe`) and whether it can charge again by itself; pages with `limit` and `offset`. With
`group_id` it lists the accounts that group can use (the ones open to all groups plus the ones made
available to it). `get-payment-account` adds `group_ids` (empty when the account is open to all
groups). The ids are text. Credentials are never returned, and **no currency field is on the
account.** A membership type cannot use a `touchnet` account.

Worth knowing structurally: **a donation fund must share the payment account of its campaign**, and
the Stripe account selected in donation settings is generally fixed once chosen. So "which account
does this money land in?" is a question with consequences. Read it, report it, and point to the back
office for changes.

`available_for_all_groups: false` means the account is scoped to some groups — relevant on
communities where groups (often called chapters) collect their own revenue.

## Play 4 — Receipts and records

`list-receipts` / `get-receipt` / `update-receipt` cover the record side, and receipt templates are
set in the module settings in the back office.

**Marking an offline payment as paid.** `update-receipt` changes a receipt's `payment_status`
(`paid`, `not_paid`, `pending`, `failed`, `canceled`) and its `external_id` (for example the
reference in the accounting system). Use it when a cheque or transfer arrived outside Hivebrite.
It records the status only; no money moves. The receipt `id` is sent as text. Show the receipt with
its current and new `payment_status` / `external_id`, save the current values to a local backup
file, and confirm with the admin first: only another update reverses it. An `external_id` that was
empty can be set back to an empty text, not to no value, so say that before adding a first
reference.

**For an event payment, update the booking, not the receipt.** Changing a booking's status with
`update-event-booking` also changes its receipt, but changing the receipt with `update-receipt`
leaves the booking as it was, so the two then disagree. Keep `update-receipt` for the `external_id`
and for receipts with no booking behind them. A receipt's product id is not the event id, so find
the booking from the event (`list-event-bookings-by-event`, whose rows carry `receipt_id`).

Useful checks: receipts with no linked order or membership (orphans), receipts where the payer name
is missing, and periods with a receipt count that does not match the transaction count.

**Watch out for blank names on donation receipts:** a receipt using a full-name variable comes out
blank when the donation was made from a public page by someone who is not a member, as there is no
member record to resolve. Using first-name and last-name variables separately avoids it. If an admin
reports blank names on receipts, that is the likely cause.

## Rules

- **Money moves in the back office and the gateway.** From the assistant: read, and log outside Hivebrite
  payments. Refunds, charges and retries are done in the back office and the gateway; say so
  immediately when asked.
- **Per currency, always.** Never a combined total.
- **Say which tax basis you used** — excl or incl. Every finance number needs it.
- **Only completed payments are revenue.** Pending and failed are a different report.
- **Amounts are strings.** Convert first.
- **Confirm every write, and back up before an update.** A logged transaction is a permanent
  financial record; a status change is reversed only by another update.
- **Finance data is sensitive.** Give it to the admin who asked; never put payer amounts into anything
  published.
