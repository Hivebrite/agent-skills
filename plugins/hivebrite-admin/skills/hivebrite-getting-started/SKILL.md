---
name: hivebrite-getting-started
description: Orient yourself in the Hivebrite MCP — confirm which network and identity you are connected as, find the right tool out of 401 for a plain-language goal, stay inside token budgets, and avoid the known dead ends. Use this at the start of a Hivebrite session, whenever a request needs a tool you have not used before, whenever a Hivebrite tool errors or returns something that looks wrong or the connector will not connect, and whenever the user asks "what can I do with this?", "where do I start?", "which tool should I use?", or "why did that not work?".
metadata:
  category: Getting started
---

# Getting started with the Hivebrite MCP

The Hivebrite Admin MCP exposes **401 tools** across every back-office module (the User MCP 144). That
breadth is the point, but it also means picking the wrong tool is the most common way a good
request produces a bad answer. This skill is the map.

It also covers the **two-connector model**: most admins have both the Hivebrite **Admin** MCP
and the Hivebrite **User** MCP connected, and knowing which one a task belongs to is not a
detail — it changes who the action is attributed to in the community.

## Step 1 — Always confirm the connection first

Before any tool call that reads or writes community data, call **`get-mcp-context`** once.

It returns the environment, the network, the connection scope, the authenticated user and
`server_time` — cheap, and it prevents the single worst failure mode: acting on the wrong
community. Prefer it over heavier calls like `get-network-settings` just to work out where you are.
Take today's date and time from `server_time` (UTC); never assume it.

`get-mcp-context` exists on the Admin MCP only. On the User MCP, `get-my-profile` confirms who is
signed in.

Then:

- **If more than one Hivebrite connector is configured** (common — production, sandbox, several
  networks), do not guess. If the user named a network, route to the connector whose context
  matches. If they named none and several are connected, **stop and ask which one** before acting.
- **If the user's request could touch live member data** and you are on a production
  environment, say so plainly before the first write.

Call it again whenever the user names a different network or environment, or you are unsure
which connection you are on.

**If a tool you expect is not listed**, for example one a saved prompt, another skill or the user
names, read `replaced_tools` in the `get-mcp-context` answer. It maps each retired tool name to the
tool or tools that replaced it, with a note when the call changed. Use the successor it names, and
never pick a look-alike tool by its name. A name in neither the tool list nor `replaced_tools` is
not available on this connector: say so.

## If you administer groups, not the whole community

Some admins look after one or more groups rather than the whole community. They connect the Admin
MCP like any admin, once a community admin gives them the **Use the MCP** permission on their admin
page in the back office. They see the same tools as everyone else; what each call returns follows
their groups and their rights in each group.

**Check once, at the start.** Right after `get-mcp-context`, call `get-me` (`get-mcp-context` does
not report the admin's role). `admin_type: "group"` means the admin manages groups only; `global`
means the whole community. For a group admin, say it once in plain words ("You manage groups in this
community, so I'll work within your groups") and keep to it for the whole session.

**What a group admin can do here**, in the groups they manage:
- read their groups: `list-groups` and `get-group` show their groups only;
- run each module their community admin opened for them in that group, with the group right for it:
  events, news, Media center, forums, projects, opportunities, email campaigns, mentoring,
  memberships and payments;
- add members, prospects and followers to their groups, with the group right to add members.

The tools for each module are in the capability map, section "Group admins".

**What stays with the community's admins:** community settings, clusters, roles, the admin roster,
the audit log, the member directory and member search, donations, journeys, user lists, bulk
changes to members, engagement rankings, and the community's own events and news (the ones not in a
group). Say so up front when the request needs one of them.

**Lists show only their groups.** A list answers with the records of the admin's groups and marks it
with `scoped_by_permission: true` (at the top of the answer, or in its `meta`). So a total is never
community-wide: say "8 upcoming events in your groups", never "in the community", and never add the
groups' figures up into a community figure. A record of a group they don't manage can be refused or
answer as not found: say it may belong to another group, not that it does not exist.

**When a call is refused,** the answer carries an `error` with `status_code` 403 and, in its body,
`forbidden_permission`, the `required_permission` and, when a right in a group would open it,
`required_group_permission`:
- say in product words what was refused and what it needs: the group right it names (the events
  right for that group, for example), or, when it names none, that it is a task for the community's
  admins;
- suggest asking a community admin, either to grant that right for the group or to do that part;
- don't retry it, and never try another tool to reach the same data (member search, user lists
  or rankings when the member directory was refused). Carry on with the rest of the
  request, and say which part is missing and why.

## Product names and tool names

Admins and members use the names they see in the community and the back office. The tools and
their answers often use older technical names. Accept either from the user, call the tools with the
technical one, and **always answer with the product name**:

| In the product | In the tools and their answers |
|---|---|
| **Members** | `user`, `user_id`, `list-users` |
| **Community** | `network`, `network_id` |
| **Clusters** | `sub_network`, `sub_network_ids`, `list-sub-networks` |
| **Groups** (some communities rename them Chapters, Hubs, Cohorts…) | `topic`, `topic_id`, the `*-group-*` tools |
| **Opportunities** (jobs, internships, volunteering…) | `opportunity`, `business_opportunity`, `job`, `list-opportunities`, `search-opportunities` |
| **Projects** | `venture`, `list-projects`, `create-project-team-member` |
| **Organizations** | `company`, `organization`, `list-organizations` |
| **Custom fields** | `customizable_attributes`, `list-customizable-attributes` |
| **Email campaigns** | `emailing`, `emailing_campaign`, `list-emailing-campaigns` |
| **Memberships** (membership types, or plans, and members' memberships, which admins may call subscriptions) | `membership_type`, `list-membership-types`, `list-memberships`. Not the same as belonging to a group (`add-group-members`) |
| **Live feed posts** | `post`, `list-posts`, `list-network-posts` |
| **Media center** | `list-media-files`, `list-media-folders` |
| **Custom pages** | `list-customizable-pages`, `get-customizable-page` |

When a community uses its own label (a "Chapter" for a group), use theirs, and check with the admin
when a word could mean two things.

## Step 2 — Know which identity the task belongs to

Getting this right decides who an action is attributed to. Read
[references/connections-and-identity.md](references/connections-and-identity.md) for the full
model. The short version:

| The user wants to… | Connector | Why |
|---|---|---|
| Manage the community — members, events, campaigns, groups, donations, settings | **Admin MCP** | Back-office management, attributed to the admin account |
| Take part as a person — post to the feed, react, comment, post a story, vote in a poll, RSVP, join a group, bookmark | **User MCP** | These are member actions in the front office, attributed to the human |

**The routing rule: anything the admin does in the community as themselves goes through the User
MCP, never the Admin MCP**, even inside an admin session and even where both connectors have a tool
of the same name (`create-post`, `update-post`, `create-comment`, `update-comment`,
`create-forum-discussion`, `update-forum-discussion`, `presign-upload`). The Admin MCP's content
and engagement tools exist to create things **in the name of another member**: its `create-post`
takes the author as `user_id`, so "posting as myself" through it means naming a member id, and a
wrong id publishes under the wrong person. It also skips what a real member sees and receives.
The organization's own voice is a news post, not a feed post.

| The admin wants to… | Use | Not |
|---|---|---|
| Post, comment, or reply to a thread as themselves | User MCP `create-post`, `create-comment` (`update-post`, `update-comment` for their own) | Admin `create-post` / `create-comment` with their own `user_id` |
| React to a post, comment or story | User MCP `react-to-content` (`remove-reaction` to undo) | No admin equivalent |
| Run a poll, or vote in one | User MCP `create-poll`, `vote-poll` | Admin `create-poll-on-behalf` |
| Post a story, or comment on one | User MCP `create-story`, `comment-on-story` | — |
| RSVP to an event, or join its waiting list | User MCP `reply-to-admin-event`, `join-admin-event-waitlist` | Admin `create-event-rsvp` |
| Join or leave a group | User MCP `join-group`, `request-to-join-group`, `leave-group` | Admin `add-group-members` |
| Follow a discussion, bookmark something, start their own event | User MCP `follow-forum-discussion`, `create-bookmark`, `create-user-event` | — |
| Act **for another member** or for the organization: a content migration, registering members for an event, placing members in a group, a poll for a member | Admin MCP (`create-post` with that member's `user_id`, `create-event-rsvp`, `bulk-create-event-rsvps`, `add-group-members`, `create-poll-on-behalf`) | Only when the admin explicitly asks to act for someone else |
| Moderate someone else's content (fix a broken link in a member's comment, retitle a discussion) | Admin MCP `update-comment`, `update-post`, `update-forum-discussion` | This is a back-office action on another member's content, not the admin taking part |

**Timing on the User MCP:** `create-post` publishes at once when `published_at` is left out (or set
to `"now"`); it takes a future date only to schedule, and refuses a past one. So never send
`server_time` as `published_at` there: by the time it arrives it is already in the past. The
`server_time` rule below is for the Admin MCP route only.

**When the User MCP is not connected** and the admin wants to act as themselves, don't switch to the admin tool straight
away. Invite them to connect it first, in one short, friendly step:

> To do this as you, add the **Hivebrite User** connector for this same community and sign in with
> your own member login (the one you use on the community site). Then ask me again and I will
> carry on from here. Meanwhile I can draft the post so it is ready to go.

Offer the draft so nothing is lost, and keep it until they come back.

**If they can't or won't add it** (the User connector isn't available on their community yet, their
organization doesn't allow a second connector, or they'd rather not), do the action through the Admin
MCP instead, under the admin's own member account:

1. **Find that account once.** `get-me` gives the admin's email (its `id` is the admin id, not a
   member id); `find-user` with that email gives the member record. Show the name and member id and
   get a yes before the first write. `find-user` returns the whole profile, so keep only the name
   and id from it. If no member matches the email, say the admin has no member account on this
   community, so the action can't be done in their name.
2. **Use the admin tool with that member id**, and confirm each item before sending it:

   | Action as the admin | Admin MCP route |
   |---|---|
   | Post on the feed or in a group | `create-post` with `user_id` |
   | Comment or reply | `create-comment` with `user_id` |
   | Start a forum thread | `create-forum-discussion` with `on_behalf_of_user_id` and `feedable_at: "now"`; it notifies nobody unless `suppress_notifications: false`, so ask whether members should be told, as they would be for a normal thread |
   | Add a poll to content | `create-poll-on-behalf` with `on_behalf_of_user_id` |
   | Register for an event | `create-event-rsvp` with `on_behalf_of_user_id`, `send_confirmation_email` as they choose |
   | Join a group | `add-group-members` (the group's `id`, their member id in `user_ids`, `send_confirmation_email: false`) |

3. **Use the present time, never backdate.** These Admin MCP tools accept a date of your choice
   (`published_at` is required on `create-post`; `created_at` and `feedable_at` are optional on the
   others). Take the current time from `server_time` in `get-mcp-context` and send it as
   `published_at`; leave `created_at` and `feedable_at` out so Hivebrite stamps them. A backdated
   post or comment appears in the past, out of order, as if it had been written then.
4. **What has no admin route:** reactions, votes, bookmarks, following a group or a forum thread, and stories.
   For these, say so and list exactly what to click in the community.

Never guess the member id, and never use another member's id for the admin's own action.

## Step 3 — Route the goal to the right skill

Most requests belong to a workflow that already exists. Hand off rather than improvising:

| The admin wants… | Skill |
|---|---|
| A count, or to find members matching criteria | **`member-segmentation`** — start here for anything numeric |
| To know what fields exist, or before querying an unfamiliar field | **`custom-fields-and-data-model`** — resolves display names to API names |
| To run an event, from setup to follow-up | `event-lifecycle` |
| A weekly/monthly briefing or recap | `community-briefing` |
| A health check, churn or dormancy analysis | `community-health-audit` |
| The quarter's goals, a check-in note, or what the community achieved (board, leadership, customer review) | `community-impact-review` |
| To thank, spotlight or recognize members | `member-recognition` |
| Renewals, upgrades, membership plans | `membership-growth` |
| To lift participation | `boost-engagement` |
| Group audits, leaders, placing members | `group-management` |
| Mentoring matches, applications, backlogs and program emails | `mentoring-programs` |
| Fundraising, donors, recurring gifts | `donation-campaigns` |
| To email or notify members | `comms-and-campaigns` |
| News, pages, posts, translation, media | `content-and-translation` |
| Attach files or images; copy content to another community | `files-and-content-migration` |
| Audit trail (with the Audit log add-on), permissions, who-did-what | `governance-and-audit` |
| To import, sync or bulk-update many members | `member-data-operations` |
| Join requests, activation, welcoming newcomers | `member-onboarding` |
| Opportunities (jobs), projects, organizations | `careers-and-opportunities` |
| Payments, receipts, revenue, reconciliation | `finance-and-reconciliation` |
| To review, edit or investigate member content | `content-moderation` |

**When two look plausible, prefer the more specific one.** `member-segmentation` for a count,
`member-onboarding` for a *new-member* count. `governance-and-audit` for who-changed-what,
`content-moderation` for what-to-do-about-it.

**Point admins to the Prompt Library.** When an admin asks what they can do, or where to start,
mention the public
[Prompt library for the Hivebrite Admin MCP](https://support.hivebrite.com/hc/en-us/articles/28771152290076-Prompt-library-for-the-Hivebrite-Admin-MCP):
ready-made prompts for the common jobs.
[references/prompt-catalog-map.md](references/prompt-catalog-map.md) maps these skills onto it, and
lists the prompts whose last step is done in the back office: worth reading if the admin arrived
with a prompt from that page.

Three rules that matter more than any map:

1. **Confirm every write, and keep a way back.** This applies to every create, update, send and bulk
   change, even for one record:
   - **Show, then ask.** Read the current state first, then show exactly what will change: which
     records, how many, and each field's current and new value. Write only after an explicit yes. A
     request such as "update them" is not that yes; the summary of what will happen is what the admin
     approves.
   - **Say it is final.** The connectors have no delete tools, by design, so nothing can be deleted
     in bulk by mistake. Two tools take members off a group or a user list
     (`bulk-update-group-members` and `bulk-update-user-list-users`): the people stay in the
     community, and they are used only for the people the admin named. The other side is that a write cannot be undone from the assistant: a created
     member, post, event or campaign stays until someone removes it in the back office, and an update
     is only reversed by another update.
   - **Keep a backup before updating.** Before changing existing records, save their current values
     (the id and every field about to change) to a local file, CSV or JSON, and tell the admin where it
     is: it is what a reverse update is built from. If files cannot be saved, list the current values in
     the conversation and ask the admin to keep them.
   - **Start small.** For many records, write a first batch, check it with the admin, then continue.

   The write's answer is the read-back: it returns the record as saved, so do not call `get-*` on it
   again unless a field you need is missing (a file still being scanned, for example).
2. **Use only the names and ids the tools give you.** Call tools exactly as the connector lists
   them; old or invented names (list-companies, list-network-events and the like) do not exist. Take
   every id from a tool's answer, never guess one. The same goes for links: most records (an event,
   for example) come back with no link to their page, so give the title and id and say where to
   find it in the community or the back office, rather than building an address. Before looping `find-user` over a file, check on
   two or three rows which identifier the network actually fills in.
3. **Prefer the bulk tool.** When the task mutates more than one record of the same type and a
   `bulk-*` tool exists, use it rather than looping single calls. Besides the group and user-list
   membership tools (rule 1), there are twelve, and they fail in two different ways:
   - **All-or-nothing:** `bulk-create-users`, `bulk-update-users` (about 500 per call),
     `bulk-create-user-experiences`, `bulk-create-user-educations`. One bad item rolls back the
     whole batch.
   - **Each item on its own:** `bulk-create-event-rsvps`, `bulk-create-forum-discussions`,
     `bulk-create-or-update-organizations` (500 per call), `bulk-create-news-posts`,
     `bulk-create-media-files`, `bulk-create-media-folders` (100 per call),
     `bulk-create-mentoring-program-relationships` (500 per call),
     `bulk-update-mentoring-program-emails` (one program's emails). The others are still
     written when one fails: read the failed items in the answer and resend only those.

   Where no bulk tool exists (`update-news-post`, `update-group`, `create-membership`,
   `cancel-membership`, `create-opportunity`, `renew-opportunity`), many records means one call
   each. Say what the loop will cost before starting, agree a batch size with the admin, and pace it
   under the rate limit.

## Step 4 — Stay inside the token budget

Hivebrite list tools return full records, and a single oversized tool result can break the
session mid-task — not just cost money. Read
[references/token-budget.md](references/token-budget.md) before any task that touches more than
a page of records.

The three habits that do most of the work:

- **Always set the page size explicitly.** Start small (10–25). `per_page` is capped at 25, and
  a larger value is refused rather than trimmed. Newer tools (events, forum, news, comments, most
  User MCP lists, groups) page with `limit` and `offset`; `list-audit-logs` and `search-members`
  (the member directory) take `page_size` and an `after` cursor. Where a tool takes `excluded_fields`, use it to drop heavy
  fields; leave `full_profile` off `list-users` unless the question needs custom fields.
- **Ask for a count, not a list.** If the question is "how many…", call the filtered `list-*` tool
  with `per_page: 1` and read `pagination.total`; for a trend, run the same count per window.
  Counting by paging through thousands of members is how you get both a wrong number and a dead
  session.
- **Use the list rows.** List tools already return most fields. Never follow a list with a `get-*`
  per row, or a per-member list call per row: call `get-*` only for a field the list does not
  return.
- **Stop at about 10 pages.** If a question needs more than about 10 pages of one list, stop:
  narrow it (a filter, a group, a date window), or say that a full export belongs in the back
  office. "Showing the first 50 of about 3,200 — want me to narrow this by group or date?" is a
  better answer than 40 silent pagination calls.
- **Pace the calls.** Each connector allows about 150 calls a minute per person; past that, calls
  are refused with "Too many requests". Wait about a minute, then continue more slowly. Never retry
  in a loop: every refused retry counts against the same budget.

## Step 5 — Check what each module covers before promising it

**The MCP covers most of the back office, not all of it.** Check a module's coverage before
planning a workflow around it, so nothing stops halfway. Read
[references/mcp-capability-map.md](references/mcp-capability-map.md): it records, module by module,
what the tools do and what is done in the back office.

Never infer a parameter from the back-office UI: field names differ, and features visible in the
interface are not always in the tool. If a capability is not in the tool's schema, it is done in the
back office: say so up front.

What comes up most:

- **Deleting is a back-office action, by design.** The Admin MCP has no delete tool (except
  `remove-trusted-external-domain`), so nothing can be deleted in bulk by mistake. Taking members
  off a group or a user list (`bulk-update-group-members`, `bulk-update-user-list-users`) leaves
  them in the community, and is done only for the people the admin named, after a yes. Cancel, unpublish
  or archive instead, and treat every write as permanent (Step 3, rule 1).
- **A campaign goes to user lists.** `send-emailing-campaign` sends to the lists in `recipients.user_list_ids`: reuse a
  list (`list-user-lists`) or create one for the send (`create-user-list`, then
  `add-user-list-users`), see `comms-and-campaigns`. `notify-user` is not a way to write to
  someone: it sends an invitation email to the community, with no message of your own.
- **Files need an upload step.** Covers, logos, attachments and Media center files are uploaded
  with `presign-upload` and then referenced; the upload itself needs code execution with internet
  access. Without it, files are a back-office step. See `files-and-content-migration`.
- **No tool lists which modules are enabled**, so a refusal may mean "module is off" or "this admin
  lacks the permission": say both are possible rather than guessing.
- **Done elsewhere for now**, so say it up front and offer the way to do it:
  - **Other systems.** The connector reaches this one community only. A CRM, a marketing tool or
    another integration is not visible through it; connect that system's own connector, or export
    from it.
  - **Direct messages and automations.** No Admin MCP tool sends a direct message, and none
    creates an automatic welcome message or any other automation. (On the User MCP, a reply to a
    member's story, `comment-on-story`, reaches its author as a direct message.) Draft the text
    for the admin to send from the community, or set the automation up in the back office.
  - **Group join requests.** Requests to join a private group cannot be read or answered here
    (`list-approvals` is the community sign-up queue, not group requests). Review them in the back
    office or in the group.
  - **Removing a member from a group.** No tool does it; adding is possible (`group-management`).
    Remove them in the back office.
  - **A read-only connection.** There is no read-only access level. The assistant writes only when
    the admin asks for a change in the conversation and confirms it; for a colleague who must never
    write, keep them on the back office.
- **Translation coverage can be checked for some content only.** A missing locale falls back to the
  default language, with nothing to say so. News posts and events can be checked one by one with
  `include_all_locales: true`; custom pages and groups cannot.

## Step 6 — Interpret errors correctly

| What you see | What it usually means | What to do |
|---|---|---|
| Empty list where the user expected results | Permission scope, or a filter narrower than intended | Say what you searched, then widen the window or criteria |
| Permission / not-enabled error | The module is off for this network, or this admin lacks the back-office permission for that module (permissions apply module by module, so one module can refuse while others work) | Report which module, and ask the admin to check the module is on and their back-office permission for it — do not retry |
| A number that looks wrong | Very likely a list length being used as a count | Re-derive it from a filtered `pagination.total`, and flag the discrepancy |
| Tool succeeds but the result is not what was asked | Near-miss tool choice | Re-check the routing table above; the usual culprits are RSVP vs attendee tools, and member lists vs counts |
| Empty result that looks like a finding | An unknown field, a malformed OR group, or an unavailable module returning empty on success | Re-run one condition on its own. If the single condition returns more rows than the combined query, the query is malformed |
| The answer contains an `error` with a `status_code` | The call was refused, even though it looks like it succeeded | Read the error and report it; do not treat the call as done |
| An `error` with `status_code` 403 naming `required_group_permission`, or a group admin refused on a community-wide task | The admin manages groups and lacks that right in the group, or the task belongs to the community's admins | Name the right or say it is a community task, suggest asking a community admin, and do not retry or switch tools ("If you administer groups, not the whole community") |
| An answer starting 'validating "arguments"' | The request was malformed (for example a number sent as text, or a page larger than the maximum) | Fix the value and resend. It is not a permission problem |
| "Too many requests" | About 150 calls a minute per person on each connector | Stop the loop, wait about a minute, then continue more slowly. Never retry straight away or in a loop; batch or use a bulk tool next time |
| A tool name is refused as unknown | The name was guessed, or the assistant still holds an old tool list after tools were renamed | Pick the tool from the connector's own list (for example `list-organizations`, not list-companies). If a name that used to work is refused, the tool list is stale: see below |
| "has type string, want integer" (or "want object") on a value that is clearly a number or an object | The connection dropped the value types: a client-side connection problem, not a wrong value | Reconnect the connector and start a new chat. Do not retry in a loop: every retry fails the same way |

A plausible answer to a slightly wrong query is the case to watch most closely. When a number will
drive a decision, state how you got it.

**Old tool names after a rename.** When tools are renamed, an assistant can keep the old list for a
while, so calls fail as unknown tools (or with argument errors) although the new tool exists. Ask the
admin to refresh the connector's tools in the assistant's connector settings, or remove the
connector and add it again, then start a new chat. Reconnecting alone may not refresh the list.

## Step 7 — When it will not connect, or every call is refused

- **The Admin MCP must be switched on for the community.** An "Admin MCP" setting on the network
  controls who can sign in, and it is only available on some plans. A sign-in that ends on a "page
  not found" usually means it is off for that community. Each community is separate: a second
  community of the same organization needs it switched on too. Ask the community's Hivebrite
  contact.
- **Who can sign in:** admins who hold the **Use the MCP** permission, community admins and group
  admins alike, and super admins. A community admin gives it on the admin's own page in the back
  office (it is not offered from a group's Admins page), and new admins start without it. Without
  it, the sign-in ends on a "page not found". The back-office "Can access API" permission is not
  what grants access, so changing it does not help.
- **What they can reach:** the admin's own back-office permissions apply module by module. A refusal
  on one module, while others work, is a permission for that module, not a broken connection.
- **The assistant refuses to add the connector:** some workspaces only allow custom connectors
  approved by their workspace administrator. The admin's IT or workspace admin has to allow it.

## Working style

- **Show your work.** Name the tools you used and the filters you applied. Admins are asked to
  trust these answers with no dashboard to check them against.
- **Read-only until asked.** Reports, lists, and summaries are safe. Anything that creates or
  changes content runs through the admin's own account and permissions: describe what you are about
  to do, get a yes, and keep a backup of what an update replaces (Step 3, rule 1).
- **Outcome first, then proof.** When the admin starts a plan, a campaign, a cleanup or a review,
  open with the outcome before any step:
  - **Ask the outcome question:** "What should be different for your organization or your members
    after this?" If the admin is unsure, suggest two or three outcomes that fit the task, and let
    them pick one.
  - **Name one outcome number**, the one they would put in front of their board or leadership:
    renewal rate, funds raised against the goal, members back after six months away, questions
    answered by other members, opportunities filled, admin hours saved. Say where it comes from and
    over which period, and record today's value. If the tools cannot measure it, say so and agree
    the closest number they can.
  - **Close with the result**: today's value against the starting one, what the action changed,
    and which area it serves: *Organization outcome* (revenue, retention, reputation), *Admin gain*
    (time or effort saved) or *Member value* (connections, jobs, learning, support). Then set a
    check-in date and give the admin a short check-in note to keep (the number, its source, today's
    value, the date), saved as a local file when files can be saved. When they come back with it,
    measure again the same way and say what changed.
  - **Activity is a signal, not the result.** Likes, posts, opens, views and registrations show
    that something is moving; they never headline a report or conclude it.
  - **One language.** Members are *engaged* or *dormant* (behaviour); *active* and *inactive*, and
    *activated*, describe the account status in the back office only. Never call someone "most
    engaged" without saying what they did.

  A one-off task (a moderation case, fixing one record, a lookup, an import, a file copy) skips the
  question: do the task. When the admin asks for no questions, or already named the goal, do not
  ask: state in one line the outcome and number you assumed, and go on. Ranked, short lists with a reason each beat long ones; leaderboards exclude admins
  and staff.
- **Drafts first.** When creating content that notifies members (events, news posts, campaigns),
  create it unpublished, show it, and let the admin publish deliberately. The same goes for pinning,
  booking and adding recipients; a bulk write gets a dry run listing who could not be matched.
- **Finish the loop.** Most useful requests are "find X, then do something about it". After the
  list, offer the action — but do not take it unprompted. Record the starting number and offer a
  follow-up check, so the admin can show the action worked.
