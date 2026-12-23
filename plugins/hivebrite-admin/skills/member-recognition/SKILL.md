---
name: member-recognition
description: Find the people carrying a Hivebrite community and recognize them properly — top contributors, rising members, commenters who have never posted, and members ready to co-lead a group — then act, either as the organization (news article) or personally as yourself through the User MCP. Use when the user asks who their most engaged or top members are, wants to celebrate, thank, spotlight, reward or recognize members, wants a leaderboard, wants to find future group leaders or moderators, or wants to invite active commenters to contribute.
metadata:
  category: Engage and grow
---

# Finding and recognizing the people who carry the community

**Group admins:** call `get-me` before the first read; when it answers `admin_type: "group"`,
engagement rankings, the member directory and the admin roster are for the community's admins. A
group admin can recognize members of their own groups from their groups' members, forum discussions
and events (`list-group-members`, `list-forum-discussions`, `list-events`), and says the list covers
their groups only. Never retry a refused call or reach the same data through another tool.

This skill spans **both connectors**, and that is the point. The Admin MCP tells you *who* matters;
recognizing them is often something the admin wants to do **as a person**, not as the organization —
and that belongs on the User MCP.

Getting that split right is what makes recognition land. A templated note from "The Community Team"
reads as automation. A reaction and a short reply in the admin's own name reads as being noticed.
Answer in the names the admin sees: members, groups (`topic` in the tools), news, live feed posts.

## Step 0 — The outcome

Ask: *"Who is helping other members succeed?"*, and what the community needs more of (answers to
members' questions, welcomes for newcomers, groups kept alive). Recognition rewards **the help
people gave**, not a leaderboard of the most active. Propose one outcome number, for example the
members who answered other members in the last 30 days, or how many of the commenters invited went
on to post, and record today's value (`hivebrite-getting-started`, "Outcome first, then proof").
A single spotlight or thank-you the admin already chose is a one-off: skip to Step 3.

## Step 1 — Decide which kind of person you are looking for

These are four genuinely different segments with different right actions. Ask if it is not clear.

| Segment | How to find it | Why it matters |
|---|---|---|
| **Top contributors** | `list-engagement-rankings`, current window | The obvious one. Recognition is a thank-you. |
| **Risers** | Rankings over two windows, compare — who climbed | Higher value than the top of the list: momentum worth reinforcing while it is happening. |
| **Commenters who never post** | `list-content-comments` on the recent posts and news, group by author, cross-check against `list-posts` authors | The highest-leverage segment. They already have opinions and have simply never been invited. A specific nudge converts them into creators. |
| **Potential group leaders** | Frequent contributors holding no role your community uses for leaders (for example group admin) — cross `list-admins` and `list-network-group-members` | Groups depend on their leaders, and leaders step back over time. Finding the next facilitator while they are still engaged is what lets a community keep growing. |

**Comment counts take many calls.** `list-content-comments` reads the comments of **one** post, article
or event at a time (`parent_type` and `parent_id` are required); there is no filter by author or by
date. Counting comments per member over a month means one call per item published that month, so
cap it (for example the 20 most recent posts) and say what you sampled.

Do not assume community-specific roles such as mentor or ambassador: ask the admin which roles their
community uses and work with those names.

## Step 2 — Gather, correctly

`list-engagement-rankings` needs care:

- `scope` is **required**: `"Network"` or `"Topic"`.
- `start_date` and `end_date` must be given **together**.
- A date window with `scope: "Topic"` is **refused**. Group-level rankings are all-time only — say
  so rather than implying the number is windowed.
- It returns `user_id`, rank and score with **no names**, and no paging or limit: the whole ranking
  comes back in one answer. With `scope: "Network"`, always pass a date window: the all-time ranking
  lists every ranked member (hundreds of rows), a very large answer; a 30-day window keeps it to a
  few dozen rows. Resolve names with **one** `list-users` call passing the top ids as `user_ids` (up
  to 25, `per_page: 25`, no `advanced_search_query`): the compact rows carry name and email. Keep
  `get-user` for the few people whose profile you will actually read; it returns a heavy profile per
  call.
- The envelope is **`{"rankings": [...]}`**, not `{data, pagination}`.
- **When Engagement Scoring is not enabled, the answer is `{"rankings": []}` — success, not an
  error**. Treat empty as "no scoring data", never as "nobody qualifies". Fall back to counting
  posts and comments by author from `list-posts` / `list-content-comments` (one call per item, so
  sample), and label it a contribution proxy.

**This matters most here, because recognition is public.** Recognition built on an empty ranking
either produces nothing, or presents whoever happens to appear in a fallback query as "your top
members", which the community would read as the organization's judgement. If the ranking is empty
and you fall back, say so in the output before naming anyone.

**Exclude admins and staff from the ranking** unless the admin asks otherwise. Staff at the top of a
member leaderboard tell members nothing, and it is not a list to publish.

To do it, page `list-admins` with `type: all` (`per_page` 25 at most) and drop a ranked member when
**either** the admin's linked `user.id` matches **or** the admin's email matches the member's email.
The link alone is not enough: admins often rank near the top, and an admin can have no linked
member (`user.id` empty) while a member with the same email still ranks highly. Also ask about
staff who are not admins (a staff cluster, the organization's own email domain).

**Understand what the score is measuring before you present it.** Engagement scoring is
customizable per community, weighting three groups of behaviour — content consumption, interaction,
and contribution. So a top score in one community can mean "reads a lot" and in another "posts a
lot". Use `get-user-engagement-score` (with the same `start_date` and `end_date`) on each person you
present, and describe what actually drove it. "Top by contribution — posts and replies" is a
defensible claim; "most engaged" without what they did is not.

## Play — Top 10 helpers of the last 30 days

1. `list-engagement-rankings` with `scope: "Network"` and the last 30 days; drop admins and staff
   (above) and keep the top 10 (ties can make it a few more).
2. Names in one `list-users` call with `user_ids`; the score breakdown with
   `get-user-engagement-score` for each. Lead with what helps others: replies and comments on other
   members' content, answered discussions, events they hosted. A score made of reading alone is not
   a reason to recognize someone publicly: say so.
3. **Do they already hold a role your community uses?** `get-user` gives the member's `role_id`
   (`list-roles` names it), and `list-admins` shows who leads groups: read `managed_topic_ids` on every admin,
   whatever their `admin_type` (a global admin can lead a group), and match on email as well as the
   linked id. Ask the admin which roles count as leadership.
4. For those without one, **suggest a next role** that fits what they do (co-leading the group they
   answer in, welcoming newcomers). Suggest, never grant: a role also gives back-office visibility,
   so it is the admin's decision, after the member has said yes.

5. **Read what each person did before thanking them.** For everyone the draft will name, open
   their recent contributions: `list-posts` with `user_id` and `created_at.gt` 30 days back
   (`per_page` 5), and `list-forum-discussions` with `user_ids` (`limit` 5). Name one real
   contribution each in the draft ("your answer on finding a mentor in Lisbon"). A generic line
   ("brought energy to discussions") is not a thank-you: if nothing specific was found, say so and
   ask the admin what to thank them for.
6. **Write only what the data shows.** Each line names what the person did, where the data says it
   happened, and nothing more: no group or place the data doesn't give (comments in one forum are
   not "across the feed"), no effect or ranking it doesn't show ("which brought so many of us
   back", "one of the most-loved posts"), no praise of the content ("a clear place to get
   answers"), no trait ("steady encouragement"), and no
   "he" or "she" unless the profile gives it (use their name). Likes alone are not help: say so
   rather than dressing them up.

Present the ten with what drives their score, their current role, and the suggested next step.

## Step 3 — Choose the recognition, and route it to the right connector

**As the organization — Admin MCP:**

- `create-news-post` — a "Community highlights" article or member spotlight, credited by name.
  Create it **unpublished**, show it, let the admin publish.
- Not `create-post`: on the Admin MCP it publishes **in the name of the member in `user_id`**
  (required, the author of the post), not the organization. Use a news post for the organization's
  voice.
- Not `notify-user`: it sends the member an invitation email and takes no message, so it cannot
  carry a thank-you.

**As the admin personally — User MCP:**

- `react-to-content` — the smallest real signal, and often the most effective. Costs nothing and is
  visibly a human.
- `create-comment` — a specific reply on the member's actual post. Reference what they said.
- `create-post` — a feed or group post in their own name, for example a shout-out. Editable with
  `update-post` (keep a backup of the current text before changing it); removing it is done in the
  community or the back office.
- `create-story` — a personal story, in their own name.
- `create-poll` — a poll on a post or forum discussion they own, useful for pulling a quiet group back in.

Every thank-you, reaction, reply or poll the admin sends **as themselves** goes through these User
MCP tools, never the Admin MCP, even though the Admin MCP also has `create-post` and
`create-comment`. Those admin tools write **in another member's name** (the author is the
`user_id` you pass): "posting as myself" through them means naming a member id, a wrong one
publishes under the wrong person, and it skips what a real member post goes through. Never use them
for recognition.

**Routing rule:** whose name should appear on it? Organization → Admin (a news post). The admin
personally → User MCP.

**If the User MCP is not connected**, invite the admin to connect it rather than switching to the
admin tool, in one short step: *"To thank them as you, add the Hivebrite User connector for this
same community and sign in with your own member login. Then ask me again and I will post it.
Meanwhile, here is the draft so nothing is lost."* Draft the message, show it, and send it with the
User MCP once they are back. If they can't or won't (or it isn't available on their community), do
it through the Admin MCP under their own member account, as `hivebrite-getting-started` Step 2
describes.

## Step 4 — Make the recognition specific

The difference between recognition that works and recognition that does not is entirely
specificity. Always pull what the person actually did before drafting anything.

Weak: *"Thanks for being one of our top members!"*

Strong: *"Your thread on career pivots got 18 replies last month — easily the most discussed thing
in the group. Would you write a short piece on it for the newsletter?"*

For each person you are going to contact, fetch enough to name **one concrete thing**: a post
title, a thread they drove, an event they attended, a topic they keep commenting on. That single
detail carries the whole message.

For the commenters-who-never-post segment, name the topics they engage with: *"You've been
commenting on the leadership threads — we'd love your own take as a post."*

For potential leaders, be concrete about the ask: which group, why them, and what co-leading would
involve. "Would you co-lead X?" with no shape gets declined. **Suggest the role, do not grant it** — a
role also gives back-office visibility rights, so it is the admin's decision, made after the member
has said yes.

## Step 5 — Present, then let the admin choose

Show the segment as a short ranked table, capped at about ten — name, the metric that put them there,
the one specific thing you found, and who acts (the admin personally, or the organization). Then
propose the action per person and **wait**: each post, reply, reaction or article is sent only after
the admin confirms its exact text.

**For a public spotlight, the admin chooses who is named**, and for a single-member spotlight, the
admin picks the member: propose candidates with a reason each, never pick one yourself. Flag anyone
worth checking with before naming them publicly — a profile set to private, a post on a sensitive
topic, someone who may not want the attention.

**A thank-you post names each person for one specific contribution** ("answered six newcomers'
questions in the Careers group"), never for a rank or a score. List the people to check with first,
and keep it a draft until the admin confirms the names and the text.

```markdown
## Members who helped others — last 30 days (admins and staff excluded)

| Member | Help they gave | Role today | Suggested next step |
|---|---|---|---|
| Ana Ruiz | Started the career-pivots thread, replied to 18 members | None | Co-lead the Careers group |
| Tom Weiss | Answered 6 newcomers' questions in the forum | Group admin | Thank-you reply from you |

**Suggested:** a "Community highlights" article crediting both (draft ready), plus a personal
reaction and reply from you on Ana's thread.
```

**Close the loop.** The result is the outcome number from Step 0 against today's value (for
example "members answering other members: 14, from 9"), tagged *Member value*, with a check-in in
30 days: did the recognized members keep helping, and how many of the commenters you invited posted.
Reactions to the thank-you post are a signal, not the result.

## Rules

- **Never publish unprompted.** Draft, show, confirm. A leaderboard naming real members is public
  and final from the assistant: it stays until removed in the back office
  (`hivebrite-getting-started` Step 3 rule 1).
- **Check the list before publishing it.** A leaderboard is only as good as its worst row. Scan for
  staff accounts, test accounts, and anyone whose score came from something you would not want to
  celebrate publicly.
- **Do not publish scores.** Publish names and what they did. Raw numbers invite argument and can
  discourage the people just below the cut.
- **Personal beats broadcast.** Five specific messages beat a fifty-person mail-merge. If the admin
  wants scale, draft an email campaign, build its user list after a yes on its name and count, and
  send it after a separate yes: see `comms-and-campaigns`.
- **Recognition has a shelf life.** A riser recognized this week means something; the same message
  in a month is noise. Say so if the admin is sitting on the list.
