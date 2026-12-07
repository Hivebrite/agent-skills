# Event tool contracts

The parameter shapes of the event tools. Field names are the tools' technical ones; with the admin,
use the product names: groups (`group_ids`, `topic`), clusters (`sub_network_ids`), memberships
(`membership_type_ids`), members (`user`), the community (`network`).

When a tool's schema changes, trust the schema over this file — see "Before you rely on a tool" at
the bottom.

## Older field names and their current equivalents

Older notes and exports may use the names on the left; the tools take the ones on the right.

| Before | Now |
|---|---|
| Fields under a network_event object | **Flat** top-level fields; `id` for the record |
| registration_type | `participation_type` |
| location object + parent_id + topic_ids | `address` string + `venue`; `group_ids` + `creator_group_id` |
| network_category_ids | `category_ids` (from `list-event-categories`) |
| total_tickets, max_tickets_per_user, tickets_due_date | `total_capacity`, `maximum_per_person`, `registration_due_date` |
| users_can_cancel_participation, cancellation_deadline_for_users | `members_can_cancel_participation`, `cancellation_deadline_days` |
| visible_on_livefeed, pinned_to_live_feed | `visible_on_feed`, `pinned_to_feed` |
| Ticket fields under `ticket`: `number`, `price` float, a members-only flag | Flat: `quantity`, `price` text, `audience`; sales window `activation_date` / `due_date` (was expiry_date) |
| Publish by setting `published_at` | `publish-event` / `unpublish-event` |
| `link-event-ticket-customizable-attribute` | No separate tool: `ticket_ids` on the question |
| Cover / logo set in the back office only | Also through `presign-upload` + `blob_id` |
| RSVP `status` / participation_status | `state` (`attending` / `maybe`) and the check-in status |
| Attendee participation_status | the check-in status |
| `create-event-booking` `attendees` array | `items` per ticket type, each with `attendees` |

## Defaults on create-event

A draft created with only `title`, `description`, dates, `timezone` and both confirmation emails
set to `false` comes back with:

| Field | Value | Why it matters |
|---|---|---|
| `participation_type` | **`tickets`** | Omitted means `tickets`. Still send it explicitly. |
| `attendance_mode` | `in_person` | Set explicitly for online / hybrid |
| `payment_flow` | `only_pay_now` | — |
| `allow_external_guests` | **`false`** | Non-members cannot register until turned on |
| `public` | `false` | Not on public pages |
| `visible_on_index_page` / `visible_on_feed` | `true` / `true` | Listed and in the feed once published |
| `members_can_cancel_participation` | `false`; `cancellation_deadline_days` `1` | — |
| `receipts_enabled` | `true` | — |
| `notify_on_booking: false`, `notify_on_rsvp: false`, `notify_on_cancellation: false`, `notify_on_booking_update: false` | all off | Organiser alerts off |
| `*_notification_emails` | the acting admin's own email (not for booking updates) | Pre-filled, harmless while the switch is off |
| `organizer` | the community's name | Filled in when omitted |
| `total_capacity`, `maximum_per_person`, `registration_due_date` | `null` | Unlimited / no deadline |
| `status` / `draft` / `published_at` | `draft` / `true` / `null` | Omit `published_at` for a draft |
| `cover_picture` / `logo` | `null` on read-back | The event page falls back to the community's default artwork |
| `refund_policy_content` | the community's standard text | — |

On `create-event`, `send_confirmation_email` and `send_cancellation_email` both default to `true`
when left out. These are the event's own emails; the registration tools have their own switch, off by default (see
"Registration" below).

A `start_date` / `end_date` sent with no offset is read in `timezone`: `2027-07-12T12:00:00` with
`Europe/Paris` comes back `2027-07-12T10:00:00Z`.

**Answer size.** Every create, update, get, duplicate and cancel answer is the full event.
With a cover and three attachments each answer is about 6 KB, most of it signed file links. Treat a
write's answer as the read-back.

The reply uses `status` (`draft`, ...) and `registrations_count`; `start_date` / `end_date` come back
in UTC even when `timezone` is a local zone.

## create-event-ticket

- **Required: only `name`.** A ticket created with just a name is free (`price: null`,
  `is_free: true`), unlimited (`quantity: null`), in the community's first currency (for example
  `EUR`), and an empty `audience` (groups, roles, memberships and clusters: `group_ids`,
  `role_ids`, `membership_type_ids`, `sub_network_ids` all `[]`).
- `price` is a **text decimal**: `"45"` is accepted and reads back `"45.00"`. Omit for free.
- `quantity` (was `number`): `10` reads back with `quantity_available: 10`, `quantity_sold: 0`.
- `maximum_per_person: 20` on a ticket with `quantity: 10` is accepted (no cross-check).
- `update-event-ticket` takes `id` (event) + `ticket_id`; a price change to `"50.00"` reads back
  correctly. Both are required: a ticket id sent as `id` alone is an argument error, not a tool
  fault. For many tickets it is one call per ticket, each with the same event `id`.
- There is **no members-only ticket flag** (`create-event-ticket` has no such field). Who can buy
  is `audience` (empty = the whole community) plus the event's `public` and
  `allow_external_guests`.
- `audience` needs the visibility-restriction feature; `vat_rate` text percentage;
  `activation_date` / `due_date` sales window (`due_date` falls back to the event's
  `registration_due_date`); `row_order_position`; a priced ticket on an event with no payment account
  keeps the event from publishing; every ticket create / update re-runs the publication check and
  can unpublish a published event that no longer passes. `currency` can change only while the
  ticket has no bookings; `quantity` cannot go below the number sold (`quantity_below_sold`).

## Registration questions (the event's custom fields)

`create-event-customizable-attribute` (event `id`; `label`, `answer_type`, `ticket_ids`, `addon_ids`):

- A `text` question can be linked to several tickets (`max_length` 100 by default, `required`
  false, `enabled` true). The Idempotency-Key header is advised.
- `update-event-customizable-attribute` (event `id` + `question_id`) with `ticket_ids` changes the
  linked tickets (the list **replaces** the old one), and `required: true` applies.
- **Pitfall:** a `select` or a `boolean` question is refused with 422 "max_length applies to
  text questions only": the tool sends a default `max_length` on every call, which applies to text
  questions only. Sending `max_length` as null is rejected by the tool's own schema. Create
  non-text questions in the back office.
- `answer_type` is fixed after creation; `select` / `double_select` need `options`
  (`double_select` also `child_label` and `children`); `label` unique per event ignoring case, max
  140 characters. Answers are recorded per seat via `answers` (`question_id` + `value`) on
  `create-event-booking` and `update-event-attendee`.
- Read with `list-event-questions` / `get-event-question`.

## update-event behaviours

- `update-event` is a PATCH: only the fields you send change; everything else
  stays.
- An `update-event` that does not send `feedable_at` keeps it.
- **`attachments_ids_to_keep`:** a list of ids keeps exactly those attachments; leaving the field out
  keeps them all; `[]` removes every attachment. The ids are `attachments[].id` (numeric strings).
  The update's own answer shows the result.
- **A reused upload is refused with a 500**, not the documented 422: a `logo` set to the `blob_id`
  already used as the cover answers "Backend returned 500 Internal Server Error" and changes nothing.
  Presign again rather than retrying.
- `total_capacity` below current registrations and a `participation_type` change once
  anyone is registered are refused (422); `category_ids` and `group_ids` **replace** the set and
  `category_ids: []` is refused; `title` / `description` are one `locale` per call (so per-locale
  translation of an event is several calls); `cover_picture` / `logo` `null` removes it.

## Files: cover image, logo, attachments

Flow:

1. `presign-upload` with `filename` and `content_type` → returns a URL, a set of form fields and an `id`.
2. Send a multipart POST to that URL with **every returned field unchanged and the file last** as
   `file`. This step needs the assistant's code execution with internet access; no tool performs
   it. Without it, add the files in the back office.
3. Pass `{"blob_id": "<id>"}` as `cover_picture`, `logo`, or an entry of `attachments` on
   `create-event` or `update-event`. A bare string is refused (400). Each upload can be attached
   once; an unknown, expired or already-used id is refused (422) and nothing is saved.
4. Files are virus-scanned after the save (seconds, up to about a minute). Until then `get-event`
   shows the default cover and null URLs: re-read before concluding the file was lost.

`cover_picture`, `logo` and `attachments[]` are accepted at create and read back after the
scan; images come back re-compressed as WebP; `duplicate-network-event` copies cover, logo and
attachments; removal goes through `attachments_ids_to_keep` (see above; check the result).

The full procedure lives in the `files-and-content-migration` skill.

## Publishing and unpublishing


- `publish-event` on a ticketed event with no ticket: 422 `event_publish_failed`, detail "At least one
  ticket is required" (pointer `/tickets`). With a priced ticket and no payment account
  (`list-payment-accounts` total 0): detail `payment_account` "blank". With free tickets it
  publishes (`status: published`, `published_at` and `feedable_at` set to now).
- **Return to draft without a warning:** `create-event-ticket` with a price on a published event,
  when the community has no payment account, answers success with only the ticket; the event is back to `draft`,
  `published_at` and `feedable_at` null. Making the ticket free does not republish it; `publish-event`
  does.
- `unpublish-event` returns it to `draft` with `feedable_at` null; its bookings and check-ins are kept
  (`get-event-report` unchanged).
- Sending both `visible_on_index_page: false` and `visible_on_feed: false` on create reads back
  `hide_from_general_list: true`.

- `publish-event` (`id`): publishes a draft or scheduled event now (`published_at` = now). The
  publication check runs first; a failing event is refused with 422 `event_publish_failed`, with
  `error.details` listing what is missing, and stays a draft. Examples named: a payment account on a
  ticketed event, tickets, an `external_registration` event's URL and button label, a Zoom-backed
  event's meeting id and connection. A cancelled event can never be published (422
  `event_publish_failed`, detail `cancelled`, message "This event cannot be published yet": the
  refusal is final despite the wording). Idempotent: a second
  call keeps the original date. **Can trigger member notifications**, and the call has no option to
  suppress them.
- `unpublish-event` (`id`): back to draft, clears `published_at` and the pin on the index page.
  Registrations, bookings and payments are kept; nobody is notified; no money moves. Idempotent.
- `published_at` on `create-event` / `update-event`: omit for a draft; a **future** value schedules
  publication; on update, `null` returns the event to a draft. It does not run the explicit check
  and is not the way to publish now.
- `cancel-network-event` (`id`): irreversible; title gets a "Canceled - " prefix (American spelling); attendee lists
  hidden; every active registration and booking moves to cancelled in the background; registrants
  emailed unless the event's cancellation email is off (`send_cancellation_email: false`); nothing
  refunded. A second call returns 422 `event_already_cancelled`.

## Registration: two mutually exclusive paths

`create-event-rsvp` on a draft RSVP event can register an external guest (`firstname`, `lastname`,
`email`; needs `allow_external_guests`). The answer carries `state`, `check_in_status: pending` and
`member: null`, and no field saying whether an email went out (the default is `false`).
`update-event-rsvp` with the ticketed value `show` is refused by the tool before reaching Hivebrite
('validating "arguments"'), and `get-event-report` counts the guest.

| Event mode | Tool | Notes |
|---|---|---|
| `rsvp` | `create-event-rsvp`, `bulk-create-event-rsvps` | Errors if the event is not rsvp mode |
| `tickets` | `create-event-booking` | Errors if the event is not tickets mode |

**`create-event-rsvp`** — event `id`; required `state` (`attending` | `maybe`). Identity:
`on_behalf_of_user_id` **or** `firstname` + `lastname` + `email` for a guest, not both. Optional
check-in status (`pending` | `attended` | `did_not_attend`), `visible`, `created_at` (back-dating;
notifies no admin), and the member's confirmation email: sent only with
`send_confirmation_email: true` **and** the event's confirmation email on (default `false`).
Idempotent per person. Attending is refused with 409 `event_full` or `registration_closed`, and the
event must not have ended. To record attendance after the event, change the existing registration's
`check_in_status` with `update-event-rsvp` (only a move to attending is gated on the deadline). `bulk-create-event-rsvps`: up to 500 member items (no guests), each with
`on_behalf_of_user_id`, `state` and optional check-in status, `created_at` and
`send_confirmation_email: true`; the switch can also be set once for the whole call. Items are
processed one by one and **not rolled back**: it returns 207 whatever the mix, so read
`created_count`, `updated_count`, `failed_count`, `results` and `errors` (at the failing item's
index). Capacity and the deadline are checked item by item, so earlier items use up seats. A member
already registered is updated, so a batch can be replayed.

**`create-event-booking`** — event `id`; required `items`: each `{ticket_id, quantity, attendees}`
(one attendee per seat: `member_id` for a member, or `firstname` + `lastname` + `email` for a guest,
which needs `allow_external_guests`). Buyer: `on_behalf_of_user_id` or `firstname` + `lastname` +
`email`. Optional `addons` (`addon_id` + `quantity`), per-seat check-in status
(`planned` | `show` | `no_show`), `note`, `company_name` (the organization, as text), `mobile_phone`, `custom_field_1/2/3`,
`answers`. **Never takes payment:** priced tickets or add-ons need `complimentary: true` **or** a
`payment` block (`method`: offline, bank_transfer, cheque, cash, external; `reference`; `paid_at`),
not both. The confirmation email goes out only with `send_confirmation_email: true` and the event's
confirmation email on (default `false`). Capacity, per-person caps and the deadline apply.

`update-event-booking` (event `id` + `booking_id`): `payment_status` (`paid` | `not_paid` |
`refunded`), `payment`, and corrections to the buyer's name / email. It records state only and
never contacts a payment provider. A cancelled booking cannot be updated; cancelling is not done
here.

## The two attendance vocabularies

The detail to get right before any attendance write:

```
RSVP event      check_in_status:  pending | attended | did_not_attend     (update-event-rsvp)
Ticketed event  check_in_status:  planned | show | no_show               (update-event-attendee,
                                                                          check-in-event-attendees)
```

Both are written in the check-in status field (named check_in_status) of `update-event-rsvp`,
`update-event-attendee` and `check-in-event-attendees`.

"Mark them as attended" → `attended` on RSVP, `show` on ticketed. Check `participation_type` on the
event before writing any status. On an RSVP event the reply `state` (`attending` / `maybe`;
`cancelled` / `cancelled_by_admin` are read-only) is independent of attendance.

Reading attendees on a ticketed event, the check-in status can also read `cancelled`,
`cancelled_by_admin` or `refunded`; those values cannot be written from the check-in tools.

## Reading registrations

- `list-event-rsvps-by-event` — event `id`. Filters: `state`, check-in status, `member_id`,
  `updated_after`; `limit` (max 100) / `offset`; `pagination.total`. **RSVP events only.**
- `list-event-attendees-by-event` — event `id`. Filters: check-in status, `ticket_id`,
  `booking_id`, `member_id`, `updated_after`. Rows carry the member behind the seat, the seat's own
  name and email, company, the booking and ticket, who brought a guest, and `came_from_waitlist`.
  Ticketed events only.
- `list-event-tickets-by-event` — event `id`; `include_discarded: true` also shows withdrawn
  tickets (`discarded_at` set), useful when a publish is refused.
- `list-event-waitlist` — event `id`; optional `ticket_id`. On an event with no waitlist it answers
  `data: []`, `pagination.total: 0`; rows carry the member, ticket ids, position and joined time.
  Promoting someone from it is done in the back office.
- `get-event-report` — event `id`; attendance and money in one call: attending and maybe replies,
  withdrawn registrations, booked seats and how many are external guests, checked in and no-shows,
  waitlist size, number of bookings, capacity and places left, and revenue split across tickets,
  add-ons and gifts, with the total and the amount refunded (decimal text in the event's currency,
  cancelled and refunded bookings excluded). Totals only.
- `create-event-export` (event `id`, `kind`: `registrations`, `attendees`, `bookings` or
  `waitlist`) starts an XLSX spreadsheet export and returns at once with the export pending; poll
  `get-event-export` (event `id` + `export_id`) until it is `completed`, then hand over its download
  link, which expires (read it again for a fresh one). A kind the event has no data for is refused,
  and one export of a kind runs at a time per event. `list-event-exports` lists past exports
  (`limit` / `offset`). It changes nothing.
- `list-events` pages with `limit` (max 100) / `offset`, not page numbers, and `pagination.total` is
  the matching count. `status: cancelled` returns only events cancelled after being published; a
  cancelled draft keeps `draft: true`, is left out, and comes back under `status: draft`, so filter on
  each row's `status` yourself when counting. `participation_type` is not always applied either:
  check each row's own `participation_type`.
- `get-event` takes `locale` for one translation or `include_all_locales: true` for every stored
  translation.
- `list-event-bookings-by-event`, `list-event-addons`, `list-event-donations`,
  `list-event-emails` and `list-event-questions` also exist.

## Bookings, check-in and RSVP attendance

- `create-event-booking` (member buyer, one free seat with `member_id`, `send_confirmation_email:
  false`) answers the booking with its line items, `total_price "0.00"`, `payment_status: paid` and a
  `receipt_id`.
- `list-event-attendees-by-event`: one row per seat, `check_in_status: planned`; the seat's `id` is
  the `attendee_id` for check-in.
- `check-in-event-attendees` with `show`, `attended` and an unknown id: `updated_count` 1,
  `failed_count` 2, errors at index 1 `check_in_status_not_allowed` and index 2 `attendee_not_found`.
- `get-event-report` on a ticketed event counts attendees, bookings, check-ins and places remaining;
  its `registrations_count` counts RSVP replies only, so it reads 0 there.
- `create-event-export` `attendees`: `pending`, then `completed` within seconds, with a row count and
  a download link that expires in about a month.
- `bulk-create-event-rsvps` with a member, an unknown id and the ticketed word `show`: 1 created,
  errors "user not found" and `request_validation_failed` at their indexes. Resending the member with
  `check_in_status: did_not_attend` answers `updated_count` 1 and the RSVP list shows the new
  status: **before the event closes, a bulk replay records RSVP attendance for many members at
  once.** It checks the deadline item by item, so once the event has ended it may refuse the items:
  then use `update-event-rsvp` with `attended` per registration (only a move to attending is gated
  on the deadline).

## update-event-attendee and check-in-event-attendees

`update-event-attendee` (event `id` + `attendee_id`): PATCH of contact details, `company_name`,
`mobile_phone`, `note`, `custom_field_1/2/3`, `came_from_waitlist`, the check-in status
(`planned` | `show` | `no_show`, refused on a cancelled or refunded seat), and `answers`. First name,
last name and email cannot be cleared. **The ticket, booking and member cannot change** — cancel
and rebook instead.

`check-in-event-attendees` (event `id`, `items` of attendee id and check-in status, 1 to 500):
items are processed independently and the call returns 200 even when some fail; read `failed_count`
and `errors[]` (codes "attendee_not_found", "check_in_status_not_allowed", "attendee_update_failed").
Recording the status a seat already has succeeds with no change.

## duplicate-network-event

Synchronous (the copy is returned in the call); copies cover image, logo and attachments. The
title comes back "Copy <original title>", dates and capacity unchanged, and `feedable_at` is set to
the copy's creation time rather than the original's.

It also copies description, settings, categories, groups, location, emails, custom pages,
tickets, add-ons, giving options and registration questions; the title is prefixed "Copy". Never
copied: registrations, bookings, attendees, waiting lists, comments, reactions, a Zoom meeting
Hivebrite created for the original. The payment account is set only when exactly one is available.
Registration questions are copied with their links remapped to the copy's tickets and add-ons.
Cancelling an event discards its tickets and add-ons, so a cancelled copy's questions show no links.
Dates are copied unchanged — re-date with `update-event`. Optional `creator_group_id` (one of the
original's groups, or `null` for community level; another group is refused with a 422).
Send an `Idempotency-Key` (kept 24 hours).

## Counting registrations correctly

Different views legitimately disagree:

- Internal members count **once**, even with several tickets.
- External guests count **per registration** (no user id to dedupe on).
- Someone registered both as a member and as an external guest with the same email is
  double-counted in index views.

For a true unique headcount, pull the attendees and deduplicate by email yourself — and tell the
admin that is what you did. Use a filtered `pagination.total` for counts.

## Before you rely on a tool

Ask for the tool's schema before writing a workflow that depends on it. Do not infer parameters
from the back-office UI: the tools cover part of the back office, and the field names often
differ. When a call fails, read the error before retrying: a refused publish lists what is missing,
and retrying it unchanged will fail identically.
