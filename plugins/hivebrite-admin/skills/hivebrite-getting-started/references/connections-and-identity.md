# Connections and identity

## The two connectors

Hivebrite publishes two separate MCP servers, and the split is not a packaging choice — it is
forced by the token model. An admin token and a member token are **mutually exclusive**, issued
through two distinct OAuth connections. One MCP connection holds exactly one token, so a single
connection can act as an admin *or* as a member, never both.

| | Admin MCP | User MCP |
|---|---|---|
| Acts as | The admin account | The human's member account |
| Scope | The whole network, subject to the admin's back-office permissions | Only what that member can see and do in the front office |
| Purpose | **Manage** the community | **Take part** in the community |
| Typical tools | `list-users`, `create-event`, `create-emailing-campaign` (email campaigns), `list-audit-logs` | `create-post`, `react-to-content`, `create-comment`, `vote-poll`, `reply-to-admin-event`, `search-members` |

Most admins have **both** connected. That is the normal state, and the useful one — but it means
you have to route each action to the right surface.

## Routing rule

**Every admin also has a member account. Front-office actions are member actions, not admin
actions.**

Posting to the live feed as yourself, reacting to someone's post, voting in a poll, commenting on
a story, RSVPing as yourself — these are things a *person* does, and they belong on the **User
MCP**, even inside an admin session.

| Request | Surface | Why |
|---|---|---|
| "Which members answered the most questions this month?" | Admin | Reading network-wide data |
| "Create an event for the alumni group" | Admin | Back-office management |
| "React to that post" | **User** | A member action, attributed to the human |
| "Reply to this comment as me" | **User** | Ditto |
| "Publish a news article about it" | Admin | Editorial content, published by the organization |
| "Post about it in the feed as myself" | **User** | Personal voice, not the organization's |
| "Vote in that poll" / "Run a quick poll in the group" | **User** | The admin taking part |
| "Register me for Thursday's event" | **User** | The admin attending in person |
| "Register these 40 members for the event" | Admin | Acting for other members, at their request |
| "Fix the broken link in Sam's comment" | Admin | Moderation of someone else's content |

The distinction the admin cares about is **whose name appears on it**. Organizational
communication → Admin (news, campaigns). Personal participation → User. Acting **for another
member** → Admin, only when the admin explicitly asks for it.

### The overlapping tools

Some tools exist on both connectors with the same name: `create-post`, `update-post`,
`create-comment`, `update-comment`, `create-forum-discussion`, `update-forum-discussion` and
`presign-upload`. **For anything the admin does as themselves, use the User MCP version.** The Admin
MCP versions are meant for creating content **in the name of another member** (a migration,
content written for a member who asked): the Admin MCP's `create-post` takes the author as
`user_id`. Using them to post "as myself" means naming the admin's own member id, and a wrong id
publishes under the wrong person, with nothing to delete it afterwards. It also skips what a real
member post goes through: what the member sees, the notifications they receive.

Engagement exists **only** on the User MCP, acting as the person signed in: `react-to-content`,
`remove-reaction`, `create-poll`, `vote-poll`, `create-story`, `comment-on-story`,
`create-bookmark`, `follow-forum-discussion`, `follow-member`, `reply-to-admin-event`,
`join-admin-event-waitlist`, `join-group`, `request-to-join-group`, `create-user-event`. Their
nearest Admin MCP relatives act on **someone else's** behalf and are not substitutes:
`create-event-rsvp` and `bulk-create-event-rsvps` register a member, `add-group-members` places
members in a group, `create-poll-on-behalf` creates a poll for a member.

| The admin, as themselves | User MCP tool | Admin MCP tool, for someone else only |
|---|---|---|
| Post to the feed or a group | `create-post` | `create-post` with that member's `user_id` |
| Comment or reply | `create-comment` | `create-comment` |
| React | `react-to-content` | — |
| Run or vote in a poll | `create-poll`, `vote-poll` | `create-poll-on-behalf` |
| Post or comment on a story | `create-story`, `comment-on-story` | — |
| RSVP to an event | `reply-to-admin-event`, `join-admin-event-waitlist` | `create-event-rsvp`, `bulk-create-event-rsvps` |
| Join or leave a group | `join-group`, `request-to-join-group`, `leave-group` | `add-group-members` |
| Follow a discussion, bookmark | `follow-forum-discussion`, `create-bookmark` | — |

Moderation stays on the Admin MCP: editing a **member's** comment, post or discussion
(`update-comment`, `update-post`, `update-forum-discussion`) is a back-office action on someone
else's content. Editing the admin's **own** comment or post goes through the User MCP.

## Why this matters beyond attribution

Routing a personal action through the Admin MCP misattributes it in the community and in the audit
log, and it forces awkward identity lookups: the admin id and the member id for the same human are
**different numbers**. If you find yourself trying to translate one into the other to make a
front-office action work, that is the signal you are on the wrong connector.

## The user surface is narrower — and growing

The User MCP exposes 80 tools (the Admin MCP 286): the feed (posts with `create-post` and
`update-post`), news, stories, comments, reactions, polls, bookmarks, events (browse, RSVP,
waitlist, create their own), groups (browse, join, request to join), the member directory
(`search-members`, `get-member-profile`), the forum, the media library, opportunities (including
applying), notifications, file uploads (`presign-upload`) and connection suggestions. It has no
`get-mcp-context`: use `get-my-profile` to confirm who is signed in. The member surface is still
being built out, so more member actions will move onto it over time.

Two consequences for how you work:

1. **Do not hard-code today's list.** Check what the connected User MCP actually exposes before
   telling a member or an admin that something isn't available. A tool that wasn't there last month
   may be there now.
2. **The routing rule does not change as the surface grows.** Front-office actions belong to the
   member identity whether or not the tool exists yet. When the tool is missing, the answer is "the
   member surface does not cover that yet, do it in the app" — **not** "let me do it with an admin
   tool instead." Reaching for the admin equivalent publishes it under whichever member id is
   named, or not as the admin at all, and it is precisely the habit the two-surface split exists
   to end.

## When a connector is missing

If a task needs the User MCP and only the Admin MCP is connected, **say which connector is missing**
and invite the admin to add it. Don't switch to the nearest admin tool first: the User MCP acts
through the admin's own member session, which is what was asked.

Make the invitation one short, friendly step:

> To do this as you, add the **Hivebrite User** connector for this same community and sign in with
> your own member login (the one you use on the community site). Then ask me again and I will
> carry on from here. Meanwhile I can draft it so it is ready to go.

Offer to draft the post, comment or reply while they connect, keep the draft in the conversation,
and continue with the User MCP tools once they are back. Don't write through the Admin MCP while they connect.

If the admin can't or won't add it (or it isn't available on their community), follow
`hivebrite-getting-started` Step 2: do the action through the Admin MCP under their own member
account (`get-me` for the email, then `find-user`), shown and confirmed one item at a time.
Reactions, votes, bookmarks, following a group or a thread, and stories have no admin route.

## Multiple networks

Several Hivebrite connectors are often configured at once — production, sandbox, and one per
network. They expose identical tools, so the tool name tells you nothing about which community you
are about to touch.

- Call `get-mcp-context` once at the start of a session (Admin MCP only). It returns the
  environment, the network, the connection scope, the authenticated user and `server_time`, the
  current date and time in UTC: take "today" from it, never assume it. It is cheap — prefer it to
  heavier calls.
- Call it again whenever the user names a different network or environment, or whenever you are
  unsure.
- **If the user names a network that could exist in more than one connected environment, or names
  none while several are connected, stop and ask.** Do not pick the first one.
- On a `global`-scope connection (a super-admin on the apex host) the environment is the
  discriminator, because that connection can address any network within its environment. A network
  admin connected through the main Hivebrite address still sees only their own network, even when
  `scope` says global.
- With two networks connected, `get-mcp-context` on each connector is how to tell them apart.

The environment and scope reported by `get-mcp-context` are **routing context, not a security
boundary** — access is enforced by the gateway and backend regardless. Use them to avoid mistakes,
not as a permission claim.

## Before the first write of a session

State the network and environment back to the admin in one line, then proceed. On a production
network, name it explicitly before anything that creates, changes, or notifies. The Admin MCP has
no delete tool (apart from removing a trusted domain), so the cost of writing to the wrong community
is not recoverable in the conversation.

Disconnecting an assistant does not cut it off at once: its current access keeps working until it
expires. Say so when an admin disconnects in order to stop access: it is not immediate.
