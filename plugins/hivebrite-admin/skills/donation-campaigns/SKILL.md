---
name: donation-campaigns
description: Run Hivebrite fundraising through the MCP — track campaign progress against goal, find lapsed and major donors worth reactivating, find engaged donors, spot funds falling short with time running out, and manage recurring donations including mass cancellation. Use when the user asks about donations, donors, giving, fundraising, campaigns or funds, renewal appeals, major gifts, recurring payments, or campaign performance.
metadata:
  category: Events and programs
---

# Donations and fundraising

**Group admins:** call `get-me` before the first read; when it answers `admin_type: "group"`,
donations are managed by the community's admins; a group admin's donation calls are refused, so
suggest asking a community admin. Never retry a refused call or reach the same data through another
tool.

## The model, first

Getting these two words the wrong way round makes every answer confusing:

- A **fund** is the pocket the money goes into (the Athletics Fund, the Scholarship Fund).
- A **campaign** is what donors give *through* (a "Winter Sports" appeal, a "Spring Semester" drive).

Several campaigns can point at one fund. How many campaigns can run live at once, and how many funds
a campaign can span, **depends on the community's Donations tier** — basic allows one live campaign
on one fund; higher tiers allow many. So if an admin cannot publish a second campaign, the tier is the
likely reason. The tools don't return the tier; suggest checking it with their Hivebrite contact.

Answer in the names the admin sees: donation campaigns and funds, members, custom fields
(`customizable_attributes` in the tools), community.

**Before a campaign push, a donor drive or a progress review**, ask "What do we need to raise, for
what, and by when?" The outcome numbers are **funds raised against the goal** (paid orders, per
currency) and **returning donors** (donors this period who also gave in an earlier one), never the
number of gifts. Record today's values (`hivebrite-getting-started`, "Outcome first, then proof").
Recording one gift or fixing one order skips this.

## How the tools behave

**`list-donation-campaigns`** — returns id, title, slug, currency, `goal_amount`, `minimum_amount`,
`status`, `recurring_mode`, dates, linked funds. **The only filter is `updated_since`** — there is no
status filter, so filter locally.

Worth knowing:

- **`goal_amount` is a string** (`"250000.0"`). Convert before any arithmetic or comparison.
- **`fund_ids` is often `[]`** — campaigns exist with no fund linked. So do not assume you can trace a
  campaign to a fund; check, and say so if the link is missing.
- Also returns `amounts[]` (the preset donation buttons), `ask_for_tax_number`, `enable_dedication`,
  `public`, `discarded_at`, and two image fields (`background_image`, `card_image`), each with
  several links (signed links for a campaign's own images, default paths otherwise).
- **Use `per_page: 3–5`.** Each campaign is a wide object and the image links add to it, so a small
  page is enough for a progress review. (Every `per_page` in this module is capped at 25; a larger
  page is refused.)
- `status` is a string (`"published"`), and `recurring_mode` too (`"no_recurring"`).
- **No start or end date.** Neither
  `list-donation-campaigns` nor `get-donation-campaign` returns a campaign start or end date, only
  `created_at` / `updated_at`. Funds do carry `start_date` / `end_date`, so use the linked fund's
  dates when there is one, and otherwise ask the admin for the deadline.

**Donations at membership checkout:** `list-membership-donation-campaigns` lists the campaigns
offered when members buy a membership, with `total_raised` and `donations_count`; they are set up
with the membership settings (`membership-growth`). Don't add that total to an order total, which
may already count the same gifts.

**`list-donation-funds`** — returns id, external_id, title, description, dates, `campaign_ids`,
`network_category_id`, `payment_account_id`. **No currency, goal, raised, or status on the fund
object** — so fund-level progress has to be assembled from campaign goals and gifts.

**`list-donation-gifts`** — the individual fund and amount lines inside orders (id, `fund_id`,
`amount`, `order_id`, `user_id`). It filters by `fund_ids`, `campaign_ids`, `order_ids`, `user_ids`
and `updated_since`, so "how much has the Scholarship Fund raised" is a `fund_ids` query summed
directly. A gift carries no payment status: check its order's `payment_status` before counting it
as raised. Read-only; gifts are created with their order.

**`list-donation-orders`** — the workhorse. Two things to watch:

1. **`campaign_ids` is a list of campaign ids** (for example `[101, 102]`), numbers in a list. It also
   filters by **`user_ids`** (a list) and `updated_since`, and the filters combine: `user_ids` plus
   `campaign_ids` with `per_page: 1` answers "has this donor given to this campaign?" in one call
   from `pagination.total`. There is **no
   `payment_status` filter**, so paid-only totals mean reading every page.
2. **The payload is heavy.** Each order carries a nested `billing_address` object, a full `currency`
   object, `customizable_attributes`, dedication fields, gift ids and a receipt id. Two orders is
   already a substantial response (about 1 KB per order, so a page of 25 is about 25 KB). **Keep
   `per_page` at 25 or below**, and lower for wide sweeps.

Custom fields on an order (`customizable_attributes`) come back with **internal keys** —
`{"_d3f5805e_Alohomora_33914": null}` rather than the field's label. Do not try to parse a
human-readable label out of them; if the admin needs custom-field values, say this tool returns
internal keys rather than the fields' labels.

Each order carries the donor's `firstname`, `lastname` and `email`, so a donor list needs no
`get-user` calls. `payment_status` can be `refunded`, which is not revenue either.

Useful order fields: `amount`, `payment_status`, `campaign_id`, `user_id`, `recurring_payment_enabled`,
`lifelong_payment_enabled`, `recurring_payments_left`, `periodicity`, `created_at`,
`in_honor_of` / `in_memory_of` / `on_behalf_of`, `dedication_title`, `promotion_code`, `tax_number`.
The order's submitted_by field does not tell staff-recorded orders from donor ones (its type reads empty), so ask
the admin which orders were entered by hand rather than inferring it.

`periodicity` returns `"none"` for one-off gifts, alongside the recurring values (`week`,
`two_weeks`, `month`, `three_months`, `six_months`, `year`).

## Play 1 — Campaign progress and the final push

1. `list-donation-campaigns`, filter locally to live campaigns, note `goal_amount`. For the end
   date, read the linked fund (`list-donation-funds` with `campaign_ids`) or ask the admin: the
   campaign itself has none.
2. `list-donation-orders` with `campaign_ids` as a list of ids, `per_page` ≤ 25, and
   sum `amount` for orders with `payment_status: "paid"`.
3. Compute progress against goal and days remaining.

**Flag campaigns below 50% of target with under 14 days left** — that is where a final push actually
moves the number. Draft an urgency message per campaign, and record the amount raised today so a
follow-up check after the push shows what it brought in. Report each campaign as raised against
goal with the deadline ("€38,400 of €60,000, 64%, 9 days left"), and the push's result the same way
at the check-in; the number of gifts is a supporting signal.

If summing orders would take many pages, say so before starting. The choice is paging (about 25 KB a
page) or a back-office export: ask the admin above about 8 pages. Do not silently sum one page and
present it as the campaign total.

## Play 2 — Lapsed donors (often the warmest segment)

Last year's donors are the best source of this year's gifts.

1. `list-donation-orders` for the prior period's campaign(s).
2. `list-donation-orders` for the current period.
3. Diff by `user_id`: gave then, has not given now. To check a short list of donors instead of
   paging the current campaign, `list-donation-orders` with `user_ids` and the current
   `campaign_ids` returns the overlap directly.
4. Names and emails come with each order: no `get-user` call is needed.

Then draft a **personalized renewal appeal** referencing what they gave to — the campaign name and,
where present, their `dedication_title` or whether it was `in_memory_of` someone. That detail is the
whole appeal; a generic ask to a lapsed donor performs like a cold one.

The same diff gives the **returning-donor count**: donors in both periods, over last period's
donors. Record it with the lapsed list, and at the check-in report how many lapsed donors gave
again and what they gave, against that starting value.

## Play 3 — Lapsed major donors

Often the highest value per contact. Donors who gave above a threshold in any single year
but have not given for two or more years.

They already know the organization — the barrier is re-engagement, not acquisition. Report each with
their historic peak amount, the year, and what it funded. These warrant a call, not an email, and it
is worth saying so.

**Note:** amounts arrive as strings (`"400.0"`). Convert before comparing, and state the currency —
`list-donation-orders` can span currencies, and summing across them without saying so produces a
misleading number.

## Play 4 — Engaged donors

Members who are both **engaged** and **have given** in the last 12 months. Most platforms treat
engagement and giving as separate worlds; combining them surfaces a segment that responds far better
to major-gift asks than either list alone.

Intersect `list-engagement-rankings` (`scope: "Network"`, with `start_date` + `end_date` together)
against donor `user_id`s from `list-donation-orders`, excluding admins and staff. Remember rankings
return no names — join only the overlap.

## Play 5 — Recurring donations, including mass cancellation

**Ending a campaign does not cancel its recurring payments.** They are tied to subscription records
and keep charging. So when an admin closes a campaign, recurring gifts against it need explicit
handling, and the assistant can switch them off across the whole campaign in one reviewed pass.

`update-donation-order` — path `id`, body under `order`, setting
**`recurring_payment_enabled: false`**.

Before running a batch:

1. List the affected orders — `campaign_ids` as a list of ids, filtered locally to
   `recurring_payment_enabled: true`.
2. **Show the admin the full list**: donor name, amount, periodicity, and `recurring_payments_left`.
3. State the total recurring revenue being stopped.
4. **Save a backup** of those orders (order id, `recurring_payment_enabled`, `periodicity`,
   `recurring_payments_left`) to a local CSV or JSON file and tell the admin where it is.
5. Say it is final from the assistant: there is no undo, so never promise a donor that a stopped
   recurring gift can be restarted (`hivebrite-getting-started` Step 3 rule 1).
6. Get explicit confirmation, then update **one order at a time** (there is no bulk tool for
   orders), reporting progress. Start with a few, check them with the admin, then continue.

Switching recurring off also resets the order's
`periodicity` to `"none"` and leaves `recurring_payments_left` as it was. So take the periodicity
for your report from the list you showed the admin, not from the order afterwards.

**Treat `amount` as fixed after creation.** An
`amount` sent to `update-donation-order` is accepted on the order, but its gift line keeps the old
amount, so order totals and fund totals (from `list-donation-gifts`) stop agreeing. Do not send it.
To change a donation's amount, the order has to be removed in the back office and recreated.

Other editable fields: donor identity, `billing_address`, `periodicity`, `customizable_attributes`,
dedication fields, `promotion_code`, `tax_number`.

**Recording a donation by hand** (`create-donation-order`, for a gift received outside Hivebrite): show the
donor, amount, fund or campaign and status, and confirm first; the order stays until removed in the
back office. Always include the donor's `user_id` (an existing member, from `find-user`), as well as
their first name, last name and email. Without `user_id` the order is refused. It does not create a receipt
(`receipt_id` stays null). Send `send_confirmation_email: false` unless the donor should get the
confirmation email. A `payment_status` of `paid` and a recurring schedule (`recurring_payment_enabled`,
`periodicity`, `recurring_payments_left`) are all accepted. Two fields need a different route:

- **Billing address:** create the order without `billing_address` (sending it on create is refused
  with a server error and nothing is saved), then add it with `update-donation-order`, which accepts
  it. Confirm both writes together.
- **"In memory of" / "in honor of":** the `in_memory_of` flag is not saved from the assistant, on
  create or on update (it reads back `false`), while `dedication_title` is kept. Record the
  dedication in `dedication_title` and tell the admin the "in memory of" box is ticked in the back
  office.

**Check that a campaign's recurring setting was saved.** `recurring_mode: "simple_recurring"` sent to
`create-donation-campaign` or `update-donation-campaign` can come back as `"no_recurring"` with no
error. Check the mode in the write's answer; if it did not change, recurring donations are probably
not enabled for the community, which is a back-office setting. As with any campaign write, show the
values and confirm first, and keep the campaign's current values before an update.

## Play 6 — Next year's appeal from last year's campaign

`duplicate-donation-campaign` (the source campaign's `id`, nothing else) copies a campaign into a
new **draft**, with its description, background image, categories and linked funds. It answers with
the copy. The copy's slug is derived from its title, so give the copy its own title and slug at once
with `update-donation-campaign`, then set the goal and amounts for this year. Show the copy's values
and the changes, and confirm before the update; publishing it is a separate, confirmed status change.
Last year's campaign stays as it is, so its results remain the baseline for Play 1 and Play 2.

## Play 7 — Attribution

`promotion_code` on an order records which marketing push drove the gift — populated when the donor
arrives via a campaign URL carrying parameters. So "which email drove donations?" is answerable when
the team used tagged URLs, and **cannot be traced when they did not**. Check whether the field is
populated before promising the analysis.

## Rules

- **Headline the outcome.** A report or a play ends on funds raised against the goal and returning
  donors, against the starting values, tagged *Organization outcome*, with a check-in date (the
  deadline, or two weeks after the push). Gift counts, email opens and page visits are supporting
  signals, never the result.
- **Never move money.** Payments and refunds are processed in the back office and Stripe. From the
  assistant, payment status can be read and recurring can be switched off.
- **State the currency on every figure**, and never sum across currencies silently.
- **`payment_status` matters.** Summing unpaid or cancelled orders inflates the total. Filter to paid.
- **Donor data is sensitive.** Give names and amounts to the admin who asked; do not put donor amounts
  into anything that gets published.
- **Confirm and back up before any recurring change.** These are live payment instructions against
  real cards.
