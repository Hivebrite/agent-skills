---
name: event-lifecycle
description: Run a Hivebrite event end to end — design it, create it as a draft, add tickets, capacity and registration questions, upload the cover image, scope it to groups, publish it deliberately, fill seats, reconcile attendance on the day, and follow up afterwards. Also covers duplicating an event into a recurring series. Use whenever the user wants to create, set up, organize, launch, duplicate, or run an event, add or check registrations and RSVPs ("is this person registered?"), mark attendance, chase no-shows, or report on an event that has finished.
metadata:
  category: Events and programs
---

# Running an event end to end

**Group admins:** call `get-me` before the first read; when it answers `admin_type: "group"`, a
group admin with the group right for events runs the events of their own groups; the community's own
events (in no group) are for the community's admins. Never retry a refused call or reach the same
data through another tool.

An event is the single richest workflow in Hivebrite, and the order of operations matters — an
event only goes live through the explicit **`publish-event`** step, and that step runs a check
(a ticketed event needs its tickets, and a priced ticket needs a payment account). This skill walks
the whole lifecycle and says up front which steps are completed in the back office, so the plan
never stops halfway.

Answer the admin in product names: members (`user` in the tools), groups (`topic`), clusters
(`sub_network`), memberships (`membership_type`), email campaigns (`emailing`).

Read [references/event-tool-contracts.md](references/event-tool-contracts.md) before your first
write. It records the parameter shapes and the pitfalls, especially the **two different
attendance vocabularies** for RSVP events versus ticketed events, the most common source of
mistakes in this workflow.

**Every write is final from the assistant.** There is no delete, by design: a created event, ticket
or registration stays until removed in the back office, and an update is reversed only by another
update. So show what will be written and get a yes before each create, update, publish, booking or
send, and before updating an existing event, ticket or registration, save its current values to a
local CSV or JSON backup and tell the admin where it is (see `hivebrite-getting-started`, Step 3
rule 1).

## Phase 0 — Confirm where you are

Call **`get-mcp-context`**. Confirm the community and environment, and say them back to the admin
before creating anything. Events notify members, and an event created on the wrong community stays
there until someone removes it in the back office.

## Phase 1 — Settle the design before you create anything

**How people take part (`participation_type`) is the decision everything else hangs off, and it
cannot be changed once anyone has registered.** Ask about it explicitly if the admin has not said,
and always send it yourself rather than relying on the default.

| Type | Use when | What you get |
|---|---|---|
| `tickets` | Anything with capacity, paid entry, tiers, or a registration form | Tickets, capacity caps, per-person limits, registration questions, add-ons, donations, external guests |
| `rsvp` | Simple attending / maybe headcount | Replies only, no tickets, no payment |
| `no_participation` | Announcement only, attendance tracked elsewhere | Display only |
| `external_registration` | Registration lives on another platform | A button to an external `https://` URL — **registrations are not stored in Hivebrite** |

**Do not rely on the default.** An event created without `participation_type` is a `tickets` event.
Say which one you are creating.

Also settle up front, because they shape the create call:

- **Dates + timezone.** Send `timezone` as an IANA name (`Europe/Paris`, `America/New_York`);
  if you leave it out the community's own timezone is used, which may not be the event's. Ask rather
  than assume — a wrong timezone on a published event is a member-facing error. Send the local time
  with no offset (`2027-07-12T12:00:00`) and it is read in `timezone`; the answer gives it back in
  UTC (`10:00Z` for Paris in summer), so convert it back before you show it.
- **Attendance mode** — `in_person`, `online`, `hybrid`, `online_zoom`, `hybrid_zoom`.
- **Where it lives** — the whole community (leave `group_ids` out), or shared with specific groups
  (`group_ids`), optionally recorded as created from one of them (`creator_group_id`, which must
  also be in `group_ids`).
- **Who sees it** — logged-in members only, or `public: true` for public pages too. Turning off both
  `visible_on_index_page` and `visible_on_feed` also sets `hide_from_general_list`, so the event is
  reachable only by its link or from its groups.

**Keep the calls light.** Every `create-event`, `update-event`, `get-event` and `cancel-network-event`
answer is the whole event, with long signed links for each file (several KB per event). The answer of
a write already is the read-back: do not follow a write with `get-event` unless you are waiting for a
file's virus scan. List events with `limit` 10 or less.

**The outcome.** Ask: *"What should attendees leave with, and what should happen next?"* (newcomers
who join a group, dormant members who come back, donors who give, members who renew). Agree the
outcome numbers: **the show-up rate** (attended out of registered) and **what attendees did after**
(joined a group, renewed, gave, registered again, connected) by a check-in date. Record today's
values, for example the last edition's show-up rate (`hivebrite-getting-started`, "Outcome first,
then proof"). Phase 9 reports against them. A quick one-off edit to an existing event skips this.

Say back the plan in one short paragraph and get a yes before writing.

## Phase 2 — Create the draft

Create with `create-event`. All fields sit flat at the top level (there is no wrapper object).
Required: `title`, `start_date`, `end_date`. Always also send `description` (HTML), `timezone` and
`participation_type`.

**Leave `published_at` out.** Omitting it is what makes the event a draft only admins can see. A
*future* `published_at` schedules publication, which is a surprise unless the admin asked for it.
Publishing now is a deliberate later step with `publish-event` (Phase 7).

Useful fields at creation time:

- `address` — one string; Hivebrite works out city, country and coordinates from it. `venue` is a
  *separate* string for the building or room.
- `webinar_url` / `zoom_meeting_id` / `zoom_meeting_password` / `external_api_integration_id`
  for online events. A Zoom-backed event needs the Zoom meeting id and the community's Zoom
  connection before it can be published.
- `organizer`, `contact_email`, `contact_phone_number`. `organizer` is filled with the community's
  name when you leave it out.
- `category_ids` — from `list-event-categories` (see Phase 5).
- `locale` — the language `title` and `description` are written in; one language per call.

**Cover image, logo and attachments.** Upload each file with `presign-upload`, then reference it on
the event as `cover_picture`, `logo` or an entry of `attachments`. The upload step sends the file's
bytes straight to storage, so it needs the assistant's code execution with internet access, turned
on. If that is not available, say so and suggest adding the artwork in the back office. Follow the
`files-and-content-migration` skill for the full procedure. Things to say out loud:

- A new event with no image of its own shows the community's default cover, so it never looks blank.
- Files are scanned for viruses after the save; for a few seconds, up to about a minute, `get-event`
  still shows the default cover. Re-read before concluding the upload was lost.
- Images come back re-compressed as WebP — do not promise the admin the original file byte for byte.
- Each upload can be attached once; to reuse an image, upload it again. Sending an upload that is
  already attached is refused with a generic server error, and nothing changes: presign a new
  upload instead of retrying.
- **Removing attachments** is done on `update-event` with `attachments_ids_to_keep`: leave it out to
  keep every attachment, send an empty list to remove them all, or list the ids to keep only those.
  The ids are the `attachments[].id` values of the event. The answer is the updated event, so tell
  the admin which attachments it now has from that answer; no separate read is needed.

**Defaults worth knowing:**

- `participation_type` is `tickets` when omitted (see Phase 1).
- `allow_external_guests` is **`false`** — non-members cannot register unless you turn it on.
- `public` is `false`; `visible_on_index_page` and `visible_on_feed` are on for a community-level event.
- All `notify_on_*` switches are off. The notification address lists are pre-filled with the
  admin's own email, so nothing is sent until a switch is turned on.
- The event's own confirmation and cancellation emails are **on** by default
  (`send_confirmation_email` and `send_cancellation_email` are both `true` when left out). Decide
  this per event, and turn the cancellation email off on a test or practice event before you ever
  cancel it.

## Phase 3 — Tickets (before publishing)

For a `tickets` event, add at least one ticket with `create-event-ticket`. The event id goes in
`id`; the ticket fields are flat. Required: `name`. Everything else is optional.

- **Price is a text amount** such as `"45.00"`. Leave it out for a free ticket (it then reads back
  as empty, not `0`). A free ticketed event is still a ticketed event — you get registration
  questions and capacity, which RSVP mode does not give you.
- `currency` — a three-letter code enabled on the community. Left out, it follows the event's
  other tickets, else the community's first currency.
- `quantity` is the cap for **that ticket type**; leave it out for unlimited.
  `maximum_per_person` is a separate per-buyer cap; the tool does not reject a per-person cap
  larger than the quantity, so check the numbers make sense yourself.
- `activation_date` / `due_date` set the sales window of that tier — the mechanism behind
  early-bird pricing. Without `due_date` the tier follows the event's `registration_due_date`.
- `vat_rate` — a percentage as text, if the community charges VAT.
- **Priced tickets need a payment account.** A priced ticket on an event with no
  `payment_account_id` keeps the event from being published (the refusal names `payment_account`).
  Set it with `update-event` (on a community with a single account it is filled in for you at
  creation — check the answer). **Before pricing anything, call `list-payment-accounts`** (with
  the group's `group_id` for a group's event, to see the accounts that group can use): a
  community with none cannot publish a priced event, and payment accounts are set up in the back
  office, so offer free tickets or that setup up front.
- **Who can buy.** A new ticket has an empty `audience`, meaning it is on sale to everyone who is
  allowed to register for the event. `audience` is the ticket's only who-can-buy setting. Whether
  *non-members* can buy depends on the event: it needs `public: true` and
  `allow_external_guests: true`. Ask whether the event is public before creating the first ticket.
- **Restricting a tier** to groups, roles, memberships or clusters is done with `audience`, and
  needs the visibility-restriction feature on the community. If the call is refused for that
  reason, say the feature is likely not active here, and suggest the admin checks it with their
  account manager or in the back office.

**Verify the currency is active on the community.** A ticket priced in a currency that has been
deactivated produces a generic "Sorry, an error occurred" for members at checkout. An unknown
code is refused up front, but flag unusual currencies anyway.

For tiered pricing, create the tiers as separate tickets — early bird with a `due_date`, standard,
and a restricted tier with an `audience`.

**Side effect to mention:** creating or changing a ticket re-runs the publication check, and on an
event that is *already published* that can return it to draft without a warning. Prefer to finish
tickets before publishing.

**Registration questions** (the event's custom fields, `customizable-attribute` in the tool names).
Add one with `create-event-customizable-attribute`: `label`, `answer_type` (`text`, `number`,
`date`, `boolean`, `select`, `double_select`; fixed once created), optional `required`, `help_text`,
`placeholder`, and `options` for choices. **Link it to tickets with `ticket_ids`** (and `addon_ids`
for add-ons); a question linked to nothing is asked nowhere yet. There is no separate linking tool.
Change a question or its links with `update-event-customizable-attribute` — `ticket_ids` replaces
the whole list, so send every ticket that should keep the question, or answers already given stop
being returned. List them with `list-event-questions`.

**Pitfall:** creating a `select` or `boolean` question can be refused with "max_length applies to
text questions only". `text` questions work. If an admin needs a multiple-choice question, try once,
then add it in the back office.

Other things a ticketed event can carry: add-ons (`create-event-addon`), donation options
(`create-event-donation`) and event emails (`create-event-email`). Read each tool's schema before
using it.

## Phase 4 — Capacity and registration rules

Set on the **event** (not the ticket) via `create-event` or `update-event`:

- `total_capacity` — overall capacity across all tiers; leave out or `null` for unlimited. It cannot
  be lowered below the current registrations.
- `maximum_per_person` — per-person cap across all tickets.
- `registration_due_date` — when registration closes for the whole event (RSVP and tickets).
- `members_can_cancel_participation` + `cancellation_deadline_days` (days before start; `0` = until
  it starts).
- `allow_external_guests` — whether non-members can register.
- The event's confirmation and cancellation emails (`send_confirmation_email: false` or
  `send_cancellation_email: false` turns one off), and the organiser alerts (for example
  `notify_on_booking: true`, `notify_on_rsvp: true`, `notify_on_cancellation: true`,
  `notify_on_booking_update: true`). An alert turned on with no address in its list is refused.

**Adding people sends no email by default.** `create-event-booking`, `create-event-rsvp` and
`bulk-create-event-rsvps` only email the registrant when you pass `send_confirmation_email: true`
(the default is `false`, and nothing is sent anyway while the event's own confirmation email is off;
on the bulk call it can be set once for the whole batch or per person). The answer does not say
whether an email went out, so decide before the call, and say which way you are going before you
start. The event's organisers are still notified of each new registration if the `notify_on_*`
alerts are on.

**Waitlists are automatic.** A waitlist activates by itself once a ticket is full; there is no
setting to enable it. `list-event-waitlist` shows who is waiting (member, tickets waited for,
position, when they joined), and `list-event-attendees-by-event` marks seats that came from it
(`came_from_waitlist`). **Promoting someone off the waitlist is done in the back office.** To give a
specific person a spot from here, book them directly (Phase 7), the same override the back office
performs; their waitlist entry stays, and is removed in the back office.

## Phase 5 — Categories and group visibility

Categories come from `list-event-categories`; pass their ids as `category_ids` (a non-empty list
**replaces** the current set on update, and an empty list is refused — leave the field out to keep
them). To add a new category, `create-event-category` and `update-event-category` exist; read the
schema first.

**Category pitfall on duplication:** a category can be scoped to one group. A
category that is not available in the event's scope is refused. If you duplicate a group's event at
community level, the copy may not accept that group's categories — duplicate from within the owning
group, or ask the admin to make the category global.

For visibility, `group_ids` shares an event with groups (a non-empty list replaces the set; `[]`
removes all but the creator group). Worth telling the admin: **sharing an event with a group lets
that group's admins view and edit it.** Also relevant — `visible_on_index_page`, `visible_on_feed`,
`pinned_on_index_page`, `pinned_to_feed`, and `hide_from_general_list` for group events that should
not appear community-wide.

## Phase 6 — Pre-publish check

Before publishing, read the event back with `get-event` and the tickets with
`list-event-tickets-by-event`, and show the admin a short checklist:

- Title, dates, timezone — stated in full, timezone named
- Participation type, and **at least one ticket** if tickets mode; a **payment account** if any
  ticket is priced
- Capacity, per-person limit and registration deadline
- Where it will appear, who can see it (`public`), and whether non-members can register
- Whether confirmation emails are on
- Artwork: the event's own image, or the community default
- Registration questions, and which tickets they are linked to

Then ask for explicit confirmation. Publishing makes the event visible and can notify members.

## Phase 7 — Publish, then fill seats

Publish with **`publish-event`**. It runs the publication check first: if something is missing it
refuses with `event_publish_failed` and lists what, and the event stays a draft (for example "At
least one ticket is required" on a ticketed event with no ticket, or `payment_account` "blank" once
a priced ticket is added). Fix the listed items with `update-event` or the ticket tools and publish
again — do not retry unchanged. Publishing an already published event does nothing and keeps the
original date; a cancelled event can never be published (the refusal names `cancelled` and reads
"cannot be published yet", but it is final, so say so to the admin). Publishing can notify members,
and the call has no setting to suppress that, so confirm with the admin first.

Related moves:

- **`unpublish-event`** returns an event to a draft so members no longer see it. Bookings and
  payments are kept, nobody is notified and no money moves. Its feed date is cleared and reset when
  it is published again. Use it to take an event offline while correcting it, then `publish-event`
  again.
- A scheduled publication (a future `published_at`) works on create and update, but it skips the
  explicit publish check, so prefer `publish-event`.
- Setting `published_at` to now through `update-event` is not how to publish any more.

**Watch out when editing existing events.** Save the current values first (the backup above).
Creating or updating a ticket re-runs the publication check. On a published ticketed event that no
longer passes it (for example after adding a priced ticket with no payment account), the event
**falls back to a draft without any warning**: the ticket tool answers success and says nothing
about the event (`published_at` comes back empty). After changing tickets on a live event, read its
status (`get-event`, or `list-events` with a `keyword` and `limit` 1) and tell the admin if it
changed; fix the ticket and `publish-event` again.

**These tools register other people.** `create-event-rsvp`, `bulk-create-event-rsvps` and
`create-event-booking` act on behalf of a member (`on_behalf_of_user_id`) or a guest: use them when
the admin explicitly asks to register someone else. When the admin wants to attend **themselves**
("register me", "put me down as maybe"), that is the User MCP `reply-to-admin-event` (or
`join-admin-event-waitlist` when the event is full), acting as the signed-in member, not the admin
tool by default. If the User MCP is not connected, invite them to add the Hivebrite User connector
for this same community, sign in with their own member login and ask again. If they can't or won't
(or it isn't available on their community), do it through the Admin MCP under their own member
account, as `hivebrite-getting-started` Step 2 describes.

Adding registrations depends on the mode, and **the two paths are not interchangeable**:

- **RSVP events** → `create-event-rsvp` for one person, `bulk-create-event-rsvps` for up to 500
  members (members only; guests one at a time). Requires `state` (`attending` | `maybe`). Identify
  the person by `on_behalf_of_user_id`, or by `firstname` + `lastname` + `email` for an external
  guest. Repeating it for the same person updates their registration. Attending is refused if the
  event is full or registration is closed. The bulk call handles each person separately and does
  not undo the others when one fails: it reports how many were created, updated and failed, with
  the reason for each failure. Report those counts, and fix and resend only the failed people
  (resending someone already registered just updates them). Seats are taken in list order, so on a
  nearly full event the last people in the list are the ones refused.
- **Ticketed events** → `create-event-booking`. Give `items`: for each ticket type the `ticket_id`,
  a `quantity`, and an `attendees` list (one entry per seat, by `member_id`, or by name and email
  for a guest, which needs `allow_external_guests`). Identify the buyer with `on_behalf_of_user_id`
  or name + email. It **never takes payment**: a priced ticket needs `complimentary: true` or a
  `payment` block saying how it was settled (bank transfer, cheque, cash…). Answers to registration
  questions go on each seat as `answers` (`question_id` + `value`); a required question left blank
  is refused. Look people up with `find-user` or `list-users` first and carry real values; do not
  invent them.

Calling the RSVP tool on a ticketed event, or vice versa, errors. Check the event's
`participation_type` first.

**"Is this person registered?"** Resolve them with `find-user` (by email), then read their
registration on the event: `list-event-attendees-by-event` (ticketed) or `list-event-rsvps-by-event`
(RSVP) with `id` and `member_id`. Give the status, the ticket and the registration date as returned:
a seat carries only its `ticket_id` (name it from `list-event-tickets-by-event`), `created_at` is
the booking date, and there is no cancellation date (`updated_at` is the closest, say so).
If they are not registered, say so first, then look up whether they came to similar events before
answering, rather than offering to: `list-event-attendees` with `member_id` and
`check_in_status: show` (or `list-event-rsvps` with `check_in_status: attended`), matched against
events of the same category (`list-events` with `category_ids`). Give the result in one line,
counting only events they attended or were checked in at; an RSVP alone is not attendance.
Read-only; registering them is the dry run below. A lookup like this answers the question and
nothing more: no outcome question, plan or check-in date.

**Dry-run a list before registering anyone.** When the admin supplies names or emails, resolve each
to a member (`find-user` or `list-users`) and check the event's existing registrations, then show
three things before writing: who will be registered, who **could not be matched**, and who is
**already registered**. Never create an unmatched person as an external guest by default. For a
ticketed import, also check that each ticket type named in the list exists
(`list-event-tickets-by-event`) and that every required registration question
(`list-event-questions`) has a value for each person — a missing one is refused. Get a yes on the
list, then write. A registration, once made, stays on the event: it is changed by another update,
not removed from the assistant.

## Phase 8 — Attendance on the day

**The two modes use different status words. Mixing them up is the most common error.**

| | Tool | Field | Values |
|---|---|---|---|
| RSVP events | `update-event-rsvp` | check-in status | `pending`, `attended`, `did_not_attend` |
| Ticketed events | `update-event-attendee`, `check-in-event-attendees` | check-in status | `planned`, `show`, `no_show` |

The field is called check_in_status in both modes; only its values differ.

So "mark everyone as attended" means `attended` on an RSVP event and `show` on a ticketed one.
Read the event's mode before you start, and never carry a value from one vocabulary to the other.
On an RSVP event the reply (`state`: attending / maybe) and the attendance are separate things.

To reconcile a door list, read the registrations for the event's mode, leaving out cancelled ones:

- **Ticketed event:** `list-event-attendees-by-event` with `check_in_status: planned` (cancelled and
  refunded seats carry their own status and drop out).
- **RSVP event:** `list-event-rsvps-by-event` with `state: attending`. Without it, cancelled
  registrations come back too, still marked `pending`, and look like no-shows.

Match the admin's list by email. **If the list has names only**, there is no name lookup by itself
(`find-user` takes an email): match names against the registrations you just read, and for a name
not found there, use one `list-users` call with `firstname` and `lastname` conditions (operator
`is_equal`, both in one AND group) inside `advanced_search_query` to tell a member who walked in
from a name you can't place. Two members with the same name are listed for the admin to pick, never
guessed. Read the seats already marked too (`check_in_status: show`, or `attended` on an RSVP
event), so a name checked in earlier is not reported as missing. Then **show the problems first,
before marking anyone**:

1. **Names that can't be matched** — not a registrant and not a member you can place, or two members
   with the same name. The admin resolves each.
2. **Already marked** — checked in earlier; nothing to write.
3. **Attended but not registered** — walk-ins. Nothing to check in; offer to register them first.
4. **Matched** — registered and on the list → `show` (or `attended`).
5. **Registered but not on the list** — the would-be no-shows. Ask the admin to confirm before they
   are marked `no_show` (or `did_not_attend`); a list from the door is often incomplete.

**Write nothing in the turn you show the lists, not even the matched ones.** Stop after the lists
and ask: "Shall I mark these N as attended, and these M as no-shows?" Only after an explicit
yes, record the confirmed result in one **`check-in-event-attendees`** call (up to 500 seats) on a
ticketed event; the registration lists you read are the backup of each seat's previous status, so
keep them. It answers success even when some items fail, so read the failure count and the per-item
errors, and report the counts (an RSVP word such as `attended` fails that item alone with
`check_in_status_not_allowed`).

On an **RSVP event** there is no check-in batch tool. Record attendance on an existing registration
with **`update-event-rsvp`** (event id, registration id from the list, `check_in_status: attended`
or `did_not_attend`), one call per person: only a move to attending is gated on the registration
deadline, so this is the route once the event has ended (if it is refused, attendance is recorded in
the back office). Before the event closes, **`bulk-create-event-rsvps`** can do the same in one call
(it updates a member who is already registered: resend the matched members with `state: attending`
and `check_in_status: attended`, up to 500 per call, and read `updated_count` and `errors`), but it
checks the deadline item by item. If it refuses the items once the event is over, use
`update-event-rsvp` for each instead. A walk-in with no registration needs a new one; if registering
after the event is refused, say so and point the admin to the back office.

Cancelled or refunded seats cannot be given an attendance status. Cancelling a registration or
recording a refund is not done from the check-in tools, and `update-event-attendee` cannot move a
seat to another ticket — `ticket`, `booking` and member are fixed. Moving someone between tiers
means cancelling and re-booking in the back office.

## Phase 9 — Reporting and follow-up

**Start with `get-event-report`** for the totals: attending and maybe replies, withdrawn
registrations, booked seats and external guests, who checked in and who did not show, waitlist
size, capacity and places left, and revenue by tickets, add-ons and gifts with refunds. It is one
call and gives totals only; names come from the attendee or RSVP lists. On a ticketed event read
the attendee (seat) and booking counts: its `registrations_count` counts RSVP replies only and
reads 0 there. A free booking reads `payment_status: paid`.

For counts of people, be careful: **registration numbers legitimately differ between views.** Internal
members count once even if they buy several tickets; external guests count per registration; and
someone who registered both as a member and as a guest with the same email is counted twice in
some views. So for "how many people are actually coming", pull `list-event-attendees-by-event`
(or `list-event-rsvps-by-event`) and deduplicate by email yourself, and say that you did. Use the
filtered `pagination.total` for counts, never the length of a page.

**Counting cancelled events:** `list-events` with `status: cancelled` lists only events that were
published before they were cancelled. A draft that was cancelled is left out, and it comes back
under `status: draft` instead, so a draft count overcounts too. List without `status` and read each
event's own `status`, or read the event with `get-event`.

A useful post-event pass:

1. The attendees (or RSVPs) for the event → split by attendance status.
2. **Headline: the show-up rate** (attended out of registered, deduplicated) against the starting
   value from Phase 1, tagged with its area (*Member value*, or *Organization outcome* for a
   fundraiser or a renewal drive). Registrations, waitlist and revenue are supporting signals under
   it. Record the show-up rate as the baseline for the next edition.
3. **Thank-you to attendees** and **"sorry you missed it" to no-shows** — draft both, and hand
   over the email addresses so the admin can send, or continue into Phase 10.
4. **Set the check-in on what attendees did after** (in 30 days): registered for another event
   (`list-event-attendees` / `list-event-rsvps` with `member_id`), joined a group (`joined_at` in
   `list-user-groups`), renewed (`list-memberships` with `updated_after` the event date, then a
   later `expires_at` on the row) or gave (`list-donation-orders`), whichever matches the Phase 1
   outcome. Give the admin a short note with the attendee list's source and the date, so the check
   measures the same people.
5. If the admin wants a spreadsheet, `create-event-export` with the kind (`registrations`,
   `attendees`, `bookings` or `waitlist`) prepares an XLSX file. It is not ready at once (a small
   export is usually ready within seconds): check it with `get-event-export` until it is completed,
   then give the admin the download link, which expires after a while (read the export again for a
   fresh link). `list-event-exports` shows earlier exports.
6. For trend questions across several events ("show-up rate over the year"), use filtered totals per
   event (`pagination.total` with a page of 1) rather than walking every attendee list.

## Phase 10 — Promotion and comms

You can draft an announcement several ways (show the text and get a yes before creating any of
them):

- `create-news-post` — a news article about the event.
- `create-post` — a live-feed post. When the admin posts it **as themselves**, use the User MCP
  `create-post`; the Admin MCP one writes in the name of the member in `user_id` and is only for
  posting for another member who asked. If the User MCP is not connected, invite the admin to add
  the Hivebrite User connector for this same community and sign in with their own member login,
  and draft the post meanwhile. If they can't or won't (or it isn't available on their community),
  do it through the Admin MCP under their own member account, as `hivebrite-getting-started` Step 2
  describes.
- `create-emailing-campaign` — an email campaign, created as a draft with `subject` required and
  `content` as HTML. You can link it to the event with `network_event_ids`.

**Targeted sends go to a user list.** `send-emailing-campaign` requires `recipients.user_list_ids`.
So for "just the attendees of this event": create the campaign draft with the content and subject
ready, put the attendees on a user list (`create-user-list` with their `user_ids`, after a yes on
its title and count), show its count, and send after a separate, explicit yes (see
`comms-and-campaigns`). Say this up front when an admin asks for a targeted send.

(The event also has its own emails — `create-event-email` / `update-event-email` — which are the
event's built-in messages, not a targeted send to a list.)

## Phase 11 — Recurring series and duplication

`duplicate-network-event` copies the description, settings, categories, groups, location, **cover
image, logo and attachments**, emails, custom pages, tickets, add-ons, giving options and
registration questions. It is immediate: the copy comes back in the same call as a new draft with
its title prefixed "Copy". **Registrations, bookings, attendees, the waitlist, comments and
reactions do not carry over.** The payment account is set on the copy only when exactly one is
available.

**After a duplicate, show what carried over and what is stale.** List what came across — description,
tickets, groups, registration questions — and flag what is likely out of date: the dates, the ticket
sales windows, and anything time-bound inside the description (speakers, a year, "last time we…").

**There is no title or date override on the duplicate call, and the dates are copied unchanged.**
So a series is a two-step loop per occurrence:

1. `duplicate-network-event` with the source `id`. Send an `Idempotency-Key` so a retry returns
   the first copy instead of making a second. The copy's feed date is its own creation date, not the
   original's.
2. `update-event` on the returned id to set the new `start_date`, `end_date` and a proper `title`
   (it still starts with "Copy"). Ticket sales windows are copied too — check them.
3. Check the copy's registration questions with `list-event-questions`: they come linked to the
   copy's own tickets and add-ons. Fix a link only if one is missing, with
   `update-event-customizable-attribute` (`ticket_ids` replaces the whole list).

**Show every date first.** Before creating anything, list all the occurrences and flag public
holidays and clashes with other events (`list-events` over the same dates), and get a yes on the
list: 40 events created on a misunderstanding stay until each is removed in the back office. Keep
every copy as a draft, report the created ids back as a table, and let the admin publish
when they have reviewed the set. For a group's series, read each copy back with `get-event` and
confirm it is still attached to the group (`group_ids`).

Use the optional `creator_group_id` to record the copy as created from one of the original's
groups (or `null` for community level).

## Where the remaining steps live

Say these up front when they come up:

- **Deleting events and registrations is done in the back office.** From the assistant, cancel with
  `cancel-network-event` (final: the event can never be published again, its title gets a
  "Canceled - " prefix, every registrant is emailed unless cancellation emails are off, and nothing
  is refunded; confirm all of that with the admin first), or take it offline with
  `unpublish-event`.
- **Choice and yes/no registration questions** may be refused; add them in the back office (see
  Phase 3).
- **Waitlist promotion** is done in the back office; the assistant reads the waitlist.
- **Targeted email campaigns** go to a user list and are sent only after a separate yes (Phase 10).
- **Payments and refunds** are processed in the back office and with the payment provider; payment
  status can be recorded on a booking.
- **Uploading images** needs the assistant's code execution with internet access; otherwise add
  them in the back office.
