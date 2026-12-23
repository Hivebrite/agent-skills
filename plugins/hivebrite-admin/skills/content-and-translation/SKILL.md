---
name: content-and-translation
description: Create and maintain Hivebrite community content — news articles, custom pages, live-feed posts, forum discussions and Media center entries — including translating items in place per locale, and auditing translation coverage accurately. Use when the user wants to write or publish news, a page or a post, start a forum discussion, add media or files, translate content into another language, audit translation coverage, clean up their Media center, or edit many news posts at once.
metadata:
  category: Data and governance
---

# Content and translation

**Group admins:** call `get-me` before the first read; when it answers `admin_type: "group"`, a
group admin with the group right for news, the Media center or forums manages that content in their
own groups; the community's own news and custom pages are for the community's admins. Never retry a
refused call or reach the same data through another tool.

Two things shape how content is written from the assistant; tell the admin early. Answer in the
names the admin sees: news, custom pages, live feed posts, Media center, groups (`topic` in the
tools), community.

**Before a content plan, a series or a content audit**, ask "Which members need this content, and
what should it help them do?" and agree one outcome number: the next step the content asks for
(registrations for the event it announces, new members in the group it promotes, gifts to the
campaign it supports), counted the same way before and after. Record today's value
(`hivebrite-getting-started`, "Outcome first, then proof"). Writing or translating one item skips
this.

## 1 — Content is written as HTML; builder layouts live in the back office

Content goes in as **HTML**. The page builder and the email builder are used in the back office.

That matters most for **builder (drag-and-drop) pages**: their layout does not survive a read and
write-back as HTML, and writing one back can flatten the layout the admin built. So:

- **New content** — writing HTML through the MCP is fine and works well.
- **Existing builder-made pages** — treat as read-mostly. Warn before editing, and prefer that the
  admin edits those in the back office.
- **Email campaign content** — also written as HTML; see `comms-and-campaigns` for drafting and
  sending.

When you create content, keep the HTML simple: headings, paragraphs, lists, links, emphasis. Complex
nested markup is where layout differences start.

## 2 — Which content takes per-locale writes

Per-locale translate-in-place is supported by passing a `locale` parameter, which writes that
language's version of the item without touching the others.

| Content type | Per-locale writes |
|---|---|
| Custom pages | ✅ |
| News posts | ✅ |
| Events | ✅ |
| **Forum discussions** | ❌ no `locale` on the forum tools; a discussion is written in one language |
| **Email campaigns** | ❌ no `locale` — a "translation" is a second campaign |
| **Group descriptions** | ❌ no locale selector; writes go to the default language |
| **Mentoring programs** | ❌ a program is written in one language |

The supported locale list is long (en, en-GB, fr, de, es, it, nl, nl-BE, pt, pt-BR, ru, zh-Hans,
zh-Hant, ja, ko, he, pl, sv and more) — check the tool's enum rather than guessing a code, and note
`en` and `en-GB` are distinct, which is exactly the dual-English setup some communities run.

**Translating in place:** call the update tool with `locale` set to the target and the translated
fields. The source language is preserved. This works for pages, news and events: the French subject
and body of a news post are stored next to the untouched English. Files are shared by every
language: attachments and embedded images belong to the post, not to one locale.

**One at a time.** Translation is one call per item, so a hundred-page site is a hundred calls, so
for anything large: tell the admin the cost, agree a scope, and work through it in reviewed batches
rather than launching a long unattended loop.

## Checking translation coverage

When an item has no content for a locale, Hivebrite **silently falls back to the default
language**: a read with `locale` set looks identical to a real translation. So a single-locale read
cannot tell "has a genuine FR version" from "showing EN because FR is missing".

**News and events can be checked directly.** With `include_all_locales: true`, `title` / `subject`
and `description` / `content` come back as one entry per stored language (`{"en": ..., "fr": ...}`);
a locale missing from that map is missing.

- **Events: a page at a time.** `list-events` takes `include_all_locales: true`, so one call covers
  up to `limit` events. Each event is several KB, so keep `limit` at 10 and page with `offset`.
- **News: one call per post.** `list-news` has no such option, so list the posts (`draft: false`,
  `limit` 10), then `get-news-post` with `include_all_locales: true` on each. Bound the scope (a
  date range or a category), say how many you checked, and stop to report before going past about
  25 posts.

**Custom pages need a comparison.** `get-customizable-page` has no such option, so fetch each page
in both locales and compare the text: page by page, an indication rather than proof, and costly. If
the strings match, it is *probably* untranslated, but a short title legitimately identical across
languages produces a false positive.

**Say this plainly** when asked for a coverage audit. For pages, offer the diff approach with its caveat and a
bounded scope, and be clear the output is an indication rather than a definitive list. A confident
wrong list here sends someone off to "fix" translations that exist.

Related: **the community's language options are managed in the back office.** Adding or retiring
an available locale is done there, and `get-network-settings` does not return the locale
configuration. So "help me retire our second English" is a back-office task: say so straight away.

## Creating content

**News** — `create-news-post`, `update-news-post`, `duplicate-news-post`, plus
`list-news-categories` for categorization. News is the right vehicle for anything that should persist
and be linkable: recaps, announcements, member spotlights.

- **A duplicate is a draft titled "Copy …"** (in each language), with the original's cover,
  attachments, categories and groups. Always rename it with `update-news-post` before publishing,
  and offer to change what differs (date, category, cover).
- **A new news category is for community-level news only** unless you say otherwise:
  `create-news-category` leaves `available_for_all_groups` off. For news posted in groups, set
  `available_for_all_groups: true` or name the groups in `group_ids` (one or the other, not both).

**Custom pages** — `create-customizable-page`, `update-customizable-page`,
`list-customizable-pages`, `get-customizable-page`. Good for durable reference content. Read a page
with `excluded_fields` set to `content` and `short_description` unless you need its body: a page body
is often too large and the call fails.

- **Send `url` even for an ordinary page:** `create-customizable-page` and
  `update-customizable-page` ask for it, so send `""`. They also take `owner_id`: for a community
  page, the community's `network_id` from `get-mcp-context`.
- **Hiding a page from the menu but keeping it:** set `display_private` and `display_public` to
  `false`. A published page stays reachable by its address for whoever `accessible_status` allows;
  `draft: true` is what takes it offline.
- **An `<iframe>` loses its own `style`** when saved: it is replaced by one that stretches the frame
  over its container. Wrap it in a `<div>` with `position: relative`, a width and a height, or it
  covers the page.

**Live-feed posts** — `create-post`, `update-post`. On the Admin MCP a post is published **in the
name of the member in `user_id`** (required, the author of the post), not the organization's: use a
news post for the organization's voice. So the Admin MCP versions are for writing **in another
member's name** when the admin explicitly asks (a content migration, a post written for a member
who requested it). A post, reply or comment from the admin **as themselves** goes through the User
MCP's `create-post`, `create-comment` (and `update-post`, `update-comment` for their own), never the
admin tool with their own `user_id`: a wrong id publishes under the wrong person, and it skips what
a real member post goes through. If the User MCP is not connected, invite the admin to add the
Hivebrite User connector for this same community, sign in with their own member login and ask
again; draft the post meanwhile. If they can't or won't (or it isn't available on their community),
do it through the Admin MCP under their own member account, as `hivebrite-getting-started` Step 2
describes.

**Forum discussions** — `create-forum-discussion`, `update-forum-discussion`,
`list-forum-discussions`. Signed by a member (`on_behalf_of_user_id`), and some communities require a
category. The best tool for restarting a quiet group: a discussion invites replies in
a way a post does not. The same rule applies: a discussion the admin starts **as themselves** is the
User MCP `create-forum-discussion`; the Admin MCP one, with `on_behalf_of_user_id`, is for another
member's name only, when the admin asks for that.

**Editing many news posts.** News has no bulk update tool: `update-news-post` is one call per
post (`hivebrite-getting-started` Step 3 rules 1 and 3). To change the same field across many posts
(a category, visibility, a pin, a cover):

1. Read the posts once with `list-news`, a page at a time, and pick the ones to change from those
   rows. Do not call `get-news-post` per post unless you need a field the list does not return.
2. Dry run: list the posts that will change with each field's current → new value, and say how
   many calls it will take. Save the current values (post id and each field to change) to a local
   CSV or JSON backup and tell the admin where it is: it is what a reverse update is built from.
   Get an explicit yes, and agree a batch size (for example 25 at a time) rather than one long
   unattended loop.
3. Send only the field that changes; the rest of the post is kept. The update's answer is the saved
   post, so do not read it back.
4. A new cover or attachment needs its own upload for each post: an upload attaches to one record
   only, and reusing a `blob_id` on a second post is refused. Count those uploads in the cost.
5. Pace the calls (about 150 a minute per person at most). On "Too many requests", stop, wait about
   a minute and continue; never retry in a loop.

`update-news-post` sends members no notification, so a bulk edit is quiet; changing
`published_at` to the past publishes a draft, so leave it out unless that is the point.

**Always create unpublished where the tool allows it**, show the admin, and let them publish. Content
notifies members. The same applies to custom pages and translations: show the page and locale, the
current and new text, and keep the current version before `update-customizable-page`.

## Media center — files and links

`create-media-file` takes either an **uploaded file** (`file`, plus an optional `thumbnail`) or an
**external link** (`external_url`). Uploading needs code execution with internet access: call
`presign-upload` for each file, send the file to the address it returns as a form upload (every
returned field unchanged, the file last), then pass `{"blob_id": …}` to the write tool. The details
(copying between communities, large batches) are in `files-and-content-migration`. Without code
execution, only link entries are possible: say so in the first reply.

"Bulk upload these 200 PDFs" is possible with code execution: one `presign-upload` and one upload
per file, then `bulk-create-media-files`, up to 100 files per call. Folders: `create-media-folder`,
`bulk-create-media-folders`. **Moving** a file or a folder is `update-media-file` /
`update-media-folder` with a new `parent_id`; list the items with their current and new folder, keep
that list as the backup, and confirm before moving. Reads (`get-media-file`, `list-media-files`)
carry the download and preview links inline.

**Auditing the Media center** is a useful read-only job: `list-media-files` and
`list-media-folders` to find dead links, duplicates, and files parked outside any folder. Keep
`limit` at 10 and page with `offset`, and report by folder: every file row carries long signed
preview and thumbnail links, as every `list-news` row carries several signed cover links, so a
wide page of either is very large.

**Cover images, logos and attachments** on news, events, forum discussions and organizations work the
same way: upload, then reference by `blob_id`. A freshly attached file reads as the default image or a
null link until its virus scan ends (seconds, up to a minute), and images come back as compressed
WebP. See `files-and-content-migration`, which also covers copying content between communities.

## Auditing content

Reasonable and cheap:

- **All custom pages**, with titles and last-updated dates — find stale pages
- **News by category** — spot gaps and over-served topics
- **Media center structure** — dead links, unfiled files, empty folders
- **Content that led nowhere** — for items that ask members to do something, check whether they did
  it (registrations for the linked event with a `network_event_ids` condition on `list-users`, or
  the linked group's members with `list-group-members`, both read from `pagination.total`). These
  totals include members who registered or joined before the item went out, so record the count when
  it is published and compare with that. View counts are not returned by the tools; reactions and
  comments are a signal of reach, not the result.

Bound every sweep (`per_page` is 25 at most; news, forum and media lists page with `limit`), report
by section, and end with a recommendation per item: update, merge, archive or leave.

**Close a plan or audit on the outcome number** against its starting value (for example "the
volunteering news series: the Volunteers group went from 40 to 54 members since 2 May"), with its
area (*Member value* for content that helps members, *Admin gain* for a clean-up that saves upkeep)
and a check-in date. Reactions and comments follow as supporting signals.

## Rules

- **Draft first, always, and confirm every write.** Content notifies members, and from the assistant
  it is final: a created item stays until removed in the back office, and an update is reversed
  only by another update (`hivebrite-getting-started` Step 3 rule 1).
- **Name the locale you wrote to.** "Created the FR version, EN untouched" removes all doubt.
- **Never claim translation coverage as fact.** Explain the silent fallback.
- **Warn before editing builder pages.** A builder layout can be flattened when written back as HTML.
- **HTML in, HTML out.** Say that content will be HTML if the admin expects builder output.
