---
name: my-events
description: Help a member with their Hivebrite community's events. Use when a member asks what events are coming up, who is going, wants to sign up or join a waiting list, add an event to their calendar, check their tickets or bookings, or host or edit their own event.
---

# Your community's events

This runs on the Hivebrite **User MCP**, as the member. Signing up, joining a waiting list and
hosting an event all happen **in the member's own name**, so each one is shown to the member and
confirmed before it is sent.

## Two kinds of event

Every event from `list-events` has an entity_type:

| | Organised by the community (`admin_event`) | Created by a member (`user_event`) |
|---|---|---|
| Details | `get-admin-event` | `get-user-event` |
| Who is going | `list-admin-event-participants` | `list-user-event-participants` |
| Sign up or withdraw | `reply-to-admin-event` | `reply-to-user-event` |
| Waiting list | `join-admin-event-waitlist` | none |
| Calendar links | `get-admin-event-calendar-links` | none: give the event's url |

Use the tool that matches the entity_type. The other one answers "not found".

## Finding events

`list-events` returns only events that have not finished.

- **Keep pages small.** Pass `limit` 3 to 5 and `attending_users_limit` 0. Each event carries
  its cover and logo in seven sizes, so four events come to about 40 KB.
- **Drop cancelled events.** They are still listed, with status cancelled and often a title
  starting "Canceled - ". The first results can all be cancelled ones. If a
  page is mostly cancelled, ask for the next page with `offset` or narrow the search instead of
  showing them.
- **Narrow:** `query` (title and description), `starts_after` and `starts_before` for "this
  weekend" or "in March", `group_ids` or `parent_scope` `my_groups` for the member's groups,
  `category_ids` (from `list-event-categories`). Group, category and pinned filters leave member
  events out.
- **"What am I signed up for":** pass the member's own user id (from `get-my-profile`) as
  `attended_by_user_ids`. "What I created": `created_by_user_ids`. Any other member's id is
  refused.
- Each result gives participation_type: rsvp means the member can sign up here; tickets means
  booking happens in the community, not here.

`get-admin-event` adds what a list result lacks: whether replies are open, places left
(remaining_tickets), whether a waiting list is on (waitlist_enabled), and the member's own
registration (my_registration). Read it before signing someone up.

## Who is going

Only when the organizer published the attendee list: a list result shows it under participants
(show_participants and total_count). When the list is not published, the participants tool answers
"Event not found", which means hidden, not missing.
Say "the organizer has not made the guest list public".

When it is published, you get **first names and last names only**, and the last name is often just
an initial. No photos, no profiles, no headlines. To say more about someone, search for them with
`search-members` and say the match may not be the same person.

## Signing up

1. Check the event: the event is rsvp, replies are open, and the member is not already registered.
2. Show the member what you are about to do: "Sign you up as attending *<title>*, <date, in
   their timezone>. Show your name on the guest list?" Wait for a yes.
3. `reply-to-admin-event` or `reply-to-user-event` with `state` `attending` (or `maybe` when
   the event offers it), and `visible` as the member chose.

- **Withdrawing** is the same tool with `state` `cancelled`. Confirm that too.
- **A ticketed event cannot be booked here.** The reply tool answers "This event does not take
  replies". Send the member to the event's url to book.
- **The event is full, or replies have closed:** the reply comes back as a conflict. Say which one
  and offer the waiting list if there is one.

## Waiting list

For a full community event with waitlist_enabled, `join-admin-event-waitlist` puts the member on
the list. Confirm first, and check `my_registration` in `get-admin-event` before offering it: the
tool also accepts a member who already holds a place, and there is no tool to leave the list once
joined, so only offer it to someone who is not registered. If the member cannot join, the tool says why, and each reason means
something different:

- **places are still available:** sign up instead;
- **registration has closed:** nothing more can be done here;
- **already on the list:** nothing to do.

Cancelling a reply (`reply-to-admin-event` with `state: cancelled`) frees the place straight away,
when the organizer allows members to cancel.

Member-created events have no waiting list.

## Calendar

`get-admin-event-calendar-links` with `timezone` set to the member's timezone (from
`get-my-profile`) gives a Google link, a Yahoo link and a calendar file to download. Give the
links straight away: the calendar file link **expires about an hour later** (its `expires_at` says when). For a member-created event
there is no calendar tool, so give the event's url.

## Bookings and payments

`list-my-bookings` lists the member's ticket bookings, with what they paid, the payment state
and the seats each covers. For upcoming bookings pass `ends_after` set to now; for past ones
`ends_before`; for one event, `event_id`. An empty list means no ticket bookings; a simple RSVP is
not a booking. Use `attended_by_user_ids` on `list-events` for that.

Refunds, cancelling a paid booking and changing seats are handled in the community. Point the member to
the event page or the organizer.

## Hosting your own event

`create-user-event` publishes an event in the member's name **at once**, and there is no tool
to delete it. Treat it as permanent.

1. **Gather** title, description, start and end, the timezone (default: the member's own, from
   `get-my-profile`), and the place, or none for an online event.
2. **A logo is required.** Get it with `presign-upload` (filename and content type), then upload
   the file to the address it returns. That upload needs the assistant's **code execution with
   internet access**. If the assistant cannot upload a file, say so plainly. The member can create
   the event in the community instead, or you can draft the whole event for them to paste.
3. **Decide who is told.** By default members can be notified. Ask. Use `suppress_notifications`
   `true` to tell no one, or `targeted_user_ids` to notify specific people. Community admins are
   always notified, for moderation. Never notify people the member did not choose.
4. **Show the draft in full** (title, description, dates with the timezone, place, who will be
   notified) and wait for a yes. Then create it and give the event's url.

**Changing it later:** `update-user-event` changes only the fields you send, and only on an
event the member created. Show each field's current and new value, keep a backup of the current values in the
conversation so they can be put back, and send only once the member confirms.

Members can be stopped from creating events on some communities: the tool then answers with a
permission error. Say so; do not retry.

## Done in the community app

Booking or paying for tickets, refunds, checking in, messaging attendees, cancelling or deleting
an event, and calendar links for member events. Say so and point to the community.
