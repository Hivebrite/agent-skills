---
name: my-community-digest
description: Give a Hivebrite community member a personal catch-up on their own community — what is new in the news, posts, stories and forums they can see, which events are coming up, what is happening in their groups, who they might want to connect with, and what they have bookmarked or left unread. Use when a member asks what is new, what they missed, for a digest or catch-up, who they should meet or connect with, or what is worth their attention in the community.
---

# Your personal community catch-up

This runs on the Hivebrite **User MCP**, acting **as the member** — so everything it returns is
scoped to exactly what that person can already see in the community. It cannot reach other members'
private data, and it has no admin powers. Use the User MCP tools only, never an admin connector,
even when one is also connected.

## What is actually available

The User MCP exposes 144 tools for members, and what a member sees still depends on the network's
settings and their own permissions. The User MCP has no get-mcp-context tool (that one is admin-only).

| Available | Tools |
|---|---|
| News | `list-news`, `get-news`, `list-news-categories` |
| Feed and group posts | `list-posts`, `get-post` |
| Events | `list-events`, then `get-admin-event` or `get-user-event` by each result's `entity_type`; `list-my-bookings` for their tickets |
| Groups | `list-community-groups` (`scope: mine` for their own groups), `get-group` |
| Member directory | `search-members`, `get-member-profile` |
| Opportunities | `list-opportunities`, `get-opportunity` |
| Notifications | `count-notifications`, `list-notifications` |
| Stories | `get-stories-feed`, `list-stories`, `get-story`, `list-story-viewers` |
| People suggestions | `list-recommended-connections` |
| Comments | `list-comments` |
| Reactions | `get-reactions-summary`, `list-reaction-emojis` |
| Bookmarks | `list-bookmarks` |
| Polls | `get-poll` |
| Forums | `list-forum-discussions`, `get-forum-discussion`, `list-forum-categories`, `list-forum-discussion-followers` |

**Where forums are available, they belong in the digest.** An active discussion with unanswered replies
is usually the most worthwhile thing in a member's week — more so than a news article they can read any
time. Pull `list-forum-discussions` with `limit` 5 and `sort_by: feedable_at` (latest activity first),
and point out threads the member follows: those carry a non-empty current_user_following. Do not
use the `followed_by_me` filter: it fails with a server error. Each row carries the thread's full
text, so keep the `limit` at 5. The list carries no reply count; open a thread with `get-forum-discussion` or
`list-comments` only for the one or two you surface. If the first rows are months old, the order
may not reflect recent activity: check the dates on the rows, and if needed try once more with
`sort_by: created_at` before saying nothing is new. Only threads the member can access appear.

**Paging:** the member tools never take per_page, whatever the connector's own description says.
Most page with a limit and an offset. The member directory, comments and notifications
(`search-members`, `list-comments`, `list-notifications`) page with `page_size` and an `after` cursor (the previous page's `pagination.end_cursor`; has_next_page says
whether there is more).

**Keep pages small.** `list-events`, `list-posts`, `list-community-groups` and `search-community`
return every image in several sizes (often as long signed links), and each event also carries its
whole group with that group's images, so ten events already make a very large response. Ask for 3
to 5 (3 on `list-events`). `attending_users_limit: 0` on `list-events` trims little; the page size
is what keeps the answer small.

**Done in the community app:** messages. Say so rather than approximating from news and stories.
Donation campaigns (`list-donation-campaigns`), the member's mentoring
(`list-my-mentoring-relationships`: a request waiting for their answer is worth a line) and their
memberships (`list-my-memberships`: one ending within the month is worth a line, with its end date)
can be read when they matter to the digest.

## Build the digest

Keep it to a handful of calls. This is a personal catch-up, not a report.

0. **Start with `count-notifications`.** It takes no arguments, returns only the unread and unseen
   counts and leaves them untouched. If the member asked "anything new?" and both are zero, say so
   and offer the rest of the digest instead of pulling every list.
1. **News** — `list-news` with a small `limit` (5 is plenty; each item carries its full text). Pick the few genuinely worth
   surfacing. If the member has favourite topics, `list-news-categories` first and filter.
2. **Stories** — `get-stories-feed`. It returns members with active stories, unviewed first, so it
   already tells you what is new to *this* member. Leave `stories_exclude_viewed` at its default so
   you are not showing things they have already seen.
3. **People** — `list-recommended-connections`. The set is small by design (at most five, and often
   none: then leave the section out), and each entry carries a name, a headline and a profile URL.
   When the community does not use suggestions, the tool answers 403 (`forbidden_entitlement`):
   leave the section out and never tell the member that nobody matches them.
   `get-member-profile` adds little to explain a match: name, headline, introduction, clusters,
   nationalities, location, shared emails, and the experiences, educations, skills and industries
   the person shares.
4. **Coming up** — two small `list-events` calls, because `attended_by_user_ids` **filters** the
   list rather than marking the member's events in it:
   - what is on: `starts_after` now, `sort_by: start_date`, `limit` 3;
   - what they are signed up for: the same with the member's own user id (from `get-my-profile`)
     as `attended_by_user_ids`. An empty answer means they are signed up for nothing coming up.

   Both can include **cancelled events** (`status: cancelled`, often titled "Canceled - ..."); drop
   those. Keep the next few, and mark the ones from the second call as "you're going".
5. **In their groups** — `list-posts` with `parent_scope: my_groups` and `limit` 3 gives the newest
   posts in the groups the member belongs to. If it returns nothing, leave the section out.
6. **Unfinished business** — `list-bookmarks` for things they saved and may not have come back to.
   A bookmark carries only the saved item's type and id, not its title: open the one or two you
   mention (`get-post`, `get-admin-event` and so on). Opening a news post with `get-news` marks it
   read for the member, so for a saved article take its title from the `list-news` rows you already
   have, and open it only if the member asks.
7. **Unread notifications** — when the unread count from step 0 is above zero, `list-notifications`
   with `read: false` and `page_size` 5 shows what is waiting. Each row's `content` is already written
   as a sentence naming the people involved: quote it (without its HTML tags) rather than rewording
   it. Reading the list marks nothing as read.

Skip anything that returns nothing. A digest with three real items reads better than one padded to
six.

## Write it like a person, not a dashboard

```markdown
**Since you were last here**

📰 Two pieces worth reading
- "<headline>" — <one line on why it matters to them>

👋 New stories from 3 people you follow — <names>

🤝 Worth connecting with
- <Name>, <headline> — <the actual reason: shared organization, group, or interest>

🔖 Still on your list
- "<bookmarked item>" — saved <when>
```

- **Say why, not just what.** "Ana Ruiz, Head of Product at Acme" is a row in a table. "Ana leads
  product at Acme — you both work in the same space" is a reason to click.
- **Do not invent reasons.** If the recommendation data does not say why, present the name and
  headline and leave it there.
- **Never link to a URL you did not get from a tool.** Community URLs are network-specific; give
  the title and where to find it instead of a guessed link.
- **Do not act.** This skill reads. Reacting, commenting, bookmarking and posting belong to
  `engage-in-my-community`, and only when the member asks.

## Making it a habit

If the member wants this regularly, keep the shape identical each time so the new items stand out,
and mention what has changed since last time rather than restating everything. The point of a
recurring digest is the delta.
