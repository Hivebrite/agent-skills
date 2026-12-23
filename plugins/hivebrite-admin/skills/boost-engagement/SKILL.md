---
name: boost-engagement
description: Lift participation in a Hivebrite community — amplify top content, turn commenters into creators, convert event attendees into contributors, restart quiet groups, recover former champions, and fix posts with reactions but no replies. Use when the user asks how to boost or increase engagement, wants a "best of" or highlights post, wants a leaderboard, asks why a post got views but no replies, wants to restart a dead conversation, or wants to re-engage members who have gone quiet.
metadata:
  category: Engage and grow
---

# Boosting engagement

Engagement work is diagnostic before it is creative. Each play below starts from a **specific
signal**, because "post more" is not a strategy and a generic re-engagement campaign is easy to
ignore.

**Step 0 — the outcome.** Ask: *"What behaviour do we need more of to reach our goal?"* (members
answering members, dormant members coming back, attendees joining the conversation). Propose one
outcome number: **members of the play's segment who moved from dormant to engaged** (posted or
commented in the 30 days after the play), or **forum discussions answered by another member**.
Record today's value before acting, and pick the plays that move it. The shared rule is in
`hivebrite-getting-started` ("Outcome first, then proof").

**Put the outcome at the top of the answer**, before the segments and the plan: the question, or
the outcome number you propose with today's value. A plan that ends with its success measure has
the order wrong. Give today's value and leave the target to the admin: no target, benchmark or
share ("25 to 40 of them", "top 20%") that the data doesn't give.

**Close each play the same way:** the outcome number against today's value, the area (*Member
value*, or *Organization outcome* when it feeds retention), and a 30-day check-in date. Likes,
reactions and post counts are supporting signals, never the result.

Describe members as **engaged** or **dormant** (active / inactive is the back-office account
status), and keep members who were never engaged apart from those who lapsed. Answer in the names
the admin sees: groups (`topic` in the tools), news, live feed posts, members.

## Understand the score before you use it

Engagement scoring is **configurable per community**. An admin allocates 0–10 points per action across
three categories:

- **Content consumption** — visited the community, read news, downloaded/reviewed media, completed a
  journey
- **User interaction** — commented, liked, booked a ticket, RSVP'd, voted in a forum, joined a group
  or project, replied to a survey, purchased a membership, made a donation
- **Community contribution** — created a post, forum thread, opportunity, project or user event,
  received a like or comment, shared portfolio content, invited a member, matched with a mentor

So **a high score means different things in different communities.** On one it may mean "reads a
lot"; on another "posts a lot". Before presenting a ranking, run `get-user-engagement-score` on the
top few to see the breakdown, and describe what actually drove it. "Top by contribution: posts and
replies" is a defensible claim; "most engaged" without what they did is not.

One measurement note worth passing on: **"visited the community" scores once per day**, no matter how
many times someone logs in. It is a regular-engagement measure, not a session count.

`list-engagement-rankings` constraints:

- `scope` required — `"Network"` or `"Topic"`
- `start_date` + `end_date` only **together**
- **A date window with `scope: "Topic"` is refused** with *"You can't scope at group level with
  start_date and end_date"*. Group rankings are all-time only; say so rather than implying
  the figure is windowed.
- Returns `user_id`, `rank` and current_score — **no names**. Join with `get-user`, only for those
  you show. Tied members share a rank (two members at rank 9, the next at rank 10), so "the top 10"
  can be more than ten people. There is no page size: the whole ranking comes back in one answer.
- **The envelope is `{"rankings": [...]}`**, not the usual `{data, pagination}`.
- **Exclude admins and staff** unless asked otherwise. Staff at the top of a member leaderboard
  tell the admin nothing about members.

**Watch out for an empty answer**: when Engagement Scoring is not enabled or has no data yet, the
tool returns **`{"rankings": []}` — a success, not an error.** So an empty result means
"no scoring data", not "nobody is engaged".

Never report "no engaged members". Say engagement scoring has no data for this community, then fall back:

> Count authorship over the window from `list-posts` and `list-content-comments`, group by author, and
> label it explicitly as a contribution proxy rather than an engagement score.

`list-content-comments` reads the comments of **one** post, article or event per call
(`parent_type` and `parent_id` are required) and takes no author or date filter. A per-member
comment count over a month therefore costs one call per item published that month. Cap the items
(for example the 20 most recent posts) and say what you sampled.

That fallback covers plays 1, 2 and 8 well. Play 5 (recovering former champions) relies on ranked
history, so it **needs Engagement Scoring**: say so rather than approximating.

**"Never posted" is a per-member check.** `list-posts` with `user_id` and `per_page: 1` gives a
member's feed posts in one call (`pagination.total`); add `list-forum-discussions` with `user_ids`
for discussions they started. Group posts only come back with `group_id`, so on a community where
most conversation happens in groups, say the check covers the feed and forum.

## Play 1 — Amplify what already worked

1. `list-posts` over the window (`created_at[gt]`) with a bounded `per_page` (25 at most; a larger
   page is refused), ranked locally by `likes_count` + comments_and_replies_count, which every post
   carries, so no per-post count calls are needed. There is no sort, so read `pagination.total`
   first: one month can easily hold 500 feed posts (20 pages). Above about 8 pages, narrow the
   window or rank one group at a time, and say what you covered. Without `group_id` the tool returns
   feed posts only; with it, that group's posts only, so a community-wide "best of" needs the feed
   plus the groups that matter. `list-network-posts` returns feed and group posts together, each
   with its reaction and comment counts: use it with `limit: 10` and page with `offset` (each
   attached file carries long signed links, so a page of 25 is very large). Neither tool sorts by
   reactions: rank the pages you read locally.
2. Take the top three, and record the month's totals as the baseline for next month's recap: posts
   (`pagination.total`) and the comments they drew (sum of comments_and_replies_count on the posts
   you read), with the number of distinct members who commented if you sampled comments.
3. Draft a **"Best of <month>"** news article (`create-news-post`) crediting each author by name with
   a one-line teaser. Not `create-post`: on the Admin MCP it publishes in the name of the member in
   `user_id`, so it is not the organization's voice.
4. Create it **unpublished and not pinned** (leave `published_at`, `pinned_to_feed` and
   `pinned_to_index_page` out), show it, and let the admin publish. Pinning is a separate offer
   afterwards with `update-news-post`: show which article and its current pin settings, confirm, and
   keep the current values as a backup so a later update can reverse it
   (`hivebrite-getting-started` Step 3 rule 1).

A monthly recap makes a good community ritual and gives quieter members a reason to come back. Its
result is not the recap's reactions: it is next month's number of members who commented, against
this month's.

For a broader monthly recap, combine the top post, the best-attended event, and one member spotlight —
so content people, event people and individuals each see themselves.

## Play 2 — Commenters who have never posted

**Often the highest-leverage segment.** They already have opinions; nobody has asked them to lead
with one yet.

1. `list-content-comments` on each post and news article from the last 30 days (one call per item,
   so cap the number of items and say how many you read), grouped locally by author.
2. Keep authors who commented on **3+ different items**, excluding admins and staff.
3. Drop anyone who has ever posted (the per-member check above).
4. **Group them by topic** (the group, category or theme of the items they comment on).

Per topic, draft **one post prompt** the commenters could answer with a post of their own, and per
person **a personal invitation** naming their topic: *"You've been commenting on the leadership
threads — we'd love your own take as a post."* Keep **the 10 to contact this week**, each with the
reason and who sends the note. Drafts only: the admin sends each invitation as themselves (see "Who
posts it"). Record how many of them have posted today (zero) and set the check: in 30 days, how many
of them posted.

## Play 3 — Event attendees who never participate online

Attendees are warm leads for deeper engagement — they have already shown up in person.

1. `list-events` with `ends_after` 60 days ago and `ends_before` now (`limit` 10 or less), then the
   attendees who actually came: `list-event-attendees` with `event_ids` and `check_in_status: show`
   on ticketed events, `list-event-rsvps` with `check_in_status: attended` on RSVP events (the
   vocabularies differ).
2. Drop anyone who posted or commented since: the per-member post check above, and the comment
   authors you sampled on the period's posts.
3. **Group them by event.** Per event, draft **one reflection thread** for the host to open:
   *"What was your one takeaway from <event>?"*, and a short nudge inviting each attendee to answer
   it. The host (or the admin) posts it as themselves with the User MCP `create-post`, or
   `create-forum-discussion` (see "Who posts it" below).

**Say what was checked.** Group posts only come back per group, so on a community where most
conversation happens inside groups, say the "never posted" check covers the feed and forum, and
double-check the list before acting on it. Outcome check in 30 days: how many of these attendees
posted or commented.

## Play 4 — Quiet groups with live members

Groups with **no new post in 21 days** but members who logged in this month. That combination is a
**facilitation gap, not an engagement gap** — the people are there and nobody is starting anything.
One conversation starter from an admin often restarts it, and waiting past three weeks makes recovery
harder.

Read member counts from each group's `member_count` (see `group-management`), then draft the
starter. The admin posts it in the group as themselves with the User MCP `create-post` (with the
group's `group_id`), or runs a quick poll with the User MCP `create-poll` on that post or on a forum
discussion they started. For a group with history, base it on whatever generated the most replies in
the last 90 days — recycling a proven theme is legitimate facilitation.

## Play 5 — Recover former champions

Members who were in the **top 20% three months ago** and have posted or commented fewer than three
times in the last 30 days: lapsed, not never engaged.

1. `list-engagement-rankings` with `scope: "Network"` for the earlier window and for the last 30
   days; keep the earlier top 20%, excluding admins and staff.
2. For each, `get-user-engagement-score` over both windows: the breakdown shows **previous vs
   current** contribution (posts, comments) rather than only a rank.
3. **Likely cause**, from what the tools show: still signing in but no longer posting
   (`last_visited_at` on `get-user`), left a group (`list-user-groups`), a membership that ended, or
   simply gone. Say it is a likely cause, not a certainty.
4. Keep **the 10 to contact**, ranked by how much they used to contribute, each with previous vs
   current and the likely cause.

These are people with an existing relationship: catching them at 30 days of quiet is a different
conversation from catching them at six months. Personal message, referencing what they used to be
part of; hand off to `member-recognition` for the drafting.

## Play 6 — Lapsed members, grouped by what they last did

Members who were engaged before and have been gone 60+ days; never-engaged members are left out
(they need onboarding, see `member-onboarding`).

1. `list-users` with `advanced_search_query`: `confirmed_at` `is_not_empty` and `last_seen_at`
   `is_between` 180 and 60 days ago (the recently lapsed are the most recoverable). Read
   `pagination.total` for the size; `last_seen_at` `is_empty` means no recorded sign-in, kept apart.
   On a community whose members were imported it can cover active members too: check a few against
   posts or rankings before calling them never engaged.
2. For a capped sample (say 25, and say so), find what they last did: the last event they attended
   (`list-event-attendees` or `list-event-rsvps` with `member_id`), their last post (`list-posts`
   with `user_id`), and with Engagement Scoring, `get-user-engagement-score` over the 90 days before
   they left (reading, interacting or contributing).
3. **Group them** (event-goers, posters, readers, group members) and propose **one action per
   group**: the next event of the kind they came to, a question in the thread they used to answer,
   a group they belonged to.

Drafts only. Outcome number: how many of the group came back (signed in and posted, commented or
registered) by the check-in date.

## Play 7 — Many reactions, few comments

Posts from the last 90 days that drew many reactions but fewer than three comments. This is a
**participation problem, not a reach problem**: the content is landing and nothing invites a reply.

**View counts are not returned**: posts carry `likes_count`, `comments_count` and
comments_and_replies_count, no views. When the admin asks about "views", say so and use reactions
as the reach signal, labelled as a proxy.

For each of the top few, say **what is missing** (no question, no clear ask, nobody tagged) and draft
**one follow-up**: a comment asking a direct question, a poll, or a mention of two or three members
likely to have a view. Then write **three editorial rules** drawn from the pattern, for the admin's
team to apply to new posts. Outcome check: comments from members on the next month's posts against
these ones.

## Play 8 — Public recognition

Recognizing the members who help others turns them into advocates. Tie it to the help they gave,
not to a leaderboard of the most active. See `member-recognition` for the full workflow and the
publishing safeguards.

Three rules: **let the admin choose who is named**, flagging anyone to check with first; **scan the
list before publishing** (staff accounts, test accounts, anyone whose score came from something you
would not celebrate); and **publish names and what they did, not scores**. Raw numbers invite
argument and can discourage the people just below the cut.

## Who posts it

Every conversation starter, reflection prompt, reply, reaction or poll the admin sends **as
themselves** goes through the **User MCP**: `create-post`, `create-comment`, `react-to-content`,
`create-poll`. Never the Admin MCP, even though it also has `create-post` and `create-comment`:
those write **in another member's name** (the author is the `user_id` you pass), so a wrong id
publishes under the wrong person, and it skips what a real member post goes through. The
organization's voice is a news post (`create-news-post`, Admin MCP).

**Only news has a draft state.** A post goes live when it is created (or at the time it is scheduled
for), so its draft lives in the chat: show the text and post it only after the admin approves it.
For an article, create it unpublished in the community and let the admin publish.

If the User MCP is not connected, invite the admin to connect it rather than switching to the admin
tool: *"To post this as you, add the Hivebrite User connector for this same community and sign in
with your own member login, then ask me again. Here is the draft meanwhile."* Keep the draft and post
it with the User MCP once they are back. If they can't or won't (or it isn't available on their
community), do it through the Admin MCP under their own member account, as
`hivebrite-getting-started` Step 2 describes.

## Rules

- **Every play starts from a signal.** If you cannot state the signal, the tactic is guesswork.
- **Draft, show, wait.** Everything here is public and final: confirm the exact text and audience
  first, and say a published post or article stays until removed in the back office
  (`hivebrite-getting-started` Step 3 rule 1).
- **Segments decay.** A riser recognized this week means something; the same message next month is
  noise. Say so if the admin is sitting on a list.
- **Intersections are local work.** Comment-authors versus post-authors, attendees versus
  contributors — no tool joins these, so bound both sides and state the window you used.
- **Reactions are community-specific.** Check the configured reaction set before assuming a "like"
  exists.
