---
name: content-moderation
description: Moderate what members post in a Hivebrite community — review and edit comments across every content type, handle forum discussions, work the approval queue, and check who did what when a post is disputed. Use when the user asks to moderate, review or clean up content, mentions a flagged, inappropriate or off-topic post or comment, asks who posted or edited something, wants to lock down or tidy a discussion, or needs to act on a member complaint.
metadata:
  category: Data and governance
---

# Content moderation

Moderation is the job where getting it right is most visible to members. One fact shapes it from
the start: **removing content is done in the back office.** The assistant has no delete tools, by
design, so nothing can be removed in bulk by mistake; it reads, investigates, edits and replies, and
hands removals to the back office. Answer in the names the admin sees: live feed posts, news, forum
discussions, groups (`topic` in the tools), projects (`project`), opportunities (`opportunity`).

## Where each task is done

| Want to | Where |
|---|---|
| Read comments on any content | ✅ `list-content-comments` |
| Edit a comment | ✅ `update-comment` |
| **Delete a comment** | Back office |
| Read / edit forum discussions | ✅ `list-forum-discussions`, `update-forum-discussion` |
| **Delete a forum discussion** | Back office |
| Edit a post's content or publication date | ✅ `update-post` |
| **Unpublish a post** | Back office |
| Approve, reject or archive a request to join the community | ✅ `approve-approval` / `reject-approval` / `archive-approval` |
| Approve, reject or archive a request to join a group | ✅ `approve-group-join-request` / `reject-group-join-request` / `archive-group-join-request` |
| See who did what | ✅ `list-audit-logs` (Audit log add-on) |
| Review reported content | Back office |
| Reply, comment, start a discussion or react **as yourself** | ✅ User MCP `create-comment`, `create-forum-discussion`, `react-to-content` — not the Admin MCP |

**Two kinds of write, two connectors.** Editing **a member's** comment, post or discussion
(`update-comment`, `update-post`, `update-forum-discussion`) is moderation: a back-office action on
someone else's content, and it stays on the Admin MCP. Anything the admin **says** in the thread
(a reply, an official answer, a reaction) is the admin taking part, and it goes through the User
MCP as themselves: `create-comment`, `create-forum-discussion`, `react-to-content`, and
`update-comment` or `update-post` to fix their own. Never use the Admin MCP `create-comment` or
`create-post` with the admin's own `user_id`: those tools write in another member's name, a wrong id
publishes under the wrong person, and it skips what a real member reply goes through.

**Two things to state early:**

1. **Reported content is reviewed in the back office.** From the assistant, moderation starts from
   something a person noticed (a complaint, a report seen in the back office) or a sweep you run. If
   an admin asks "show me flagged content", say the reports are in the back office and offer to
   sweep recent content as well.
2. **Removal is a back-office action.** For anything that must come down, give exactly what and
   where, and the admin removes it in the back office. Do not improvise a substitute.

**Editing is not removal, and members can tell.** Rewriting someone's comment without saying so
reads as putting words in their mouth, which members trust less than either leaving it or removing
it. Use `update-comment` for genuine corrections (a broken link, a typo the author asked about), not
to sanitise opinions.

**Every edit is confirmed and backed up.** Before `update-comment`, `update-post` or
`update-forum-discussion` on someone else's content: show the item, its current text and the new
text, save the current values (id and each field to change) to a local backup file and say where it
is, then write only after an explicit yes. The edit is final from the assistant; only another
update reverses it (`hivebrite-getting-started` Step 3 rule 1).

## Reading comments — the parent addressing model

`list-content-comments` requires **both** `parent_type` and `parent_id`. It is scoped to one piece of
content; there is no community-wide comment feed. A parent that no longer exists answers "The parent
could not be found". Each comment carries the author as `user_id` only: resolve
names with `get-user`.

**To find recent comments across the community, use the audit log.** `list-audit-logs` with
`resource_types: comment`, `actions: create`, a `created_at_from` date and, to narrow to one kind of
content, `parent_types` (for example `news`, `post`, `forum_discussion`, `admin_event`) lists every new
comment with its author, its parent's id and the surface it came from, newest first. Then read the text with `list-content-comments` on that parent. It also
shows comments already removed (`action: delete`).

**The audit log is the Audit log add-on.** `list-audit-logs` is available to communities that have
purchased it, and it takes the admin's audit-log permission. Check once with a small call
(`page_size: 1`). If it is refused, tell the admin it needs the add-on (their account manager can
help) or a colleague with the permission, and use the fallback: list recent content (`list-posts`,
`list-news`, `list-forum-discussions` over the window) and read each item's comments with
`list-content-comments`, saying which surfaces you covered. Authorship then comes from each record's
author and `created_at`; who edited it, and impersonation, are not available without the add-on.

`parent_type` options: `post`, `news`, `article`, `forum_discussion`, `comment`, `admin_event`,
`user_event`, `media_center_file`, `opportunity`, `project`, `location`, `user`.

Use `list-content-comments` for moderation. The older `list-comments` spells the same types
differently (`forums_discussion`, `communications_news`, `network_event`), so a value copied from
one tool to the other is refused.

Note the breadth — **comments live on far more than posts.** Media center files, opportunities,
projects and events all carry them, and they are checked less often. A moderation sweep that only
looks at the live feed misses them.

Pagination here uses **`limit` / `offset`** (up to 100), not `page` / `per_page` — like the other newer
tools (forum, events, news), and unlike the older ones. Replies are embedded per comment, controlled by `replies_limit` (default 10,
`-1` for all), `replies_sort_by`, `replies_sort_order`.

Each comment carries `reactions_count`, `replies_count` and any attached uploads.

**`parent_type: "comment"` lets you address a reply thread directly** — useful when an argument is
buried three levels down and the top-level comment is fine.

## Play 1 — Investigate a specific complaint

The most common real request, and the one where precision matters most.

1. **Get the content.** `get-post` / `get-news-post` / `get-forum-discussion` for the item itself.
   If the admin gave a date rather than an item ("yesterday's article"), list that day's content
   first (`list-news` with `published_at_after`); if nothing was published that day, the comment may
   be recent on an older item, so search the audit trail for comments created that day instead.
2. **Get the comments.** `list-content-comments` with the right `parent_type` and `parent_id`. Use a
   generous `replies_limit` — the problem is usually in the replies.
3. **Identify people properly.** `get-user` on the authors. Do not rely on display names alone.
4. **Check the history** (Audit log add-on). `list-audit-logs` filtered by `resource_types` +
   `resource_ids` shows create and update events, **and the impersonator** on each record — which
   reveals whether an admin acting as a member wrote it. That single field resolves a lot of "I
   didn't post that" disputes. Its dates are ISO (`created_at_from` / `created_at_until`), and it
   pages with `page_size` and an `after` cursor. Without the add-on, report the author and
   `created_at` from the record and say the edit history is in the audit log.
5. **Report a timeline**, quoting the content rather than paraphrasing it, and say which next steps
   the assistant can take and which are done in the back office.

Then let the admin decide. Moderation decisions are theirs — your job is an accurate, complete picture.

## Play 2 — Sweep recent content

Alongside the reports reviewed in the back office, a periodic sweep catches what nobody reported.

0. **A regular sweep is a review, so it has an outcome:** "Is the community a place members
   trust?" The number is the issues found and how quickly they were resolved, and how many repeat
   (the same members or the same thread again). Record today's values, or take them from the
   admin's last sweep (`hivebrite-getting-started`, "Outcome first, then proof"). A single
   complaint (Play 1) skips this.
1. `list-posts` (bounded `per_page`, 25 at most) and `list-forum-discussions` (bounded `limit`) over a
   recent window.
2. For items with unusually high `replies_count` or `reactions_count` relative to the norm, pull the
   comments.
3. Surface: threads with heavy back-and-forth between few participants (usually an argument), comments
   with attachments, and content on **less-checked surfaces** — Media center files, opportunities,
   projects.

**Report what you looked at and what you did not.** "The last 30 days of posts and forum discussions;
not Media center or opportunities" is honest and useful. Never imply a full sweep when you checked
one surface.

**Lead the sweep report with the outcome**, against the last sweep when the admin has it: open
issues and how long the oldest has waited, issues resolved since, and repeats ("3 open, oldest 2
days; 5 resolved since last month; 1 repeat, same thread"). It serves *Member value* (a community
members trust). Set the next sweep as the check-in date. Comment and reaction counts are signals
of where to look, not the result.

**Do not make the judgement call.** Flag what looks like it needs a human and say why. "Fourteen
replies between two members in ninety minutes" is a useful observation; "this comment is abusive" is
the admin's call, not yours.

## Play 3 — Forum discussions

`list-forum-discussions`, `get-forum-discussion`, `create-forum-discussion`,
`update-forum-discussion`.

Discussions are the highest-stakes content: persistent, threaded, and where disputes escalate. Common
moderation jobs:

- **An off-topic thread** — `update-forum-discussion` to retitle or recategorise rather than remove
  (confirmed and backed up as above). Often enough on its own.
- **A thread that needs an official reply** — usually the *right* answer. A timely admin response
  de-escalates better than any edit, and it is visible to everyone already watching. To find them,
  target discussions with **no admin reply**, ranked by how long they have waited, rather than the
  most-commented: read the replies with `list-content-comments` (`parent_type: "forum_discussion"`)
  and check the authors against `list-admins`. Show the top ten, oldest first. Draft the reply,
  show it, and post it as the admin with the User MCP `create-comment`
  (`parent_type: "forum_discussion"`).
- **A quiet thread with an unanswered question** — not a moderation problem but worth surfacing; see
  `community-briefing`.

**Replies go out as the admin, through the User MCP.** The User MCP has the forum and comment tools,
so the admin replies **as themselves**, which is usually the better de-escalation. If the User MCP
is not connected, invite the admin to add the Hivebrite User connector for this same community,
sign in with their own member login and ask again; draft the reply meanwhile so it is ready. If they
can't or won't (or it isn't available on their community), post it through the Admin MCP under their
own member account, as `hivebrite-getting-started` Step 2 describes. Confirm the exact text first: a
posted reply stays until removed in the back office.

## Play 4 — The approval queue

`list-approvals` lists the pending requests by default; `status` (`pending`, `approved`, `rejected`,
`joined`, `linked`, `open_signup`, `manual_archived`, several allowed) lists others, and `search`
narrows by name or email. It pages with a cursor: `page_size`, then pass `pagination.end_cursor` as
`after` while `pagination.has_next_page` is true. Each row is the full request, so `get-approval` is
rarely needed. Act with `approve-approval`, `reject-approval`, `link-approval` (attach the request to
a member who already exists) or `archive-approval` (set it aside without a decision, final).

Approvals are **requests to join the community** (sign-ups waiting for an admin), not content.
Requests to join a group are a separate queue, per group: `list-group-join-requests` (group id from
`list-groups`), then `approve-group-join-request`, `reject-group-join-request` or
`archive-group-join-request`. A group request from someone who is not a member yet carries
`community_join_request_id`: decide that request to join the community first. **Oldest first, one at
a time, on the admin's explicit decision.** Never batch. A decision is final once sent, and no email
goes out unless the admin chooses one (`send_email`: `default` or `custom`): ask which.

See `member-onboarding` for the join-request workflow specifically.

## Rules

- **Removal is done in the back office.** Say so directly and give exactly what and where. Never
  substitute an edit for a removal the admin asked for.
- **Confirm and back up every edit.** Current → new text shown, current values saved, explicit yes.
- **Never edit to change meaning.** Corrections yes, sanitising no.
- **Reports are reviewed in the back office.** Say what your sweep covered rather than implying you
  saw everything.
- **Quote, don't paraphrase.** For a disputed item, the exact text is the evidence.
- **Check the impersonator field** (Audit log add-on). It settles most authorship disputes.
- **Audit-log dates are ISO**, in `created_at_from` / `created_at_until`.
- **Describe, don't judge.** Report the observable pattern; the decision is the admin's.
- **Prefer replying to removing.** An official answer usually de-escalates better than an edit, and
  the assistant can draft and post it end to end.
