---
name: community-briefing
description: Produce a briefing on the state of a Hivebrite community — top content, new members, upcoming events, pending approvals, engagement movers — as a Monday-morning view or a monthly recap, and optionally publish it back to the community as a news article or feed post. Use when the user asks for a briefing, digest, weekly or monthly summary, community update, "what happened this week", "what needs my attention", a "best of the month" post, or a leadership-facing recap.
metadata:
  category: Engage and grow
---

# Community briefing

**Group admins:** call `get-me` before the first read; when it answers `admin_type: "group"`, the
briefing covers their own groups (their events, news, forum discussions and members, as their group
rights allow). New members across the community, sign-up approvals and engagement rankings are for
the community's admins: leave them out and say why. Never retry a refused call or reach the same
data through another tool.

A briefing draws on many parts of the community at once, so the discipline is: **many small,
bounded calls, never one broad list.** Answer in the names the admin sees (members, groups, email
campaigns), not the tools' technical names.

## Step 0 — Establish scope

Confirm with `get-mcp-context` which community you are on, then settle four things (ask only what
the user has not already said):

- **Objective and its number.** Ask: *"Did we move closer to our goal this week, and what is
  blocking it?"* Agree the one outcome number the briefing tracks (renewal rate, members back after
  months away, questions answered by members, funds raised against the goal) and record today's
  value; next week's briefing opens on its change. Without one, the briefing is only activity. See
  `hivebrite-getting-started` ("Outcome first, then proof").
- **Window** — this week, last 30 days, the quarter. Default to 7 days for a briefing, 30 for a
  recap.
- **Scope** — the whole community, or one group (`topic` in the tools).
- **Audience** — the admin themselves (terse, action-oriented) or something shareable with
  leadership (narrative, no internal ids).

## Step 1 — Gather, with a strict call budget

Aim for **about a dozen tool calls** for a standard briefing compared with the previous window
(twelve calls cover the six core sections over two weeks; the news, campaign and bounce rows are
for a communications briefing, or when the admin asks).
Set the page size explicitly on every one: `per_page` (25 at most — a larger page is refused) on most tools, `limit` on
`list-forum-discussions` and `list-events` (they page with `limit` and `offset`).
Skip any section the user did not ask for — a briefing nobody reads is pure cost.

| Section | Tool | Discipline |
|---|---|---|
| Top content | `list-posts` | `per_page: 10` with `created_at` `gt` set to the window start, then rank locally by reactions + comments. Take the top 3. Each post carries signed file links, so 25 a page is heavy. For "how many posts this week", `per_page: 1` and read `pagination.total`; without `group_id` this counts live-feed posts only, so say so (group posts need one call per group). |
| Discussions needing a reply | `list-forum-discussions` | `created_at_after` 14 days ago, `sort_by: created_at`, `sort_order: asc` (oldest first), `limit: 5` and page with `offset` (each row carries the full discussion text). Each row carries `comments_count`: the ones at `0` have no answer at all. For those with **3+ comments**, read the comments (`list-content-comments`, `parent_type: "forum_discussion"`) and check the authors against `list-admins`: no admin among them means the members are talking and nobody official has answered. Rank by how long they have waited; draft replies for the top 3 (Step 4). |
| New members | `list-users` | `advanced_search_query` with `created_at` `is_in_last_n_days`, `per_page: 1`, and read `pagination.total` for the count. For the previous window, run it again with `created_at` `is_between` the two dates (for example `["2026-10-25", "2026-11-01"]`) and compare. |
| Upcoming events | `list-events` | `starts_after` now, `starts_before` the end of the window, `status: "published"`, `limit: 3` (each row is large). |
| Pending approvals | `list-approvals` | Pending requests by default, `page_size: 25` (each row is the full request). This is the highest-value section: it is the only one that is genuinely blocking. These are requests to join the community. Requests to join a group are listed per group (`list-group-join-requests`, with `pagination.total` as the pending count): check them for the groups the admin names, and say the others were not read. |
| News published | `list-news` | `published_at_after` the window start, `sort_by: popularity`, `limit: 3` for the top articles (each row carries several signed cover links). For the count, `limit: 1` and read `pagination.total`. |
| Email campaigns sent | `list-emailing-campaigns` | Always `excluded_fields: ["content", "recipient_ids"]`. The list is oldest first: read `pagination.total_pages` and ask for the last page, then keep the campaigns whose `sent_date` falls in the window (null is a draft). |
| Bounced emails | `list-email-deliveries` | `status: bounced`, `start_date` and `end_date` around the window, `per_page: 25`. There is no total and `has_next_page` can say false on a full page, so read the next page until one comes back empty. Group the bounces by subject: they show which addresses need updating. |
| Engagement movers | `list-engagement-rankings` | `scope: "Network"`, plus `start_date` and `end_date` **together** (plain year-month-day dates work). Exclude admins and staff. |
| Members signing in | `list-users` | `visited_since` set to the window start, `per_page: 1`, read `pagination.total`. See Step 2 for what this can and cannot compare. |

**Four pitfalls:**

1. `list-engagement-rankings` returns `user_id`, rank and score — **no names**. Resolve the top few
   in one call: `list-users` with `user_ids` set to them. To exclude admins, match on email as well as
   id: many admin accounts are not linked to a member (`list-admins` shows `user.id` empty), and the
   same person often ranks under their member account.
2. **Engagement rankings are community-wide.** `scope: "Topic"` takes no group: it returns
   every member's score in every group at once, unranked, in one unpaginated answer (about 500 rows
   for 15 groups), and a date window with it is refused.
   For a group-scoped briefing, leave out the engagement-movers section and say why, rather than calling it.
3. **When Engagement Scoring is not enabled, the answer is `{"rankings": []}`: a success, not an error.**
   Leave out the engagement-movers section and say engagement scoring has no data for this community.
   Do **not** report "no risers this week", which reads as a finding about the members.
4. `list-groups`, `list-events`, `list-news` and `list-media-files` carry **heavy signed image
   links**, and no group field can be left out (a response over 100 KB is refused): keep `limit` at
   3–5 on all four for a briefing. Each group row already carries its `member_count`.

## Step 2 — Counts from a filtered total, never from list lengths

For every count ("how many new members joined", "how many registrations", "how many members signed
in"), the filtered `pagination.total` of the list tool is exact and costs one small call. A trend is
the same count run over the previous window and compared.

**Never report the length of a paginated list as a total.** The first page of a large community is
a small fraction of its members, so the number would be wrong by orders of magnitude. If a number
will drive a decision, say where it came from.

**Members signing in ("active" or "returning" members).** `list-users` with `visited_since` counts
members whose **latest** sign-in falls after a date; it keeps no history. So:

- "Signed in during the last 7 days" and "during the last 30 days" are exact, one call each.
- "Returning members this month against last month" cannot be rebuilt afterwards: a member who came
  last month and again this month only counts this month. Record this week's figure in the briefing
  and compare with the figure recorded last time. On the first briefing, say the comparison starts
  next time.
- "Did the email campaign bring members back?" First find the campaign: `list-emailing-campaigns`
  (with `excluded_fields` `content` and `recipient_ids`) lists campaigns **oldest first** and cannot
  be sorted, so read `pagination.total`, go to the last page, and take the newest non-null
  `sent_date` (null is a draft). If no `sent_date` falls in the window, say no campaign was sent in
  it, and stop there. Then answer from the campaign's own deliveries: `list-email-deliveries` with
  `campaign_id`, once with `status: opened` and once with `status: clicked`. This tool gives no
  total and takes `per_page` from 5 to 25: use 25 and keep reading the next page until one comes
  back empty (`has_next_page` can say false on a full page), then count the rows (each row is one
  recipient's delivery, so the count is exact). If the call is refused as
  too large, add `start_date` and `end_date` around the send. Opens and clicks are signals that
  the email was read, not the result; report them as such. What the email led members to do
  (register for the event it promoted, renew) is read from those records for the clickers.
  Sign-ins cannot show it (a "signed in since the send" figure, compared with one recorded before,
  is a coincidence in time, not proof of cause).
- Total members is `list-users` with `per_page: 1` and no filter; members with an activated account
  add a `confirmed_at` `is_not_empty` condition. Say which one you report.

## Step 3 — Write the briefing

Lead with **the goal**: the outcome number against last week and against the starting value, with
its area (Organization outcome, Admin gain or Member value). Then what is **blocking** it, what is
**notable**, and what is **coming**. The approvals queue is the only section with a deadline, so it
comes right after the goal. Everything under "Signals" is activity: it explains the goal's
movement, it is never the headline.

```markdown
## <Community> — week of <date>

**Goal: <objective>** — <number> today, <number> last week, <number> at the start (<area>)

**Needs you now**
- 4 requests to join the community pending, oldest 6 days
- "<forum thread>": 5 member replies, no admin answer, waiting 9 days (reply drafted)
- 12 emails bounced this week, most of them "<subject>": those members' addresses need updating

**Signals** (against last week)
- New members: 23, up from 15
- Top post: "<title>" by <name>, 12 comments from 9 members
- Biggest riser: <name>, replied to 7 newcomers

**Coming up**
- <Event> — Thu 14 Aug, 42 registered of 60

**Worth a look**
- <Group> has 210 members but no post in 24 days

**Three actions that would move <objective> most**
1. <action> — owner: <who>
```

Rules for the write-up:

- **Name people and content.** "Your top post" gives the admin nothing to act on; the title and
  author are the briefing.
- **Compare this week with last week.** Give the goal and each signal its week-over-week delta (up,
  down, flat), and say how the signals relate to the goal. Run the same calls over the previous
  window if you have no earlier briefing to compare with.
- **End with the three actions that would move the objective most**, each concrete enough to act on
  today and with an owner, and the check-in date (next week's briefing).
- **Say which data you used, and what you could not get.** If engagement scoring is off, or a
  comparison needs a figure no earlier briefing recorded, one line saying so is far better than a
  briefing that quietly omits it.

## Step 4 — Offer the follow-through, do not take it

Most briefings should end in something. Offer, then wait. Every action below is a write: show the
exact text or decision, get an explicit yes, and say it is final (a reply, post or article stays
until removed in the back office; an approval decision stands), as in `hivebrite-getting-started`
Step 3 rule 1.

- **Reply to the discussions that need an official answer** — the highest-leverage action in most
  briefings. Draft a reply for each of the top 3 (read the discussion and its comments so the reply
  answers what was asked), show them, and post each one the admin approves as the admin with the
  **User MCP** `create-comment` (`parent_type: "forum_discussion"`), never the Admin MCP one.
- **Publish a "best of" article** — `create-news-post` with the top content credited by name.
  Create it unpublished, show it, let the admin publish.
- **Post a recap to the feed** — for the organization's voice, a news post (`create-news-post`).
  The admin `create-post` publishes **as the member named in `user_id`**, so it is not the
  organization speaking, and it is not for the admin's own name either: it writes in another
  member's name, and a wrong id publishes under the wrong person. If the admin wants it in their own
  name, use the **User MCP** `create-post` (it posts as the signed-in member). See the
  `hivebrite-getting-started` skill's identity notes.
- **If the User MCP is not connected** for a reply or a post in the admin's own name, invite them to
  add the Hivebrite User connector for this same community, sign in with their own member login and
  ask again. Draft the text meanwhile so nothing is lost. If they can't or won't add it (or it isn't
  available on their community), post it through the Admin MCP under their own member account, as
  `hivebrite-getting-started` Step 2 describes.
- **Recognize the risers** — hand off to the `member-recognition` skill.
- **Clear the approvals queue** — `approve-approval` / `reject-approval` (or
  `approve-group-join-request` / `reject-group-join-request` for a group), one at a time, with the
  admin's explicit decision on each. Never batch-approve on your own judgement.

## Recurring briefings

If the admin wants this weekly, keep the shape identical week to week so it can be compared at a
glance, and carry forward last week's numbers where you have them. The value of a recurring
briefing is the delta, not the snapshot.

**Close the loop.** Record the outcome number's starting value in the first briefing and give the
admin a short check-in note to keep (the number, its source, today's value, next week's date). When
an action is taken, offer the check that proves it worked against the goal, not against activity:
"next week, check whether the members in the 9-day thread came back to it after your answer".
