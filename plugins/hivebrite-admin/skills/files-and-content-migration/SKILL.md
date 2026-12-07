---
name: files-and-content-migration
description: Attach files and images to Hivebrite content, and copy content with its files from one community to another. Covers cover images, logos, PDF and document attachments, images embedded in an article, and Media center files, on news, events, forum discussions, organizations and the Media center. Use when the admin asks to "attach this PDF to the news", "add a cover image", "upload these documents", "migrate our news from the old platform", "copy our content library to the new community", "clone this event with its files", "move our Media center", or says images or attachments went missing after a copy.
metadata:
  category: Data and governance
---

# Files and content migration

Attaching a file and copying content between communities are the same skill: a file is never sent
inside a tool call. It is **uploaded to storage first**, then **referenced** by the content. Get that
one mechanism right and every module works the same way. Answer in the names the admin sees: news,
events, forum discussions, Organizations, Media center, groups (`topic` in the tools), community.

## Before you start — two prerequisites

**1. Uploading needs code execution with internet access.** The file's bytes go straight from the
assistant to Hivebrite's storage, not through the MCP, so the assistant needs a code execution (or
code interpreter) feature that is turned on and allowed to reach the internet. Check before promising anything:

- **Available** → proceed.
- **Not available** → say so in your first reply. You can still create every record (text, dates,
  categories, groups) as a draft; the admin then adds the files in the back office. Never pretend a
  file was attached.

**2. For a migration, both communities must be connected** — usually two Admin MCP connectors.
Call `get-mcp-context` on each and read `environment` and `network_identifier` back to the admin:
"I'll read from *A* and write to *B* — correct?" Every write is final from the assistant: a record
created in the wrong community stays until someone removes it in the back office, since the
assistant has no delete tool (`hivebrite-getting-started` Step 3 rule 1).

## How a file gets attached (every module)

1. **`presign-upload`** with the file name and its type (`application/pdf`, `image/png`…). It
   answers with an upload address, a set of fields, and an **`id`**.
2. **Upload the file** (code execution): a multipart POST to that address with every returned field,
   unchanged, then the file itself last, under the name `file`. Storage answers **204**. A 403 means a
   field was altered or the upload waited past its hour: presign again.
3. **Reference it** in the write tool: `{"blob_id": "<id>"}` in the file field (see the table below).
   The write's own answer already shows the files (with null links until the scan ends), so one
   read about a minute later is enough to confirm them.

For several files, presign them all first (one call each), upload them in one code run, then make a
single write that references every `id`: a cover and three attachments on one event take four
presigns, one upload run and one `update-event`.

Three rules to watch:

- **One upload, one record.** An `id` can be attached once. Putting the same image on two posts means
  uploading it twice. A reused `id` is refused; on an event it comes back as a bare server error
  rather than a clear message, so do not read that error as an outage: presign again. In the bulk tools for news, Media center files and
  folders, forum discussions and organizations each item stands alone: a reused `id` fails only
  that item, the others are still created, so read the per-item errors and resend only those.
- **Files are virus-scanned after the write** — usually seconds, sometimes up to a minute. Until then
  a read shows the **default cover**, a **null logo** or a **null download link**, and an embedded
  image's `src` can be empty. Read the record again a minute later **before** concluding a file was
  lost.
- **Images are shown as compressed WebP**, but the original is kept. Read it from `original_url`
  (news covers, event cover and logo, organization images, forum discussion files) or from
  `download_url` (news attachments and embedded images, Media center files). That original keeps
  its format and size but may be re-optimised, so it is not always byte for byte the file you sent
  (a PNG can come back as an equivalent PNG of a different size). Documents (PDF, Word…) come back
  byte for byte.

## Which field takes which file

| Content | Tool | File fields |
|---|---|---|
| News | `create-news-post`, `update-news-post` | `cover_picture`, `attachments[]`, and images embedded in `content` |
| Events | `create-event`, `update-event` | `cover_picture`, `logo`, `attachments[]` |
| Forum discussions | `create-forum-discussion`, `update-forum-discussion`, `bulk-create-forum-discussions` | `cover_picture`, `uploads[]` (images, videos), `attachments[]` (documents) |
| Organizations | `create-organization`, `update-organization`, `bulk-create-or-update-organizations` | `logo`, `cover_picture`, `cover_picture_small` |
| Media center | `create-media-file`, `update-media-file`, `bulk-create-media-files` | `file` (or `external_url` for a link instead of a stored file), `thumbnail` |
| Media folders | `create-media-folder`, `update-media-folder`, `bulk-create-media-folders` | `cover` |

To **move** a Media center file or folder, send `parent_id` on `update-media-file` or
`update-media-folder` (the destination folder, or empty for the top of the library; same library
only). A folder moves with everything inside it. List each item with its current and new folder,
keep that list as the backup for moving it back, and confirm before moving.

The exact shapes and what a read returns for each are in
`references/file-tool-contracts.md`.

### Images embedded in a news article

An image *inside* the article body is not a field: it is an `<img>` in `content`. Upload it with
`presign-upload` as above, then set the image's `src` to the **upload address followed by `/` and
the `key` field** from that presign answer. Hivebrite attaches it to the post and rewrites the
`src` to its own link. Never leave a `src` pointing at another site or another community: those
links break when that site changes, and links read from a Hivebrite community expire.

Only a fresh upload is attached. Any other `src` is saved exactly as written and the write still
succeeds: a link to another site, a link read from another community, and a short
`/storage/<id>/download` link copied from another community's text (it points at a file this
community does not have). So rebuild the text with every `<img>` replaced by its new upload, and
drop the source's `data-upload-id` attribute.

## Copying content from one community to another

### Phase 1 — Inventory, then agree the scope

List what is to be copied, one module at a time, with a bounded page (`limit` 10–25). Tell the admin
what you found and what each record carries ("38 news posts, 31 with a cover, 12 with PDFs, 9 with
images in the text"). Agree:

- which records (all, a category, a group, a date range);
- **drafts or published** — default to drafts, so nothing reaches members until the admin checks;
- whether to keep the original publication dates (a past date keeps its place in the feed);
- how to map what differs between communities: **groups and categories** (match by name, ask when
  unsure), and **authors** (a member's id is different in each community — find them by email with
  `find-user`, or sign as the community).

Read the agreed scope back (which records, how many, into which community, as drafts or published)
and get an explicit yes before the first write.

A migration is what the Admin MCP content tools are for: they write **in the original author's
name** (`user_id` on posts and comments, `on_behalf_of_user_id` on forum discussions), at the
admin's explicit request. It is not a way for the admin to post as themselves: anything new the
admin writes in their own name goes through the User MCP (see `hivebrite-getting-started`).

### Phase 2 — Copy one record end to end, show it

Do the first record completely and show the result before touching the rest:

1. **Read** it on the source community.
2. **Download its files straight away**: covers, logos and forum files from `original_url`,
   attachments and Media center files from `download_url`, and every `<img>` in the text (its
   original is the `uploads[]` entry whose `id` is the image's `data-upload-id`, under
   `download_url`). Copy from the original, never from the smaller WebP link, or the copy loses
   quality. An image with no `data-upload-id`, or no matching entry (older articles, images linked
   from another site), is downloaded from its `src`; list any image that cannot be fetched for the
   admin. These links are signed and expire — embedded images within a couple of
   hours — so read and copy one record at a time, never "read everything now, copy later".
3. **Upload each file** to the destination and **create the record** with the files referenced.
4. **Read it back a minute later** and check: every attachment has a download link, the cover is not
   the default one, and every `<img>` in the copy has a `data-upload-id` listed in the copy's own
   `uploads[]`, with as many images as the source. An image without one was not attached: it still
   points elsewhere, even when its link looks local.

Once the first record is right, copy the rest with the module's bulk tool, never a loop of single
creates (still one upload per item):

| Bulk tool | Items per call |
|---|---|
| `bulk-create-news-posts` | 100 |
| `bulk-create-media-files`, `bulk-create-media-folders` | 100 |
| `bulk-create-forum-discussions` | 500 |
| `bulk-create-or-update-organizations` | 500 |

**Events have no bulk tool**: copying them to another community is one `create-event` each, paced
under the rate limit (`duplicate-network-event` only copies inside the same community).

These handle **each item on its own**: a failed item (for example a reused upload) does not undo
the others. The answer lists what was created and an error for each failed item by its position —
resend only those. A folder created in a batch cannot be the parent of another folder in the same
batch: build a folder tree one level per call. Long articles are safe: a news body over 64 KB is
stored whole.

In `bulk-create-news-posts`, each item takes the `create-news-post` fields plus `author_id` (the
member found with `find-user`; leave it out to sign as the community) and `external_id`: put the
source post's id there so a resumed run can tell what was already copied. Bulk-created news sends
members no notification, even with a past date.

### Phase 3 — Batch, with a log

Copy in batches of 10–20 records, each batch one bulk call (download and upload its files just
before, as the source links expire), re-check each batch after the scan, and keep a running list
"source record → new record, files attached ✓ / missing ✗". That list is the admin's proof the
migration is complete, and the place to resume from if the session ends.

## What does not come across (say it up front)

- **Image quality**, only if the copy is taken from the compressed WebP link. Copy from
  `original_url` or `download_url` and the image comes across unchanged.
- **Comments, reactions and view counts** are not part of the record; they are separate.
- **Media center thumbnails** are not copied with the file. Download the source's `thumbnail_url`
  and send it as `thumbnail`, or the copy gets a generated one.
- **Removing an attachment from an event**: `update-event` takes `attachments_ids_to_keep` — left
  out keeps them all, an empty list removes every attachment, a list of `attachments[].id` keeps only
  those. The update's answer lists what is left. News
  posts take the same field on `update-news-post`, and forum discussions take
  `attachments_ids_to_keep` and `uploads_ids_to_keep`. A removed attachment is not restored by
  another update without uploading it again, so download it and list what will be removed before
  confirming.
- **Links in the text to other pages of the old community** are copied as written; list them for the
  admin to update.

## Rules

- **Check code execution first.** No upload capability → say so, create drafts, hand off the files.
- **Confirm source and destination** with `get-mcp-context` before the first write, and the scope
  and count before each batch. Writes are final from the assistant.
- **Back up before updating.** Before changing existing records (a move, a new cover, an
  organization updated by `bulk-create-or-update-organizations`), save their current values to a
  local CSV or JSON file and tell the admin where it is.
- **Draft first.** Publication, member notifications and pinning are a separate, confirmed step.
- **One upload per record**, re-read after a minute, and report what you checked — never "migrated"
  without the check.
- **Say what you sampled.** "Copied 20 of 38, checked each" is honest; "migration done" after a
  sample is not.
