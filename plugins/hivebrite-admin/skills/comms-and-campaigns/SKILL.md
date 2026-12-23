---
name: comms-and-campaigns
description: Draft and dispatch communications from a Hivebrite community — email campaigns, push notifications, invitation emails, and operational updates to event participants — including the user lists a send goes to. Use when the user wants to email members, draft or send a campaign, notify a segment, send a welcome or check-in or re-engagement message, warn event participants of a change, or asks why a send did not go out.
metadata:
  category: Communicate
---

# Communications and campaigns

**Group admins:** call `get-me` before the first read; when it answers `admin_type: "group"`, a
group admin with the group right for email campaigns drafts and manages their groups' campaigns.
User lists, which a campaign is sent to, belong to the community's admins: a community admin
prepares the list or sends the campaign. Never retry a refused call or reach the same data through
another tool.

**Read this before you draft anything.** Who an email campaign (`emailing` in the tools) can be sent
to decides the whole workflow, so settle it first and tell the admin up front, before any drafting.
Answer in the names the admin sees: email campaigns, members, groups, community.

**Before a campaign or a sequence**, ask "What should members do after reading this?" (come back,
register, renew, give). The outcome number is **members who did it after the email**, counted the
same way before and after (registrations for the linked event, renewals, sign-ins since the send),
never opens or clicks. Record today's value (`hivebrite-getting-started`, "Outcome first, then
proof"). An operational update (a time change) skips this.

## Recipients come from user lists

`create-emailing-campaign` creates a campaign **draft**. `send-emailing-campaign` sends it to
the user lists named in **`recipients.user_list_ids`**. So an email to a segment goes through a user list, and
the assistant can build that list itself:

1. **Reuse a list that already exists** when one matches the audience: `list-user-lists` (filter
   with `search` on the title, `list_type` `static` or `dynamic`), then `get-user-list` for its
   `users_count`. Show the list and its count.
2. **Otherwise create one** with `create-user-list`, under a title that says what it is for
   ("Spring gala — unregistered 2025 attendees"); titles are unique in the community. First show
   the title, the list type and how many members it will hold, and create it only after an
   explicit yes: a list names real members and stays visible to other admins. The same yes covers
   the `add-user-list-users` or `bulk-update-user-list-users` calls that fill it.
   - A **static** list holds the members you put on it: send the segment's first `user_ids`
     (up to 1,000), then `add-user-list-users` for up to 1,000 more per call, or
     `bulk-update-user-list-users` with `action: "add"` for larger sets (up to 10,000 ids, or a
     `query`, as one background operation).
   - A **dynamic** list follows search criteria: send `list_type: "dynamic"` and a `query` built
     with `list-user-search-filters` (the `search-users` shape, see `member-segmentation`). Its
     members change as people match, which suits a recurring send.
   - Read the list back with `get-user-list` (`users_count`) before the send, and show the count.
   - A list stays in the community until removed in the back office, and it is visible to other
     admins. Leave `group_auto_add_rule` out unless the admin asks for it: it fills a group with
     the list's members, silently.
3. **Push instead of email** for members with the mobile app: `create-push-notification` takes the
   computed segment directly as `user_ids` (or a list as `user_list_id`).

`bulk-update-user-list-users` with `action: "remove"` or `"replace"` takes members off a list
(`replace` keeps only the members given, which can empty most of it): say how many will leave and
send it only after an explicit yes. Before it, back up the current members (`search-users` with a
condition on the field `user_list_ids` for this list, keeping their ids), so they can be put
back with `add-user-list-users`. Before an `update-user-list`, back up the list's current
values (`get-user-list`): `group_ids` and `category_ids` replace the whole set.

The workflow:

1. Build and show the segment, with its count.
2. `create-emailing-campaign` with the subject and HTML content ready.
3. Find the user list, or create it after a yes on its title, type and member count, and show its
   `users_count`.
4. After a separate, explicit yes on the campaign, the list and the count, `send-emailing-campaign`
   with the list's id in `recipients.user_list_ids`. Or hand over the back-office edit URL when the
   admin wants to review the design there first.

The back-office edit path follows this shape — note the route is `letter_emailings`, not `emailings`:

```
https://<network-host>/backoffice/networks/<network_id>/letter_emailings/<campaign_id>/edit
```

Take `<network-host>` and `<network_id>` from `get-mcp-context` (using its `network_host`, or the
whitelabel `client_fqdn` when the community has one).

**Watch out for pasted address lists:** if the admin pastes raw email addresses as recipients, the
campaign **is not personalized**. Variables like `%{First_Name}` only resolve for recipients that are
members of the community. Say so, so the admin can choose between a quick send and a personalized one.

## What you can send end to end

| Need | Tool | Notes |
|---|---|---|
| Mobile push to a segment | `create-push-notification` | Pass `user_ids` (your computed segment) or `user_list_id`, never both, a `url` on the community's own address, and an `Idempotency-Key` so a retry does not send twice. Only members with a device or browser registered for push receive it (`has_mobile_devices` on `list-users` shows the mobile app only); the answer says, per member, whether it was scheduled ("Notification was scheduled") or not ("User has no device or browser to receive a push notification"): report both counts. It goes out at once and cannot be recalled: test it on your own member account first, then confirm the text and the recipient count. |
| Invitation email | `notify-user` | Re-sends the member the community's standard **invitation email** (to join or activate their account). Its only choice is which address (`recipient_type`); it takes **no title or message of your own**, so it is not a way to tell someone something, and never a replacement for a campaign. |
| Message to fellow admins | `create-admin-notification` | A back-office notification with a title, a message and an optional link (for example the campaign's edit URL), to admins from `list-admins`. Each call notifies again. Some communities do not have admin notifications switched on: the call then answers "Admin notifications are not enabled for this network", so send the message another way and say so. |
| News article | `create-news-post` | Editorial, persistent, linkable — the organization's voice. |
| Email categories | `list-emailing-categories`, `create-emailing-category`, `update-emailing-category` | Create and rename the categories campaigns are filed under: check the list for a duplicate first, confirm the name, and before a rename keep the current name in a local backup file so it can be restored. File a campaign under one with `network_categories` on `create-emailing-campaign` or `update-emailing-campaign` (see below). |
| Delivery tracking | `list-email-deliveries` | After a send, whoever completed it. Query a short date window (a wide one is refused as too large) and narrow it with `campaign_id` or `status` (for example `bounced`); `per_page` is 5 to 25. There is no total, and `has_next_page` can say false on a full page: keep reading the next page until one comes back empty. |

Not on this list: `create-post`. On the Admin MCP it publishes **in the name of the member in
`user_id`** (required, the author of the post), not the organization's. Use a news article for an
organizational announcement. When the admin wants to post the message on the feed or in a group
**as themselves**, that is the User MCP `create-post`, not the admin one by default. If the User MCP
is not connected, invite them to add the Hivebrite User connector for this same community, sign in
with their own member login and ask again, and draft the post meanwhile. If they can't or won't (or
it isn't available on their community), do it through the Admin MCP under their own member account,
as `hivebrite-getting-started` Step 2 describes.

**From the assistant, a written message reaches a computed set of people** as a push (app users
only) or as an email campaign sent to a user list: an existing one that matches, or one created for
the send (see "Recipients come from user lists").

## Drafting a campaign

`create-emailing-campaign` — body under `emailing_campaign`. **`subject` is required.**

- `content` — the body, as **HTML**. The assistant writes the HTML; the visual editor is in the back
  office.
- `from`, `from_name`, and the reply-to address and name (`reply_to: <address>`,
  `reply_to_name: <name>`)
- `which_user_email` — which address to use: `primary_email`, `email`, `email2`, `email3`,
  `email1then2`, `email1then2then3`, `email2then1`, `email3then2then1`, `email1and2`,
  `email1and2and3`. The fallback chains matter for alumni communities where personal addresses change —
  `email1then2` tries the primary and falls back.
- `topic_ids[]` — link to groups
- `network_categories` — the email category, sent as `{"categories": [{"id": 123}]}` with an id
  from `list-emailing-categories`. The schema describes a single category object; send the list
  shape. On `update-emailing-campaign` it replaces the current category.
- `network_event_ids[]` — link to events. Use this for event comms so the campaign is associated with
  the event.
- `display_invitation` — adds the invitation button (to join the community). It is **on** when left
  out, so send `display_invitation: false` for anything addressed to existing
  members, such as an event update.

**Recipients are not set at creation.** Do not attempt to pass them here.

**Listing campaigns:** always call `list-emailing-campaigns` with `excluded_fields` set to `content`
and `recipient_ids`. Without it the answer is usually too large and the call fails, whatever the page
size. Read one campaign's body with `get-emailing-campaign` instead. The list comes **oldest first**
(`per_page` 25 at most): for the latest campaigns, read `pagination.total_pages` and ask for the last
page.

The campaign is created with `sent_date` null, which is what makes it a draft and what
`send-emailing-campaign` requires (`not_sent` state).

**Images:** never put an image link read from a tool (a group cover, a news attachment) in
`content`. Those links are signed and expire, so the image breaks after sending. The admin adds
images in the back office's email builder, on the draft.

## No per-locale campaigns

The campaign tools take **no `locale` parameter**, so "translate this campaign into French" from the
assistant means **creating a second campaign** in that language, and saying so to the admin.

This differs from events, news posts and custom pages, which *do* accept a `locale`. Forum
discussions take none either: they are written in one language. If an admin expects the same across
content types, explain the difference rather than silently producing a second campaign they think is
a translation.

## Writing the message

- **Reference the specific thing.** "You've been to three events this year" beats "we miss you". If
  you built the segment, you have the detail — use it.
- **One ask.** A message with three calls to action gets none of them.
- **Short.** Community email is skimmed.
- **State the variables you used** so the admin can check they will resolve — and remember they only
  work for user-record recipients.
- **Never invent facts about a member.** If a good message needs something only the admin knows, ask.

## Common jobs

**Operational update to event participants** — "we changed the time". Get the people on that event
with `list-event-attendees-by-event` (ticketed) or `list-event-rsvps-by-event` (RSVP,
`state: attending`); read the event's `participation_type` first, as each tool refuses the other
kind. Draft the campaign linked via `network_event_ids`, with `display_invitation: false`, and hand
off the send. For attendees with the mobile app, a push to their member ids completes fully; say who
it will miss. **External guests** (rows with no member) can be reached by neither a push nor a user
list: hand their email addresses to the admin. **Lead with the change, not with pleasantries** —
this is the one case where brevity matters most.

**Welcome sequence for new joiners** — segment with `created_at is_in_last_n_days` (see
`member-segmentation`), then draft. Include one group to join and one upcoming event, so the welcome
always gives a next step.

**Check-in with members who have heard nothing** — members with no recent delivery. `list-email-deliveries`
gives what was sent; expect to filter locally. Keep it light: reopening the conversation is the goal,
not converting anything.

**First-time engagers this week** — members who just engaged for the first time. Meeting them at the
moment they raised their hand is the highest-value welcome there is.

**Renewal reminder for members who went quiet** — renewals due in the next 30 days from members with
no login in 60 days.

1. The renewals: one walk of `list-memberships` with `status` [`active`] (`page_size` 100, the
   `after` cursor), kept locally to rows with `expires_at` in the next 30 days; leave out
   `recurring` true (they renew themselves) and say how many rows had no `recurring` (see
   `membership-growth`, Play 1, which also checks each plan's automatic reminder emails first).
2. The quiet ones: `list-users` with those ids as `user_ids` (25 a call) and `visited_since` 60
   days ago; whoever is not returned has not logged in for 60 days. Leave out `do_not_contact`.
3. **Show the recipients count and the revenue at stake** (each membership's `price`, per
   `currency`) before anything else, and record both as the starting value.
4. Draft the campaign with `create-emailing-campaign` (`display_invitation: false`), reminding them
   of **2 or 3 specific things the community delivered** this year: events held (`list-events` with
   `ends_after` a year ago), news published, a group or program that grew. Ask the admin to confirm
   each fact; never invent one. Confirm the draft before creating it.
5. Put the recipients on a user list (see "Recipients come from user lists") and show its count.
   The send waits for the admin's explicit yes on the final wording, the list and the count.

Close on renewals: at the check-in (the day after the last expiry date), how many of them renewed
and the revenue kept, against the starting value, tagged *Organization outcome*. Opens and clicks
are supporting signals.

## Rules

- **Say how the send will happen first, not last** (an existing user list, a new one, or a push),
  so the admin plans around it before any drafting.
- **Never send without explicit approval of the final wording.** Show the text, the list or segment
  and the recipient count, and confirm. A send is final: email and push cannot be recalled, and the
  assistant has no delete (`hivebrite-getting-started` Step 3 rule 1).
- **Say how many recipients** before anything is dispatched. "This will go to 1,240 members" is the
  sentence that catches mistakes.
- **Check `do_not_contact`.** Members carry this flag; respect it and say that you did.
- **Offer drafts, never dispatch unprompted.** Confirm a draft before creating it too: it stays in
  the back office until someone removes it there. Dispatching always waits for an explicit yes.
- **Close the loop on the action, not the email.** Tie the message to the one ask it is for, note
  where the segment stands today (for example how many have registered), and set a check-in: "in
  two weeks, 40 recipients, 6 registered before the send, 19 now". Lead the result with that
  number and its area (*Member value* or *Organization outcome*); deliveries, opens and clicks from
  `list-email-deliveries` are supporting signals, never the result.
