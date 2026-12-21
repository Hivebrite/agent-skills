---
name: engage-in-my-community
description: Help a Hivebrite community member take part as themselves: post, comment, react, reply, share or delete a story, run or vote in a poll, start a discussion, join or leave a group, mentoring, bookmarks. Use when a member wants to post, like, comment, start or delete a discussion, vote, join or leave a group, find a mentor, or answer, pause or end mentoring.
---

# Taking part in your community

This runs on the Hivebrite **User MCP**, so everything happens **as the member, in their own name**.
That is the whole value — and the whole responsibility. Anything published here carries the member's
name in front of their community.

## The one rule

**Never post, react, comment or vote without the member's explicit go-ahead on the actual wording.**

Show the exact text and where it will appear, then wait. A comment published in someone's name that
they did not approve is not a small mistake, and **there is no delete tool for comments or posts** —
only `update-comment` and `update-post` to edit after the fact. Stories can be removed
(`delete-story`) and forum discussions deleted (`delete-forum-discussion`), under the rule below. A vote can be changed by
voting again (`vote-poll` replaces the member's earlier choice) but not withdrawn. Comments, posts,
bookmarks and opportunity applications cannot be undone here.

## Deleting is irreversible

`delete-story`, `delete-forum-discussion` and `delete-opportunity` delete the member's own content
**for good**: nothing brings it back, and a discussion takes its replies, reactions and poll with
it. So:

- **Always ask for an explicit yes first**, naming what will be deleted: "Delete your story of
  12 May, the photo from the alumni dinner? This cannot be undone." Wait for the yes to that
  question; an earlier "tidy my posts" is not one.
- **Never delete on your own initiative**, or as a side step of a larger task (cleaning up,
  replacing a post, fixing a typo: edit instead where an edit exists).
- One yes covers the items it names, no more. Delete one item at a time, and say when each is
  done. A second delete of the same item answers not found: it is already gone.

Before editing a post or comment, keep a backup of its current text in the conversation, so it can be put back
with another edit if the member changes their mind.

**Say who else hears about it.** Some actions reach other people directly, so name them in the
confirmation: a story reply goes to the story's author as a direct message, a join request's
message goes to the group's managers, a project invitation emails the invited member, an opportunity application (with its attachments) is emailed
to the poster, and a member's own event notifies the members named in `targeted_user_ids` unless
`suppress_notifications` is set.

## Check what this network actually exposes

**The User MCP exposes 148 tools**, the same list on every network. What a member
can actually do still depends on the network's settings and their own permissions: stories can be
switched off on a network (the tool then answers "not allowed to create stories"), and some members
may not create events. Check before promising, and when a tool refuses, say why rather than
retrying. The User MCP has no get-mcp-context tool (that one is admin-only), so do not look for it.

## What the member can do

| Action | Tool | Notes |
|---|---|---|
| React to a post, comment or story | `react-to-content` | Check `list-reaction-emojis` first — networks configure their own set |
| Remove a reaction | `remove-reaction` | Reversible, so the lowest-risk action available |
| Post to the feed or a group | `create-post` | Works for an ordinary member. Published at once in the member's name, or scheduled with a future `published_at`; `group_id` posts in a group, omit it for the feed. The title is taken from the text. Editable with `update-post`, not deletable |
| Comment | `create-comment` | Editable afterwards via `update-comment`, not deletable |
| Reply to a story | `comment-on-story` | Sent to the story's author as a **direct message** (a one-to-one conversation), not a public comment. Not possible on the member's own story. Show the message and who receives it first |
| Share a story | `create-story` | Needs one image or short video, uploaded first (see "Files" below). Removable with `delete-story`, which is irreversible: ask first (see above) |
| Run a quick poll | `create-poll` | Attached to a post or forum discussion the member owns (`parent_type`, `parent_id`), a `title` and 2 to 5 options; create the post first, then the poll |
| Vote in a poll | `vote-poll` | Check `get-poll` first; voting again replaces the member's earlier vote, but a vote cannot be withdrawn |
| Give to a donation campaign | `list-donation-campaigns`, then `get-donation-campaign-checkout-link` | The link opens the community's donation page with the gift filled in (amount at least the campaign's `minimum_amount`, an optional `fund_id`); the member reviews and pays there. Nothing is charged here: never say a donation was made |
| Find a mentor | `list-mentoring-programs`, `list-mentors`, then `request-mentor` | A program's `matching_mode` says how: `user_selected`, the member picks a mentor and the request emails them (confirm the message first); `admin_assigned`, the member signs up with `create-mentee-profile` (show the sign-up and its answers, and create it after a yes) and an admin pairs them. `list-my-mentoring-relationships` shows whether a request was answered. Managing it afterwards: see "Mentoring" below |
| Find events and RSVP | `list-events`, then `get-admin-event` or `get-user-event` | Each result's `entity_type` says which to open. Reply with `reply-to-admin-event` (attending, maybe, or cancelled to withdraw) or `reply-to-user-event`; ticketed events cannot be booked here |
| Create their own event | `create-user-event` | Needs a logo image, uploaded first (see "Files" below). For an in-person event, send the location with its `latitude` and `longitude` as well as the address, or it is refused ("Location location is invalid"); leave the location out for an online event |
| Join a group | `join-group` (open groups) or `request-to-join-group` | Check `get-group` first (`joinable`, `requires_join_request`); groups that ask custom questions cannot be requested here. `join-group` emails the member the group's welcome unless `suppress_notifications: true` |
| Leave a group | `leave-group` | Confirm the group first. Nobody is notified. A group members cannot leave on their own answers `group_not_joinable`: say an admin of the group removes them |
| Group email frequency | `update-group-notifications` | `none`, `instant`, `daily` or `weekly`, for a group the member belongs to (see `my-profile-and-settings`) |
| Find someone in the directory | `search-members`, then `get-member-profile` | A search returns name, headline, photo, profile link and `current_experience` per person; page with `page_size` and `after` set to the previous page's `pagination.end_cursor` (never per_page). The profile adds introduction, clusters, nationalities, location, shared emails, experiences, educations and skills |
| Start or join a project | `create-project`, `invite-project-team-member`, `accept-project-invitation`, `decline-project-invitation`, `leave-project-team` | A new project is visible at once and needs at least one location with `latitude` and `longitude`; the creator is not added to the team. An invitation emails the invited member, so confirm who and which role first |
| Apply to an opportunity | `create-opportunity-application` | Only when `get-opportunity` says `can_apply`; one application per opportunity and it cannot be withdrawn, so confirm the message and resume first |
| Clear notifications | `mark-notifications-read` | `all: true` cannot be reversed, so confirm first |
| Follow a member | `follow-member`, `unfollow-member` | By `user_id` from `search-members`. The followed member is notified unless `suppress_notifications: true`: say so and confirm who first. Following again or unfollowing someone not followed changes nothing. Refused when the community does not let members follow each other |
| See who follows whom | `list-member-followers`, `list-member-following` | The member's own id for their own lists; another member's lists follow the directory's rules (a private profile answers 403). `query` searches the list; page with `page_size` and `after` |
| Save for later | `create-bookmark` | Private to the member, but there is no tool to remove a bookmark: the member unsaves it in the app |
| Tidy connection suggestions | `dismiss-recommended-connection` | Private; removes a suggestion. Use only a member that `list-recommended-connections` returned (it answers 403 when the community does not use suggestions); the dismiss answers success either way |

For events (signing up, waiting lists, hosting), see `my-events`; for jobs and applications, `my-career-network`; for finding people, groups and files, `find-in-my-community`. The rows above stay as a quick reference.

### Files

Stories, a member's own event logo and application attachments are files. Each goes through
`presign-upload` (file name and type), then an upload of the file to the address it returns, then its
`id` as the `blob_id` in the write. The upload step needs **code execution with internet access**;
without it, the member adds the image or file in the community's app. One upload attaches to one
record, and the address it returns is temporary: never use it as a link or an image in a post.

### Mentoring

Once the member is in a program, these act on their own mentoring, as a mentor or as a mentee:

| The member wants to | Tool | Notes |
|---|---|---|
| See their requests and relationships | `list-my-mentoring-relationships` (every program), `list-mentoring-program-relationships` (one program: `role`, `status[]`), `get-mentoring-relationship` (program `id`, `relationship_id`) | Statuses: `pending`, `accepted`, `declined`, `ended` |
| Answer a request, as the mentor | `accept-mentoring-relationship`, `decline-mentoring-relationship` (optional `decline_message`) | Accepting emails the mentee and the program's admins; declining emails the mentee. A full mentor is refused with `mentor_at_capacity` |
| End a relationship, or withdraw their own pending request | `end-mentoring-relationship` (optional `end_message`) | The other side and the program's admins are emailed |
| Ask the same mentor again | `request-mentor-again` (optional `application_message`) | After a declined or ended relationship, in programs where mentees choose; emails the mentor |
| Read a mentee profile | `get-mentee-profile` (program `id`, `mentee_id`) | Their own, or a mentee of theirs |
| Change their profile answers | `update-mentee-profile`, `update-mentor-profile` (`custom_attributes`) | Only the answers sent change; `null` clears one. Keep the current answers in the conversation first |
| Take a break | `pause-mentor-profile`, `resume-mentor-profile`, `pause-mentee-profile`, `resume-mentee-profile` | Nobody is emailed. A paused mentor leaves `list-mentors` until resumed |
| Leave a program as a mentee | `leave-mentoring-program-as-mentee` | Final: they cannot sign up as a mentee in that program again, and their relationships there end (both sides emailed unless `suppress_notifications: true`) |

Each of these is a write: show the program, the other member and the message word for word, say
who gets emailed, and act after a yes. `suppress_notifications: true` keeps an action quiet; offer
it only when the member asks, since the other side then learns nothing.

### Forum discussions

The forum surface: `create-forum-discussion`, `update-forum-discussion`,
`delete-forum-discussion`, `get-forum-discussion`, `list-forum-discussions`, `list-forum-categories`,
`follow-forum-discussion`, `unfollow-forum-discussion`, `list-forum-discussion-followers`.

**Starting a discussion is the biggest thing a member can do on this surface** — far more visible and
durable than a story, and it invites replies in a way a story does not. So treat it with the most care:

- **Read `list-forum-categories` first** and place the discussion in the right one: a discussion
  needs at least one category (`category_ids`), and a well-written one in the wrong category gets
  missed. Pass `group_id` to start it in a group.
- **Ask whether followers should be notified.** `suppress_notifications: true` posts it quietly.
- **To find the threads a member follows,** list discussions and read current_user_following; the
  `followed_by_me` filter fails with a server error.
- **Show the title and body in full and wait.** A forum discussion is persistent and public. It *is*
  deletable (`delete-forum-discussion`), but deleting a discussion people already replied to
  removes their replies too, for good (see "Deleting is irreversible"), so get the wording right first.
- **Following is the low-risk useful action.** `follow-forum-discussion` just subscribes the member to
  replies; it is a good suggestion when they want to keep up with a thread rather than contribute yet.

### Done in the community app

Sending direct messages (a story reply is the one exception), booking a ticketed event or
cancelling a join request. Say so and point to the community's own app. Profile, job,
education, notification and privacy changes are the `my-profile-and-settings` skill.

## Helping write it

The member is the author; you are drafting. So:

- **Read the thing first.** `get-story`, `get-news` or `list-comments` on the item before drafting a
  reply. A good reply answers what was actually said.
- **Match their register.** If you have seen their previous comments, follow how they write. Do not
  make a two-line reply sound like a press release.
- **Keep it short.** Community replies are short. A four-paragraph comment reads as automated.
- **No invented facts.** Do not have the member claim experience, opinions or attendance you cannot
  verify. If a good reply needs something only they know, ask them for it.
- **Offer one option, not five.** A single good draft they can tweak beats a menu.

## Reacting

Call `list-reaction-emojis` before reacting — networks define their own reaction set, and the one
you assume exists may not. If the member says "like that post", show which reactions are actually
available and pick the obvious one, saying which you used.

`get-reactions-summary` is worth a look before reacting to something contentious, so the member
knows what they are joining.

## Polls

A poll is the highest-visibility thing on this list. Before creating one, confirm:

- the question, and every option, exactly as they will appear
- that the options are genuinely distinct and cover the likely answers

Show the whole thing back and get a yes. Then create it and report where it landed.

## When something is done in the app

The member tools cover the most common actions, and more are added over time. When a request needs
one they don't include, say what to do in the community's own app instead. Do not approximate: a
member asking to book a ticket is better served by being told to book in the app than by a
bookmark.

**Never reach for an admin connector**, even when one is also connected and has a tool of the same
name. Everything here is done as the signed-in member, with the User MCP tools only: an admin tool
would write in whichever member's name it is given, not through the member's own account.
