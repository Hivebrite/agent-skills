---
name: group-management
description: Manage groups across a Hivebrite community — audit group health, find leaderless or dormant groups, spot admin overload, place new members into the right groups, find future co-leaders, and recommend archive/merge/revive per group. Use when the user asks about groups, chapters, topics or sub-communities, group admins or leaders, which groups are dead or growing, who should co-lead, or getting members into groups.
metadata:
  category: Events and programs
---

# Group management

Groups are called **topics** in some tools (`topic`), and the term appears in parameter names:
`parent_id`, `topic_ids`, `scope: "Topic"`, `parent_type: "Topics::Topic"`; the group tools
themselves (`list-groups`, `get-group`, `list-group-members`) say group. Some communities rename
groups Chapters, Hubs or Cohorts: use their label. Answer the admin in product names (groups,
members, clusters), whatever the tools call them.

**Start from each group's purpose.** For an audit or a cleanup, ask: *"What is each group meant to
achieve for its members?"* (a peer network, a local chapter, a project team). The outcome number is
**the groups meeting their purpose: an engaged core of members and an active leader**, out of the
groups reviewed. Record today's value and re-check in 30 days (`hivebrite-getting-started`,
"Outcome first, then proof"). Post counts and member counts are signals. Placing one member or
creating one group is a one-off task: skip this.

Every write here (placing members, creating or updating a group, posting a starter) is final:
confirm it with the admin first, showing which records and how many, and back up current values
before an update (see `hivebrite-getting-started`, Step 3 rule 1).

## What the tools actually return

**`list-groups`** — each row is the whole group: name, description, `access` (open, private or
closed), `secret`, `published` and `published_at`, `public`, `suggested`, **`member_count`**,
categories, images, `contacts` (with `contacts_title`), partners, location, `tabs`,
`landing_page` and `default_notification_frequency`. Narrow with `search` (part of the name,
ignoring case), `category_ids`, `published` (`false` for drafts) and `updated_after`. Page with
`limit` and `offset`; `pagination.total` is the number of matching groups.

**Keep `limit` at 10 or less.** Rows are large (descriptions, three images with long signed links,
contacts, partners) and no field can be left out: a response past about 100 KB fails. Lower it
when descriptions are long. For one group, `get-group` returns the same fields.

**`updated_at` and `updated_after` are not activity signals.** Members joining or leaving do not
count as a change, and a bulk change can stamp every group at once, so a group's update date says
nothing about whether anyone used it.

Fields worth reading in an audit:

- **`published: false`** marks a **draft group**. Draft groups are invisible to members and are a
  common source of "why can't anyone find it?"
- **`tabs`** — each tab of the group page (events, forum, news, Media center…) with `enabled`. A
  group with every tab switched off offers members nothing to use, which is worth flagging.
- **`contacts`** — the members shown as contacts on the group page. A group with no contact and no
  group admin has nobody visibly in charge.
- **`member_count`** — the current member count, on every row. Use it for every "groups by size"
  question: no counting call is needed.

**`list-group-members`** — the members of **one** group (`id`), one row per member: `user_id`,
`status`, `joined_at` and `added_by_type` (`admin`, `user` when they joined by themselves,
`membership_type`, `user_list`, or `null` for imported or seeded rows). Rows carry ids, not names:
resolve the ones you show with one `list-users` call on `user_ids`. By default only current members;
`status: ["left"]` lists those who left or were removed, `["member", "left"]` both. Page with
`page_size` (up to 100) and `after` set to the previous page's `pagination.end_cursor` while
`pagination.has_next_page` is true; `pagination.total` is the count. `updated_after` returns the
memberships changed since a date.

- **`joined_at` is on every row**, which is what makes "members who joined this group recently"
  answerable without extra calls.
- **Counting new joiners in one call:** `updated_after` set to the window start with
  `page_size: 1`, then read `pagination.total`. Check `joined_at` on a few rows: a notification
  change also counts as an update.

**`list-group-prospects`** — the people a group wants to reach who are not members yet (invited
or suggested), same paging. Members are never prospects.

**`list-network-group-members`** lists the members of **every group** in one paged list, ordered
by `group_id` then `user_id`: filter with `group_ids[]`, `status[]` (`member`, `prospect`, `left`,
several at once; `member` by default) and `updated_after` (exclusive), page with `page_size` (up to
100) and `after`, and read the count from `pagination.total`. Use it when one walk must cover many
groups, or to export every roster; for one group, prefer `list-group-members`. Match rows on
`group_id` and `user_id`, not `id`. Some removals delete the row and never show as `left` (a removal
from a member's profile in the back office, a deleted group or member): for an exact sync, check
`list-audit-logs` too and walk the whole list from time to time.

When `meta.scoped_by_permission` is true, the admin's rights cover only some groups or members:
say the list is not the whole community.

## Play 0 — Check for duplicates first

Before any audit, scan the names for **duplicates and near-duplicates**. They are common: two
distinct groups both named "Paris Chapter", say, with identical descriptions, both unpublished.

Duplicates are worth catching first because they distort everything downstream — member counts split
across two groups, activity looks half as strong, and a "dormant group" recommendation may really be
"this is the abandoned copy". Report them as a merge candidate with both ids, and say which one has the
members.

## Budget the calls

A three-axis health check across 80 groups is 240+ calls, more than one session can carry. So:

1. `list-groups` first, and **tell the admin how many groups there are**.
2. Agree a scope: all groups if there are under ~20, otherwise the largest N, one category, or a
   named shortlist.
3. **Say what you scoped to in the output.** "The 15 largest groups" is clear and useful. Implying
   full coverage when you sampled makes the audit misleading.

## Play 1 — Group health scan

Score each group on three axes:

| Axis | How |
|---|---|
| Members | `member_count` on the `list-groups` row, no extra call |
| Recent activity | `list-posts` with `group_id`, `created_at[gt]` set to the window start and `per_page: 1`: read `pagination.total` |
| Leadership present | `list-admins` with `type: "topic"`, once for all groups: each admin lists its `managed_topic_ids` |

That is one call per group plus two in total, and each answer is a few hundred bytes. Posts carry
`comments_count` and `likes_count` but no view count.

Some communities do not record which groups each group admin leads: every `managed_topic_ids` comes
back empty. Then the leadership axis cannot be read from the tools: say so, score the other two
axes, and ask the admin who leads each group that fails them.

**A group failing all three is the finding. Failing one is noise.** Report only the ones that fail
two or more, and close with the outcome number: groups meeting their purpose today against the
starting value, with a check-in date.

Recommend per group:

| Signal | Recommendation |
|---|---|
| Few members, no activity, no distinct purpose | **Archive** |
| Low activity, topic overlaps another group | **Merge** — name the target group |
| Members visiting but no posts | **Revive** — a facilitation gap. Draft the first post. |
| Members visiting, admin absent | **Reassign the leader** |

**Group activity is not a field** on the group object. Say what you used instead — posts filtered to
the group, and its memberships crossed with recent visits — and show only the groups that need
action, each with a reason and an owner.

The revive case is the most valuable and most missed. Visiting members plus zero posts means the people
are there and nobody is starting conversations — so draft a conversation starter rather than just
flagging it. For a group with history, look at what generated the most replies over the last 90 days
and build the starter on that theme. Recycling a proven theme is legitimate facilitation, not a
shortcut.

**The admin posts the starter as themselves, through the User MCP**, after approving the draft:
`create-post` with the group's `group_id`, or `create-forum-discussion`, and `create-poll` on that
post or discussion for a quick poll. Not the Admin MCP `create-post`: it writes in the name of the
member in `user_id`, so a wrong id publishes under the wrong person, and it skips what a real member
post goes through. If the User MCP is not connected, invite the admin to add the Hivebrite User
connector for this same community, sign in with their own member login and ask again; draft the
starter meanwhile.

## Play 1b — Quiet groups whose members still visit

Groups with **no post in 21+ days** whose members signed in this month: the members are there and
nobody is starting anything.

1. Quiet: `list-posts` with `group_id`, `created_at[gt]` 21 days ago and `per_page: 1` reads a total
   of 0 (check `list-forum-discussions` with `group_ids` and `created_at_after` too).
2. Members visiting: the group's member ids (`list-group-members`, up to 100 a page) crossed with
   `list-users` on `user_ids` and `visited_since` the first of the month. It costs a few calls per
   group, so run it on the quiet groups only, and say how many you checked.
3. **The last topic that got replies**: `list-posts` with `group_id` over the last 90 days (the list
   has no useful order: read every page and rank locally) by comments_and_replies_count, or the
   group's discussions by `comments_count`.
4. **Who should post it**: the group's admin (`list-admins` with `type: "topic"` and
   `managed_topic_id`), checking they signed in recently; if none has, say the group needs a leader
   (Play 2).

Draft one conversation starter per group built on that topic, and say which group admin should
post it. If that is the admin you are working with, they post it as themselves through the User MCP
(as in Play 1); otherwise hand them the draft to pass on. Outcome check in 30 days: members who replied.

## Play 2 — Leaderless and overloaded admins

Two opposite situations, both easy to miss on a dashboard.

**Leaderless:** groups with no group admin at all, or whose admin has not logged in for 45+ days.
`list-admins` with `type: "topic"` (25 per page at most, whatever its description says) gives each
admin's `managed_topic_ids`; a group in nobody's list has no leader. An admin's linked `user` can
come back with `id: null`, so match by email (`find-user`) before checking last-seen with
`list-users` (`visited_since`). Leaderless groups decay faster than any other kind.

**Overloaded:** members who are group admins in more than three groups at once. Four or more is a
lot to sustain, and sharing the load early is far easier than reviving a group afterwards. Get
this by grouping `list-admins` output by member.

## Play 3 — Growth stagnation

Groups with **no new member in 60 days**: `list-group-members` with `updated_after` set to 60
days ago and `page_size: 1`. A total of 0 means nobody joined (or changed anything) in that window,
in one call per group. A non-zero total also counts notification changes, so check `joined_at` on
those rows before calling it growth. Growth stagnation is usually the first sign of
relevance decay — earlier than activity dropping — so it is a leading indicator worth watching.

Report current member count and last-join date per group, and recommend: reposition, promote, or
merge.

## Play 4 — Size versus activity

Pull the top 5 groups by member count and the top 5 by posts in the window, then **flag any group
that appears in one list but not the other**.

Large-but-quiet groups are where content effort currently earns the least. Small-but-busy groups are
where it is working and probably under-supported. That mismatch is the whole insight.

## Play 5 — Placing members into groups

Members in at least one group stay markedly longer than isolated members, and **the first week
decides** whether a new member becomes a contributor or an occasional visitor. So this play has a short shelf
life — run it weekly on a genuinely recent cohort.

1. `list-users` for joiners in the last 7 days (see `member-segmentation` for the grammar).
2. For each, check `list-user-groups` — who is in nothing.
3. Read their profile (headline, job, interests) and match against `list-groups` names and
   descriptions.
4. **Suggest two specific groups with a reason each.** Generic "join a group" does nothing;
   "you mentioned product management — the PM Circle and Founders group are both active" works.
5. Place them with `add-group-members`, one call per group (`id` and the `user_ids`). This is the
   Admin MCP on purpose: it places **other members** in a group. When the admin wants to join a
   group **themselves**, that is the User MCP `join-group` (or `request-to-join-group`), not this
   tool.
   - **The group's welcome email goes out by default** (`send_confirmation_email` is `true`). Ask
     the admin whether members should be notified, and send `false` to add them silently, for
     example when you send your own welcome; then draft a short welcome mentioning the group.
     The tools don't return the text of that email: ask the admin to read it in the group's
     settings in the back office (**Welcome email**) before sending it.
   - Show the plan (each member, the group, the total, and whether the welcome email goes out) and
     place them only after a yes.
   - Members already in the group are counted in `skipped_count`, so a retry is safe. Any id that is
     not a member of the community refuses the whole call and changes nothing.
   - The answer gives `applied_count`, `skipped_count` and the new member count: that is the
     read-back of who was placed.

Also worth running on engaged but isolated members: 3+ logins in the last 30 days but in fewer than
two groups.

**Adding many members at once:** `add-group-members` takes up to 1,000 ids per group;
`bulk-update-group-members` with `action: "add"` takes up to 10,000 as one background operation (it
needs an `Idempotency-Key`, and the result shows in `list-group-members` a few minutes later).
Dry-run the names against members first. Several groups take one `add-group-members` call each;
prospects go in with `add-group-prospects`. **Removing members** is `bulk-update-group-members` with
`action: "remove"`: removed people stay in the community and are listed as former members. Use it
only for the people the admin named, show each one and the count, save their ids first (so they can
be added back with `add-group-members`, with `send_confirmation_email: false` to skip the welcome
email), and send it after an explicit yes. **Prospects** (people the group wants to reach) are read
with `list-group-prospects` and added with `add-group-prospects`, which notifies no one; a current
member in the list refuses the whole call (422 `user_already_member`), so take members out first
with `list-group-members`. **Requests to join a group** are read with `list-group-join-requests`
(one group; pending by default, `pagination.total` is the count) and decided one at a time with
`approve-group-join-request`, `reject-group-join-request` or `archive-group-join-request` (set
aside, final). Prospects are not requests, and `list-approvals` is the community sign-up queue. Show
each request (who, when, their message or answers) and act on the admin's yes for that one; ask
whether the applicant should be emailed (`send_email`: `none` by default, `default` or `custom`). A
request that carries `community_join_request_id` comes from someone who is not a member yet: approve
or link their request to join the community first (`member-onboarding`), then decide the group
request.

**A second account.** Before adding someone the admin named by name or email, search members by
their name. When two records look like the same person, show both (activation, sign-in count,
cluster) and ask which one to add.

**Hiding a member from one group's directory** (staff or facilitators, for example) is a member
setting: `update-user` with `config.opt_out_of_group_directories`, a list of
`{"topic_id": <group id>, "visible": false}`; `bulk-update-users` takes the same `config` for
several members. Only the groups listed change, and a group the member does not belong to is
ignored without an error. Read the current values with `get-user`, confirm, and save them first.

**Who a group's directory shows** is set in the back office:

- Members who have not activated their account appear only when the community's People Directory
  option **Display all users** is on.
- With autonomous groups enabled, the group's members page has **Users displayed in the
  directory**: **All users**, or **Restricted** by filters such as clusters.

**Use `add-group-members`, not `create-group-follower`.** The follower tool is the old name for
adding a member: it makes the person a **full member**, even in a group that asks for a join request
(skipping that request), sends no welcome email, and its answer is empty, so nothing confirms what it
did. Being in a group is being a member: there is no separate way to follow a group.

## Play 6 — Finding future co-leaders

Members who posted or commented 5+ times in the last 60 days but hold **no** leadership role — a
role your community uses (for example group admin). Do not assume roles such as mentor or ambassador
exist; let the admin name the ones they use. Cross contribution (`list-posts`, and comments)
against `list-admins`, excluding staff. `list-content-comments` reads the comments of **one** post,
event or article at a time, so counting comments by author means one call per item: limit it to the
group's most active posts in the window and say so.

Then be concrete: which group, why them, and what co-leading would involve. "Would you co-lead X?"
with no shape attached gets declined. Base the group suggestion on what they actually engage with.
**Suggest the role, do not grant it:** a role also carries back-office visibility rights, so it is
the admin's call, after the member agrees.

## Creating a group

`create-group` takes a flat body where only `name` is required. Everything left out takes the back
office default: open access, **unpublished** (a draft only admins see), not secret, not public, no
category. The other fields:

- `access`: `open` (anyone joins), `private` (members ask to join) or `closed` (only admins add
  members). `private`, `closed` and `secret` need the option switched on for the community,
  otherwise the call is refused (`group_access_disabled`).
- `tabs`: a list of `{name, enabled}`, for the tabs of the group page to switch on or off.
- `contacts`: `{user_id, title}` for the members shown on the group page, with `contacts_title`
  for the block's heading. A contact who is not in the group joins it.
- `category_ids` (from `list-group-categories`), `location`, `partners`,
  `default_notification_frequency` (`none`, `instant`, `daily` or `weekly`).
- Images (`logo`, `cover_picture`, `cover_picture_small`) are uploaded with `presign-upload` first
  and sent as `{"blob_id": …}`; an image reads null until its virus scan is done.

Send an `Idempotency-Key` so a retry does not create a second group. Show the name, access, tabs and
settings, create it after a yes, and leave it unpublished for the admin to publish; the group stays
until removed in the back office. After creating it, read it back with `get-group` and check
the access, tabs and settings. The page members land on is set with `update-group`
`landing_page`, one of the values `list-group-landing-pages` returns.

`update-group` changes only the fields sent. **`category_ids`, `contacts` and `partners` replace the
whole set**, so read the group with `get-group` first, save its current values, show the current and new
values, and update after an explicit yes, sending the full list you want.

## Rules

- **Count via `pagination.total`, never by paging.** One call instead of a page-by-page walk that
  can exceed what the session can carry.
- **Recommend, do not execute.** Archiving, merging and role changes are the admin's calls.
- **"Archive" means unpublish** with `update-group` (`published: false`), after saving the group's
  current values and getting a yes; deleting a group is done in the back office.
- **Group-scoped categories are context-sensitive.** A category scoped to one group only appears
  within that group's context, which matters when duplicating content between levels.
- **Adding a group to an event grants that group's admins edit rights on it.** Mention it when
  linking events to groups.
