# MCP capability map — what each module covers

The connectors cover most of the back office: 401 tools on the Admin MCP and 148 on the User MCP,
reading and writing across every module. Some tasks stay in the back office, and knowing which ones
before planning a workflow means nothing stops halfway.

This file records, module by module, what the tools do and what is done in the back office.

**Two standing rules:**

1. **Never infer a parameter from the back-office UI.** Field names differ (`parent_id` for a
   group, `topic_ids` for linked groups, `venue` split out of `location`), and features present in
   the UI are not always in the tool.
2. **Check the tool's schema before promising a workflow.** If the capability is not in the
   schema, it does not exist over MCP — say so up front rather than discovering it at step nine.

## Platform-wide constraints

| Constraint | Detail |
|---|---|
| **Almost no deletions** | One delete tool only: `remove-trusted-external-domain`. Nothing else is deleted, by design: cancel, unpublish, or archive instead. Real deletion is back-office only. Treat every write as permanent. Two bulk tools can **take members off** a group or a user list (`bulk-update-group-members` with `action: "remove"`, `bulk-update-user-list-users` with `remove` or `replace`): the people stay in the community, but use them only for the people the admin named, after an explicit yes. |
| **Files go through storage, not the tool call** | Covers, logos, attachments, embedded news images and Media center files can be attached: `presign-upload`, an upload to storage, then `{"blob_id"}` in the write tool. The upload step needs **code execution with internet access**; without it, files are a back-office step. Files are virus-scanned after the write (seconds, up to a minute). Most image URLs serve a compressed WebP; the full-size original is at `original_url` (news covers, event cover and logo, organization images, forum, post and comment files) and `download_url` (news attachments, media files). Image originals are re-encoded on upload, so they are not byte-for-byte the file you sent; PDFs and other documents come back exactly as uploaded. One upload attaches to one record: sending the same `blob_id` to a second record is refused. See the `files-and-content-migration` skill. |
| **Full payloads** | List tools return complete records — see `token-budget.md`. A few tools take `excluded_fields` to drop heavy fields: `get-customizable-page`, `list-emailing-campaigns`. `list-groups` does not: keep its `limit` at 10 or less. On `get-customizable-page`, send `excluded_fields: ["content", "short_description"]` unless the question is about the page body: the body alone can push the answer past the size the session accepts. |
| **Page size** | `per_page` is capped at **25** on every tool that has it, and a larger value is refused, not trimmed. Newer tools page differently: `limit`/`offset` (events and their registrations, news, forum, media, organizations, comments, reactions, polls; usually up to 100) or `page_size` with an `after` cursor (`list-audit-logs`, up to 100). The User MCP has no `per_page` at all. `list-users` with `per_page: 50` answers *validating "arguments": … maximum: 50/1 is greater than 25*, and `list-audit-logs` with `page_size: 101` the same way against 100. |
| **Page budget** | If answering needs more than about **10 pages** of one list, the approach is wrong: stop, narrow the question (a filter, a group, a date window), or say that a full export belongs in the back office. Never page past `pagination.total_pages`: asking for the page after the last one is refused. |
| **Rate limit** | About 150 calls a minute per person on each connector. Past that, calls are refused with "Too many requests" until the minute rolls over. Wait about a minute, then continue at a slower pace; never retry in a loop, because every refused retry counts against the same budget. A long loop of single calls should stay well under that pace (about 2 calls a second at most). |
| **Only the tools the connector lists** | Use tool names exactly as the connector lists them, and ids that came back from a tool, never guessed ones. Old or invented names (list-companies, get-company, list-network-organizations, list-network-events, list-network-news, list-network-media-files, list-forums-discussions) do not exist and are refused: the organization directory is `list-organizations` and `get-organization`, the others are `list-events`, `list-news`, `list-media-files` and `list-forum-discussions`. `list-media-folder-files` is a User MCP tool; on the Admin MCP use `list-media-files`. |
| **Image URLs dominate several payloads** | `list-groups`, `list-events` and `list-donation-campaigns` embed image objects containing **signed CloudFront URLs of several hundred characters each** — a group carries three such objects (cover, cover-small, logo) with three URLs apiece. Eight groups produce a response many times larger than the useful content. **Keep the page at 10 or less on these three tools** (`limit` on `list-groups` and `list-events`, `per_page` on `list-donation-campaigns`), and never ask for a wide page "just to see what's there". `list-news`, `list-media-files` and `list-network-posts` are as heavy: keep `limit` at about 10. |
| **No free-text filtering** | The API cannot filter or aggregate server-side on open-text custom fields. Filtering members by a free-text company name means walking profiles: slow and expensive. |
| **Permissions always enforced** | The MCP path enforces the admin's back-office permissions. An empty result may be a permission scope, not an empty community. |
| **Writes are audited, with exceptions** | For communities with the Audit log add-on, MCP actions are logged with the surface `mcp_admin` (User MCP: `mcp_user`, the API: `api_admin`); a new entry can take a minute to appear. Some Admin MCP writes (a forum discussion, a membership type, a membership, a campaign, an event) can leave no row, so an empty `mcp_admin` answer is not proof of inactivity: check against a known write. Admin MCP reads leave no record; User MCP reads and searches do ("read", "ai_search_global" under `mcp_user`), so filter `actions` to create, update, delete for "what changed". Say so when an admin asks about traceability. |

## Events — strong coverage

Full lifecycle works: create, update, duplicate, cancel, tickets, capacity, RSVPs, bookings,
attendees, attendance reconciliation, customizable attributes. Per-locale translation works, and
`get-event` with `include_all_locales` shows which languages exist. `get-event-report` gives
attendance, waitlist, capacity and revenue in one call; `create-event-export` produces a
spreadsheet export. RSVPs and bookings send no confirmation email unless you set
`send_confirmation_email: true`; `bulk-create-event-rsvps` registers up to 500 members at once.
Ticket eligibility works through `audience` on `create-event-ticket` (groups, membership types,
roles, clusters), when the network has the visibility restriction feature.

**Paid tickets need a payment account.** Check `list-payment-accounts` before adding a priced
ticket. A priced ticket on a published event with no payment account sends the event back to
draft, and the tool still reports success: re-read the event's status after adding the ticket.

**Attachments:** `update-event` takes `attachments_ids_to_keep`: omitted keeps every attachment,
`[]` removes them all, a list keeps only those ids.

**Done outside the tools:** no waitlist promotion (`list-event-waitlist` reads it) · `select` and `boolean`
registration questions are refused (the tool always sends a text-only `max_length`) · no payment or
refund processing; see `event-lifecycle`. `update-event` only changes the fields you send (it
keeps the feed date when `feedable_at` is omitted).

**Sequencing rule:** a `tickets`-mode event cannot be published without a ticket — `422`.

**Points to know:** `duplicate-network-event` copies the registration questions linked to the
copy's own tickets and add-ons; cancelling an event discards its tickets and add-ons, so a cancelled
copy's questions show no links · `list-events` with `status: cancelled` leaves out events cancelled before they
were published: to count cancellations, read `status` on the rows yourself · publishing a cancelled
event is refused ("This event cannot be published yet"), and a cancellation is final.

See the `event-lifecycle` skill for the full workflow.

## Members and users — strong coverage

Read, create, update, activate. **Bulk tools exist and should be preferred.** There are thirteen, and they behave in three different ways:

| Tool | Items per call | If one item fails |
|---|---|---|
| `bulk-create-users`, `bulk-update-users` | about 500 | All-or-nothing: the whole batch is rolled back |
| `bulk-create-user-experiences`, `bulk-create-user-educations` | one member's list | All-or-nothing for that member |
| `bulk-create-event-rsvps`, `bulk-create-forum-discussions`, `bulk-create-or-update-organizations` | 500 | Each item on its own: the others are still written |
| `bulk-create-news-posts`, `bulk-create-media-files`, `bulk-create-media-folders` | 100 | Each item on its own: the others are still written |
| `bulk-update-group-members`, `bulk-update-group-prospects`, `bulk-update-user-list-users` | 10,000, in the background | Validated up front: one unknown id refuses the whole request |

The per-item tools answer with a mixed result (HTTP 207): read the created and failed counts and
the per-item errors, and resend only the failed items. A failed item, such as a reused upload, does
not undo the others.

`bulk-create-users` and `bulk-update-users` answer with the **full profile of every row** (about
4,000 characters each), so send batches of about 50 to keep the answer readable. An all-or-nothing
error does not say which row failed: split the batch to find it.

**No bulk tool exists** for `update-news-post`, `update-group`, `create-membership`,
`cancel-membership`, `terminate-membership`, `renew-membership`, `create-opportunity` or
`renew-opportunity`.
Many records means one call each: say what the loop will cost, agree a batch size with the admin,
and pace it under the rate limit.

Also experiences, educations, postal addresses, custom attributes, notification settings,
engagement scores. To look a member up by email use `find-user`; `get-user` does not take an email.
`update-user` also works with `key: external_id`. Before looping `find-user` over a file, check on
two or three rows which identifier (email, `external_id` or `previous_id`) the network actually
fills in: a wrong guess misses on every row. `activate-user` needs the member to have an SSO
identifier and a `live_location`: setting both at import makes direct activation possible later.
Some admins have no linked member account, so exclude admins from a member list by linked member
id **or** by email.

**Ids on profile records.** The "user-" education and experience tools (`create-user-education`,
`list-user-experiences` and the bulk creates) take the member's id as `id`; `update-education`,
`update-experience`, `get-education` and `get-experience` take the record's id, and name the school
`school` where the "user-" tools say `school_name` (`create-education` also takes the member
as `user_id` in the body and the field of study as free text). Pass a field of study by name
(`field_of_study_name`); `list-field-of-studies` is one unpaginated answer of thousands of entries,
too large for a session. That list is shared by every Hivebrite community, and
`create-field-of-study` adds to it for all of them: create one only when it is confirmed missing.
**Custom select values**, single-choice ones included, are written as a list holding the exact option (`["Alumni"]`); a plain string or another case saves the field empty while
answering success. **Notification settings** change one member per call
(`update-user-notification-settings`, keys under `preferences`); there is no bulk tool.

`list-users` with `full_profile` returns every custom field and makes each row several times
heavier. Leave it off unless the question needs custom fields.

**List rows are the record.** `list-users`, `list-organizations` and most other list tools already
return the fields a report needs. Do not follow a list with a `get-*` per row: call `get-*` only for a
field the list does not return. The same goes for per-member loops such as
`list-memberships` with one `user_id` at a time: page the network-wide list once and
match on ids.

**Done outside the tools:** no server-side filter or aggregation on free-text custom fields · field-level data-access
restrictions configured on an admin role are **not applied by the API**, so a scoped admin may see
fields through the MCP that the back office would hide from them. Relevant for networks with
strict field-level data policies · **custom-field conditions in `list-users`
`advanced_search_query` are ignored**: a `customizable_attributes.<name>` condition returns
everyone, as if there were no filter. Use `search-users` for those: its filters, custom fields
included, come from `list-user-search-filters` · **no location filter**: `live_location.country` returns no one · no field records whether
an invitation email was sent · **no full export**: "export all members" belongs in the back-office
export, not in a walk through `list-users`.

**Groups:** every group row carries `member_count` · `list-group-members` and
`list-group-prospects` read one group's roster, with `joined_at` · `add-group-members` (up to
1,000, the group's welcome email on by default) and `bulk-update-group-members` (up to 10,000, add
or remove) change it, and `list-network-group-members` reads every group's roster in one paged
list (filter `group_ids[]`, `status[]`, `updated_after`) · `add-group-prospects` adds prospects ·
`list-group-join-requests` reads one group's requests to join, decided with
`approve-group-join-request`, `reject-group-join-request` or `archive-group-join-request`
(`list-approvals` is the community sign-up queue). See `group-management`.

**Journeys** (guided step-by-step paths): `list-journeys` gives each journey with
`started_count`, `completed_count` and its steps, and `list-journey-progresses` who started or
finished one (filter with `journey_ids`, `completed`, `completed_at_after`; a call with `limit: 1`
gives the count from `pagination.total`). `create-journey` makes a draft with its steps (at most
10), `update-journey` changes one (`steps` is the full list: read it with `get-journey` first), and
`publish-journey` / `unpublish-journey` show or hide it; nobody is notified. Journey categories (one
row of journeys each on the journeys page) are `list-journey-categories`, `get-journey-category`,
`create-journey-category` (`name`, optional `row_order_position`; names need not be unique, so list
first) and `update-journey-category` (rename or move); a journey takes them in `category_ids`. A
community without journeys answers 403 `forbidden_entitlement`.

## Counts and trends

A count is a filtered `list-*` call with `per_page: 1`, read from `pagination.total`: for members,
`list-users` with `advanced_search_query` (for activated members: `confirmed_at` `is_not_empty`).
One call, negligible tokens, exactly the back-office number. See the `member-segmentation` skill.
When the admin asks for a trend, build it from filtered totals over successive windows (one call
per window), or say plainly that the trend cannot be computed. Never fall back to counting a list.

**Never derive a count by paging a `list-*` tool.** This is a real documented incident: a network with
~31,000 created users but ~6,000 activated ones was reported wrongly because a list length was used as
a count. On another network the gap was 14,983 records against 5,245 activated members.

**Sign-ins keep only the latest visit.** `visited_since` and a `last_seen_at` condition both read the
member's most recent sign-in, so "signed in since <date>" is countable but "signed in during last
month" is not: a member who came last month and again this month counts only this month. A
month-over-month "returning members" figure therefore cannot be rebuilt afterwards. Record the
"signed in during the last 7 / 30 days" total at each briefing and compare with the recorded one.

`list-engagement-rankings` gives ranked engagement but has sharp edges:

- `scope` is **required** — `Network` or `Topic`.
- `start_date` + `end_date` must be supplied **together**.
- A date window is **not allowed with `scope: Topic`** — returns `400` (*"You can't scope at group level
  with start_date and end_date"*).
- **`scope: Topic` takes no group.** It returns every member's score in every group in one
  unpaginated answer, with `topic_id` and no rank: about 500 rows for 15 groups. Treat it as unusable for a one-group question.
- **`scope: Network` has no limit either.** The all-time ranking lists every ranked member in one
  answer (hundreds of rows); always pass a date window.
- It returns `user_id`, rank and score — **no names**. Join with one `list-users` call filtered on
  `user_ids`, rather than `get-user` per member. The ranking includes admins' own member accounts:
  drop them by `list-admins` linked `user.id` or email.
- **The envelope is `{"rankings": [...]}`** — not the usual `{data, pagination}`. There is no
  `pagination.total`, so the count trick does not apply here.
- **When the module is off or has no data it returns `{"rankings": []}` — success, not an error.**
  This is easy to miss: code that only handles an error path will present "no
  engaged members" as a finding when the truth is "engagement scoring isn't producing data here."

**Always treat an empty `rankings` array as "unavailable", not "zero".** Say so, then fall back to
counting authorship from `list-posts` over a window, and label it as a proxy. Comments are costly to
add: `list-content-comments` covers one post or item at a time (`parent_type` and `parent_id` are
required), so counting comments by author means one call per item. For "recent comments across
the network", read `list-audit-logs` with `resource_types` set to comments (on communities with
the Audit log add-on), then fetch only the threads you need with `list-content-comments`.

**Not available at all:** mobile-app analytics (sessions, DAU/MAU, OS breakdown) · per-account API
usage introspection · dedicated numeric aggregate endpoints.

## Communications — email campaigns and the user lists they go to

Email campaigns (`emailing` in the tools): `create-emailing-campaign` creates a **draft**. `subject` is required; `content` is HTML. You can
link events (`network_event_ids`) and groups (`topic_ids`), and choose which email field to use via
`which_user_email`. Recipients are **not** set at creation.

**Recipients:** `send-emailing-campaign` takes the user lists in `recipients.user_list_ids`. User lists are read with
`list-user-lists` and `get-user-list` (`users_count`) and created with `create-user-list`: a static
list from `user_ids` (up to 1,000, then `add-user-list-users`, or `bulk-update-user-list-users` up to
10,000 or from a `query`), or a dynamic list from a `search-users` query. To read a list's members,
call `search-users` with `{field: user_list_ids, operator: is_one_of, value: [list id]}`.

The workflow: build the segment, draft the campaign with subject and content ready, put the segment
on a user list, show its count, and send after an explicit yes (see `comms-and-campaigns`). **Say
how the send goes out before drafting**, not after. A manually pasted raw-email list does not resolve personalization variables like
`%{First_Name}` — only real user-record recipients do.

The community's email templates are read with `list-email-templates` and `get-email-template`
(the `%{Key}` variables a design expects).

Also available: `create-push-notification` (to `user_ids` or a saved `user_list_id`),
`list-email-deliveries` for post-send tracking, and `notify-user`, which sends the member an
**invitation email** to the community. It is an email, not an in-app or push notification, and not
a message: its only input is which email address to use (`recipient_type`), and it has no message
body. Campaigns created over MCP show the
invitation block by default (`display_invitation`); turn it off if the campaign is not an
invitation. `list-emailing-campaigns` lists the oldest first. `list-email-deliveries` refuses a
date window that is too wide, and takes 5 to 25 rows a page: query a short window and narrow it
with `campaign_id`. Its pagination carries `has_next_page` but no total, and `has_next_page` can be false on a full
page while the next page still has rows: keep reading until a page comes back empty, then count the
rows.

**Email categories:** `list-emailing-categories`, `create-emailing-category` and
`update-emailing-category` work. Filing a campaign under one is a back-office step:
`network_categories` on `create-emailing-campaign` / `update-emailing-campaign` is refused in every
shape tried, and responses return it as `{categories: []}`.

**Admin notifications:** `create-admin-notification` (title, message, optional link) can be
switched off for a community; it then answers 403 "Admin notifications are not enabled for this
network".

**Push answer:** a member without the app comes back with `success: false` and "User has no device
or browser to receive a push notification" in a 200 answer.

**Done outside the tools:** no per-locale writes on campaigns. "Translating" a campaign means creating a second one.

## Content — works, with authoring caveats

News posts, live-feed posts, comments, forum discussions, custom pages: create, update, publish.
Per-locale translate-in-place is confirmed on **custom pages, news posts and events**; the forum
tools take no `locale`.

**Who signs it:** an admin `create-post` publishes **as the member in `user_id`** (required, the
author of the post), not as the organization; use a news post for the organization's voice.
That makes the admin content tools (`create-post`, `create-comment`, `create-forum-discussion` and
their updates) tools for writing **in another member's name**, such as a migration. Anything the
admin posts, comments or replies **as themselves** goes through the User MCP versions of the same
tools; see "Who acts" below. Editing a member's content for moderation stays on the Admin MCP.
A news body over 64 KiB is stored whole.

**Drafts:** only news has a draft state. Admin `create-post` requires `published_at` and refuses a
future value; `update-post` has no unpublish field (unpublishing a post is a back-office step).
`duplicate-news-post` makes a draft with "Copy" prefixed to the subject in each language, and copies
cover, attachments, categories and groups. `create-news-category` defaults to
`available_for_all_groups: false`, so a new category is not offered in groups unless set.
**Heavy rows:** `list-news` (several signed cover links per row, no `excluded_fields`),
`list-media-files` (the same long signed link in `preview_url` and `thumbnail_url`) and
`list-network-posts` (two signed links per attached file): keep `limit` at about 10. No post tool
returns a view count. `list-comments` spells parent types `forums_discussion` /
`communications_news`; `list-content-comments` uses `forum_discussion` / `news`.

**Done outside the tools:** content is written as **raw HTML**, not through the page or email builder — builder
(drag-and-drop) documents do not round-trip cleanly, so editing one through the MCP is risky ·
no per-locale writes on **group descriptions** · no bulk translate.

**Translation coverage:** a missing locale falls back silently to the default language when you
read one locale. `get-news-post` and `get-event` take `include_all_locales: true`, which returns
every language that exists, so coverage of news and events can be checked item by item. For other content (custom pages, groups) it is still not discoverable: say so
rather than producing a confident wrong list.

## Groups (called "topics" in the API) — good coverage

Groups, members and prospects, membership types, categories, group projects. Note the naming: the
API and several tool parameters say **topic** where the product says **group** (`parent_id`, `topic_ids`, `scope: Topic`).

**Creating a group:** `create-group` takes a flat body where only `name` is required; the group
starts **unpublished** and open. `access` is `open`, `private` (members ask to join) or `closed`
(only admins add members); `tabs` switches the group page's tabs on or off. Read it back with
`get-group`, and publish it with `update-group` after a yes. See `group-management`.

**`create-group-follower` is the old name for adding a member:** it makes the person a full
**member**, even in a group that asks for a join request (the request is skipped), sends no welcome
email and answers with an empty body. Use `add-group-members` (one group at a time). There is no separate way to follow a
group.

**Group leaders:** on some communities every group admin's `managed_topic_ids` is empty, so who
leads which group cannot be read from `list-admins`.

**Done outside the tools:** no per-locale writes on group descriptions.

## Group admins — the same tools, scoped to their groups

An admin of one or more groups (`get-me` answers `admin_type: "group"`) connects with the **Use
the MCP** permission and sees every tool. Each call then follows their groups and their rights in
each group:

- **Lists** return only their groups' records and carry `scoped_by_permission: true` (top level, or
  in `meta`). Every count is "in your groups", never the community's.
- **A record of another group** is refused, or answers as not found on the group tools.
- **A community-level resource** is refused (`forbidden_permission`, no `required_group_permission`).
- **A refusal names the right it needs** in `required_permission`, and in
  `required_group_permission` when a right in a group would open it. The community admin grants
  group rights in the back office; report the refusal, suggest asking them, and do not retry or try
  another tool for the same data (`hivebrite-getting-started`, "If you administer groups").

What a group right opens, in the groups the admin manages:

| Module | Group right that opens it | Tools |
|---|---|---|
| The groups themselves | being an admin of the group | `list-groups`, `get-group` (their groups only) |
| Members, prospects, followers | add members | `list-group-members`, `add-group-members`, `list-group-prospects`, `add-group-prospects`, `create-group-follower` |
| Events | events (sharing with other groups is a right of its own) | `list-events`, `get-event`, `create-event`, `update-event`, `publish-event`, `duplicate-network-event`, the ticket, booking, registration and attendee tools |
| News | news | `list-news`, `get-news-post`, `create-news-post`, `update-news-post`, `bulk-create-news-posts` |
| Media center | Media center | `list-media-files`, `list-media-folders`, `create-media-file`, `bulk-create-media-files`, `update-media-file` |
| Forums | forum | `list-forum-discussions`, `get-forum-discussion`, `create-forum-discussion`, `update-forum-discussion` |
| Projects | projects | `list-projects`, `get-project`, `create-project`, `update-project`, the project team member tools, `create-project-export` |
| Opportunities | opportunities (jobs) | `list-opportunities`, `get-opportunity`, `create-opportunity`, `renew-opportunity` |
| Email campaigns | campaigns | `list-emailing-campaigns`, `create-emailing-campaign`, `update-emailing-campaign`, `send-emailing-campaign` |
| Recurring emails | recurring emails | set up in the back office |
| Mentoring | mentoring | `list-mentoring-programs`, `list-mentoring-program-mentors`, `list-mentoring-program-mentees`, `list-mentoring-program-relationships`, `create-mentoring-program-relationship` |
| Memberships | memberships | `list-membership-types`, `get-membership-type`, `list-memberships` |
| Payments | payments | `list-receipts`, `get-receipt`, `list-payment-accounts`, `get-payment-account` |

Each module also has to be switched on for the community. A right the admin lacks in one group can
be held in another: a refusal is about that group.

What stays with the community's admins, whatever the group rights:

| Area | Tools |
|---|---|
| Community settings, clusters | `get-network-settings`, `list-clusters`, `get-cluster`, `create-cluster`, `update-cluster` |
| Roles, the admin roster | `list-roles`, `list-admins`, `get-admin`, `create-admin` |
| The audit log | `list-audit-logs` |
| The member directory and member search, sign-up approvals | `list-users`, `search-users`, `find-user`, `list-approvals` |
| Engagement rankings | `list-engagement-rankings` |
| Donations | `list-donation-campaigns`, `list-donation-orders` and the other donation tools |
| Journeys | `list-journeys`, `list-journey-progresses` |
| User lists (the recipients of an email campaign) | `list-user-lists`, `create-user-list`, `add-user-list-users` |
| Bulk changes to members | `bulk-create-users`, `bulk-update-users` |
| The community's own events and news (not in a group) | the event and news tools, on a record with no group |

A group admin's email campaign is sent to user lists, which belong to the community's admins: a
community admin prepares the list, or sends the campaign.

## Memberships, donations, mentoring — good read, good core write

- **Memberships:** members' memberships (add, update the end date or notes, cancel, renew, end
  today), manual payments (record and list), membership types with their payment options (create,
  update, publish, unpublish), each type's automatic emails and the permissions it grants, the
  community's membership emails, settings, form questions and standard fields, add-ons, donation
  campaigns at checkout, and XLSX exports.
- **Donations:** campaigns (create, update, duplicate), funds, orders, gifts, receipts. Worth
  knowing the model — a **fund** is where the money goes; a **campaign** is what donors give
  through. Multiple campaigns can point at one fund, and how many can run live at once depends on
  the customer's Donations tier.
- **Mentoring:** programs (list, create, update, duplicate; one list covers the community's and its
  groups' programs), the members who can be enrolled (`list-mentoring-program-eligible-users`),
  mentor and mentee profiles (enrol, update answers, accept, pause, end; decline a mentor),
  relationships (create one, create up to 500 with `bulk-create-mentoring-program-relationships`,
  accept, decline, end, reopen), sign-up questions (`list-mentoring-profile-questions`,
  `create-mentoring-profile-question`, `update-mentoring-profile-question`) and the program's
  automatic emails (`list-mentoring-program-emails`, `update-mentoring-program-email`,
  `bulk-update-mentoring-program-emails`). Every tool after the program list takes the program's id
  as `id`. Matching modes are `user_selected` and `admin_assigned`, and **a program's matching mode
  and group cannot be changed after creation** — settle them before creating.

**Done outside the tools:** no translation infrastructure for mentoring programs at all (plain text columns, not
translatable through any channel) · no payment or refund processing · deleting a membership or a
membership type, the offline payment document, add-on pictures and the checkout donations headline
are set in the back office · donation campaigns carry no start or end dates · a relationship that
reads pending in an `admin_assigned` program is handled in the back office · declining a mentee's
application is done in the back office (mentors have `decline-mentoring-program-mentor`).

**Points to know:**

- **Donations:** `create-donation-order` with a `billing_address` is refused: create the order
  without it, then add it with `update-donation-order` · the "in memory of" flag is not kept on
  create or update; `dedication_title` is · `duplicate-donation-campaign` makes a draft copy
  (description, image, categories, funds) whose web address comes from the title, so rename it.
- **Memberships:** `cancel-membership` stops the renewal and the member keeps access until
  `expires_at`; `terminate-membership` ends it today and keeps the record; `update-membership` moves
  `expires_at` (after today) or changes `notes`, with no email · `renew-membership` adds one period
  counted from the current `expires_at` (not today), clears a cancellation, keeps `notes` unless
  sent, and is refused for lifelong memberships and for ones bought with automatic renewal; always
  send an `Idempotency-Key` · cancel, terminate and renew email the member unless
  `suppress_notifications` is true; `create-membership` emails only with `send_confirmation_email`
  true · `create-membership` never renews by itself and, without `expires_at`, runs one period of its
  payment option · `list-memberships` filters on `status` (`active`, `cancelled`, `expired`,
  `retry`) and each row carries `price`, `currency`, `recurring` and `total_paid` · a new membership
  type is a draft until `publish-membership-type`; `unpublish-membership-type` takes it off sale and
  memberships already held run on · payment options live in `payment_options` on
  `get-membership-type` / `update-membership-type` (an option is never deleted: `is_active` false).
- **Mentoring:** mentor and mentee ids are profile ids (the `id` of a profile row), never user ids ·
  writes email members by default; `suppress_notifications: true` skips it, and a past
  `created_at` (an import) sends no email · a relationship is created `accepted` unless `pending` is
  sent, which only a `user_selected` program accepts · profile answers are `custom_attributes`, one
  entry per question id with the value field of its type; select answers are option labels ·
  `create-mentoring-profile-question`: `text` needs `max_length`, select types need `options`, and a
  new question stays off the form until `enabled: true` · `end-mentoring-program-mentor` /
  `end-mentoring-program-mentee` also ends that person's matches and pending requests ·
  `manager_ids` takes admin ids and replaces the whole list on update ·
  `duplicate-mentoring-program` copies the mode, labels, questions, emails, managers and cover as a
  draft ("Copy of …" or the `name` sent), not the profiles or matches.

`list-mentoring-programs`, `list-mentoring-program-mentors`, `list-mentoring-program-mentees` and
`list-mentoring-program-relationships` page with `limit` and `offset`.

`list-donation-orders` takes `campaign_ids` as a list of ids, and
`list-donation-gifts` filters by `fund_ids`, which gives fund totals directly.
`create-donation-order` needs the donor's `user_id`. A member must have an active, activated
account (and the mentoring right, when the community uses roles) to be enrolled as a mentor or
mentee: `list-mentoring-program-eligible-users` lists exactly those members.

## Opportunities, projects and organizations — good read, member-owned content

Opportunities: `get-opportunity-report` (totals: open, expired, pending, rejected, by poster type)
in one call; `search-opportunities` with the back-office filters (`expiry` open/expired, `status`,
`creator_type`, `search`, categories, industries, groups, location; `limit` and `offset`, offset a
multiple of limit and at most 9,900); `list-opportunities` for a full walk or changes since a date
(`updated_after`; `page_size` up to 100 and the `after` cursor); `get-opportunity`;
`list-opportunity-categories`, `get-opportunity-settings`, the opportunity custom fields
(`list-opportunity-custom-attributes`, `get-opportunity-custom-attribute`,
`create-opportunity-custom-attribute`, `add-opportunity-custom-attribute-category`) and XLSX exports
(`create-opportunity-export`, `get-opportunity-export`, `list-opportunity-exports`,
`cancel-opportunity-export`). Every opportunity tool needs the right to manage opportunities, even
to read, and the Opportunities module (`forbidden_entitlement` otherwise). Drafts are never
returned. Projects (`list-projects`, `get-project`, `create-project`, `update-project`, the team with
`list-project-team-members`, `create-project-team-member`, `update-project-team-member`, Excel
exports with `create-project-export`, and the form with `get-project-settings`,
`list-project-custom-attributes` and `create-project-custom-attribute`; changing the settings or
an existing custom attribute stays in the back office), and the organization directory (`list-organizations`,
by far the richest filter surface in the toolset, including SIREN/SIRET/NAF for European
reconciliation).

**Data-quality realities:** `company_name` on an opportunity is **free text** and `organization_id`
is **usually null** — the board is not linked to the organization directory. And opportunities with
`expires_at` in the past keep `status: "approved"`, so expired listings stay visible.

Opportunities are typically **member-created**, so acting on one is intervening in someone's content.
Send SIRET, SIREN and NAF codes as text, not numbers; `update-organization` also works by
`external_id`. `list-organizations` filters on `external_id` (up to 100 values a call), so a
directory sync looks up existing records by your own references and writes them with
`bulk-create-or-update-organizations`, with no `get-organization` per record. A job-feed sync reads
the board once with `list-opportunities`, matches on title and company, and never rescans it before
each create. See `careers-and-opportunities`.

**Points to know:** `update-organization` sets the organization's `status` back to draft unless
`status` is sent again; `bulk-create-or-update-organizations` keeps it · `create-opportunity` needs
`title`, `content` (HTML) and `category_id`; it publishes at once and notifies members unless
`suppress_notifications: true`; `organization_id` names the company and wins over `company_name`;
send an `Idempotency-Key` · editing, closing (rejecting) and approving a listing are done in the
back office; `renew-opportunity` renews an expired one (not a feed-imported one) and brings it back
to the top of the board · `create-project-team-member` adds a member to a project's team at once,
`accepted` and without email, unless `send_invitation: true` invites them (`pending`, emailed);
`update-project-team-member` changes the role only, never the status.

## Finance — read, plus outside Hivebrite logging

`list-receipts` is the only cross-module view of money — **`filter[product_type]`** takes `event` |
`membership` | `donation`, with both `total_incl_tax` and `total_excl_tax`.
`create-membership-manual-transaction` logs cash/cheque on a membership (membership `id`, `amount` as
a decimal string, `currency` the membership's own ISO code, `payment_method_type`; an
`Idempotency-Key`), and `list-membership-manual-transactions` reads them back.
`list-payment-accounts` shows the gateway routing (`gateway`, such as `stripe`; `group_id` for the
accounts a group can use; `limit` and `offset`). Receipts carry no currency.

`update-receipt` sets `payment_status`, so an offline payment can be marked as paid. It cannot set
`external_id` back to empty once filled (text only).

**Receipts cover online checkout and back-office donations.** Donations, memberships and manual
transactions recorded through the assistant have no receipt, so a revenue total for those streams
comes from the module itself (`list-donation-orders`, and `list-memberships`, whose rows carry each
membership's price and amount paid). `update-manual-transaction` (`currency_id` is an id from `list-currencies`) sets the
amount to 0 when `price` is left out: always resend `price`, `currency_id` and the method, then
check it in `list-membership-manual-transactions`.

**Done outside the tools:** no charging, no refunding, no payment retries. Money movement is back office plus gateway.
Failed recurring donations do **not** auto-retry.

## The data model — fully readable, and the key to segmentation

`list-user-data-fields` returns the **entire member profile schema** (not paginated, envelope
`{"fields": [...]}`) with `name`, `display_name`, `type`, `options`, `customizable`, `read_only`.

**This is how you resolve a display name to an API name, and it prevents a whole class of silent
failure.** "Cluster" is filtered as `sub_network_ids` in `advanced_search_query`,
"Citizenship(s)" is `nationalities`, "X profile URL" is `twitter`. An unknown field in `advanced_search_query` fails silently, so guessing produces an
empty result that looks like a finding.

`list-customizable-attributes` spans **17 entity types** via `customized_type`; for `ne_event`,
`ne_ticket`, `bizopp` and `bizopp_kind_config`, pass `customizable_id` to get one record's attributes.
For opportunity custom fields, `list-opportunity-custom-attributes` gives each field with the
categories whose form shows it.
Without it the call is not refused but returns every event's (or ticket's) questions network-wide,
and with no filter at all it returns every type at once. Custom fields carry generated API names
(`_1a2b3c4d__Member_type` style), named in an advanced search in three parts, `customizable_attributes.<type>.<name>`
(`<type>` is `select`, `double_select`, `decimal`, `date`, `boolean` or `text`, as
`list-user-data-fields` gives it). The two-part form the tool's description shows
(`customizable_attributes.<name>`) is dropped without an error and the unfiltered total comes back,
so compare a custom-field count with the unfiltered total before trusting it; custom select `options` are plain strings, where
predefined select fields give `{label, value}` pairs. Values read back in two shapes: a member's
`custom_attributes` is a list of `{id, name, type, value}` objects, an education's is a plain
`{name: value}` map.

Custom fields are created per entity (`create-user-customizable-attribute`,
`create-education-customizable-attribute` and so on). The experience ones
(`create-experience-customizable-attribute`, `update-experience-customizable-attribute`) are not
listed on every connection; where they are missing, experience fields are managed in the back
office.

**Advise `Select` over `Text`** when a custom field will be segmented on later — free-text fields
cannot be filtered or aggregated server-side, ever.

## Settings and configuration — thin

`get-network-settings` returns only id, title, clusters and user lists (with `user_count`).

**Done outside the tools:** no `update-network-settings` tool · locale configuration is not exposed, so adding or
retiring an available language is back-office only · **no feature or plan availability endpoint**,
so no tool says which modules are enabled for the network. That matters when a tool refuses: it can
mean "module is off for this network" or "this admin lacks the permission". Say both are possible
rather than guessing.

## Governance — good

`list-audit-logs` (communities with the **Audit log add-on** only: elsewhere the call is refused
with `403 forbidden_entitlement`, `required_entitlement: audit_log`, so check access before planning
on it), approvals (list, get, approve, reject, link), admins, roles,
`list-deleted-records`, trusted external domains (add, list, and `remove-trusted-external-domain`).

`list-audit-logs` is on the newer API: dates are ISO 8601 in `created_at_from` / `created_at_until`; filters are lists (`actor_types`,
`actor_ids`, `actor_emails`, `actions`, `resource_types` with `resource_ids`, `group_ids`,
`surfaces`); page with `page_size` (up to 100) and pass the previous page's `end_cursor` as
`after` until `has_next_page` is false. Free text in a date
("last week") is refused, but a bare date and a slashed date (`01/11/2026`) are accepted silently,
so always send the full `2026-11-01T00:00:00Z` form. Actions include named verbs beyond
create/update/delete ("login", "approve", "notify", "join_group", "show_profile", "search").

`list-deleted-records` covers members, experiences, educations and organizations only; deletions of
anything else (posts, opportunities, projects) appear only in the audit log under `actions: delete`.
`list-admins` and `get-admin` return the admin type and managed groups but **no permissions**:
which back-office rights an admin holds is not readable over the MCP. `create-admin` takes a name,
an email, an SSO identifier and a linked member only, so every admin it creates is a
**network-wide** admin; a group scope or permissions are set in the back office. `get-me` can
report `admin_type: global` (and, for a super admin, an id not on the roster): find the admin by
email in `list-admins` and read the type there.

## The User MCP — member actions

What a member can do for themselves: post, comment, react, vote, RSVP, join groups, follow members, bookmark.

**Who acts:** the User MCP is also the admin's surface for everything they do **as themselves**
in the community. Engagement exists only here (`react-to-content`, `remove-reaction`,
`create-poll`, `vote-poll`, `create-story`, `comment-on-story`, `create-bookmark`,
`follow-forum-discussion`, `follow-member`, `reply-to-admin-event`, `join-admin-event-waitlist`, `join-group`,
`request-to-join-group`, `create-user-event`). The Admin MCP's nearest tools act for **someone
else**: `create-event-rsvp` and `bulk-create-event-rsvps` register a member,
`add-group-members` places members in a group, `create-poll-on-behalf` creates a poll for a member.
Use them only when the admin explicitly asks to act for other members. When the User MCP is not
connected, invite the admin to add the Hivebrite User connector for the same community and sign in
with their own member login, then ask again; draft the content meanwhile, and never fall back to
the admin tool with the admin's own `user_id`.
`create-post` works for members, `vote-poll` replaces an earlier vote, `create-poll` attaches to a
post or forum discussion the member authored (create that first), and `create-forum-discussion`
takes `suppress_notifications`.

**Points to know:**

- Lists page with `limit` and `offset`, or `page_size` and an `after` cursor, never `page` and
  `per_page`, whatever the connector's own instructions say.
- `list-posts` and `list-community-groups` are image-heavy: keep pages small.
- `list-events` returns cancelled events alongside upcoming ones: check the status before listing an
  event as happening.
- `list-forum-discussions` with `followed_by_me: true` fails with a server error. Read the
  discussions and check followers instead.
- Removing a bookmark is done in the community itself.
- `comment-on-story` is not a public comment: it sends the story's author a **direct message**,
  and it is refused on the member's own story. Confirm the message and its recipient first.
- `list-recommended-connections` answers an empty list, and `dismiss-recommended-connection`
  success, when the community does not use connection suggestions: an empty list is not "no one
  matches".
- `create-user-event` needs `latitude` and `longitude` in an in-person location, or it is refused
  ("Location location is invalid"); it also needs a logo uploaded with `presign-upload`.
- `list-events` rows each carry the event's whole group with its images: ten events make a very
  large answer, and `attending_users_limit: 0` barely helps. Ask for 3. `search-community` returns
  full records too.
- Messages to others: a join request's message goes to the group's managers, an opportunity
  application is emailed to the poster. Show the text and the recipient before sending.

## Schema descriptions that do not match reality

The tool descriptions are mostly excellent, but these are wrong or incomplete.

| Tool | The description says | Reality |
|---|---|---|
| `send-emailing-campaign` | Says user lists are created in the back office only | `create-user-list` creates them, and `add-user-list-users` fills a static one |
| `list-users` `advanced_search_query` | "URL-encoded JSON string"; custom fields as `customizable_attributes.<name>` | Send it as **plain JSON** (the connector encodes it); an encoded query is refused. Custom fields need three parts, `customizable_attributes.<type>.<name>`: the two-part form is dropped and returns everyone |
| `list-users` `full_profile` | Caps `per_page` at 30 | `per_page` is capped at 25 on every tool, with or without `full_profile`; a larger page is refused |
| `update-donation-order` `periodicity` | Enum omits a no-recurrence value | Live data returns `"none"` for one-off gifts |
| `create-event` | Takes `cover_picture` / `logo` by `blob_id` | Without them it **inherits the network default artwork**, so events are not imageless. The create answer shows `null` images until the scan ends |
| `list-admins` | "default per_page=20, max 100" | `per_page` is capped at 25 like everywhere else |
| `list-roles`, `get-role` | "Lists admin roles"; "rights" are permissions | Returns the **member** roles (often only the default "Member" role) and their front-office rights (creating posts, being a mentor and the like); admin permissions are not exposed |
| `list-field-of-studies`, `create-field-of-study` | "The network's fields of study", not paginated | One list **shared by every community**, returned whole (thousands of entries, near-duplicates differing in case, an entry with no name): too large for a session. Pass `field_of_study_name` instead; a created entry appears in every community |
| `list-notifications` (Admin MCP) | Returns `notification_type` | `notification_type` is filled for the older kinds (comments, mentions, posts, events, forum discussions) and empty for newer ones (project invitations, reactions, polls, follows, badges): do not read an empty type as nothing |
| `get-me` | Returns `admin_type` | Can say `global` where `get-admin` says `network` for the same admin |
| `list-engagement-rankings` | Implies a normal list response | Envelope is `{"rankings": [...]}`, no pagination. Empty array on an unavailable module — **success, not error** |
| `list-donation-campaigns` | Lists the useful fields | Also `amounts[]`, `ask_for_tax_number`, `enable_dedication`, `public`, `discarded_at`, plus two signed image URLs. `goal_amount` is a **string**. `fund_ids` is often `[]` — campaigns can exist with no fund linked. |

**A convention that differs from the rest of the toolset:**

- **`list-users` `order` is inverse.** Bare field name sorts *descending*; the `-` prefix sorts
  *ascending*: `order: "-id"` returns the lowest ids first.

The earlier notes that `list-audit-logs` takes `DD/MM/YYYY` dates and comma-separated filters, and
that `list-donation-orders` `campaign_ids` must be a comma-separated string, are out of date: both
now take ISO dates and lists of ids.

## Quick decision table

| The admin asks for… | Do this |
|---|---|
| A count or total | A filtered `list-*` with `per_page: 1`, read `pagination.total` — never page a list |
| A trend or aggregate | Filtered `pagination.total` per window, compared |
| Everything, as a spreadsheet | The back-office export; the MCP is for narrowed questions |
| A named list of people | `list-users` / `list-engagement-rankings` + join for names |
| To email a computed segment | Draft the email campaign, put the segment on a user list (`create-user-list`), show its count, and send after an explicit yes — say how first |
| To upload files or images | `files-and-content-migration` — needs code execution with internet access; otherwise back office |
| To post, react, vote, RSVP or join a group as themselves | The User MCP tool; if it is not connected, invite the admin to add it; if they can't or won't, the Admin MCP route under their own member account (`hivebrite-getting-started` Step 2) |
| To delete anything | Done in the back office, by design (except removing a trusted domain); offer cancel / unpublish / archive, and confirm every write first |
| Which modules are on | No tool reports it; infer cautiously from tool refusals |
| Translation coverage | News and events: `include_all_locales: true`, item by item. Other content: explain that a missing language shows the default one |
| A community-wide number, from a group admin | The figure for their groups, said as such; the community figure comes from a community admin ("Group admins" above) |
