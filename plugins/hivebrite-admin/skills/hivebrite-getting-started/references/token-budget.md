# Token budget and response sizing

Hivebrite list tools return **complete records**; only a few (`list-ventures` (projects),
`get-customizable-page`, `list-emailing-campaigns` for email campaigns) take `excluded_fields` to drop heavy fields;
`list-groups` returns the whole group with no way to drop a field, so keep its `limit` low. A
single careless call can return a large payload, and there are two separate costs:

1. **The admin pays for the tokens.** Early testing showed six-figure token usage for tasks that
   sounded simple.
2. **An oversized single response breaks the session.** There is a per-tool-result ceiling
   (roughly 25,000 tokens). Cross it and the task fails mid-flight — and every response stays in
   context on every later turn, so a big early call keeps costing for the rest of the conversation.

## The six habits

### 1. Always set the page size explicitly

Never rely on the default. Start at 10–25, and at 3–5 on the image-heavy lists (`list-groups`,
`list-events`, `list-donation-campaigns`; never more than 10). Tools page in one of three ways:

- `page` and `per_page`: most admin tools. `per_page` is capped at **25**, and a larger value is
  refused, not trimmed.
- `limit` and `offset`: the newer admin tools (groups, events and their registrations, news, forum,
  media, organizations, comments, reactions, polls, user lists, journeys, mentoring programs and
  their mentors, mentees and matches, opportunity categories and custom fields, membership types and
  the other membership settings lists) and most User MCP lists, usually up to 100.
- `page_size` and an `after` cursor: `list-audit-logs`, `search-users`, `list-group-members`,
  `list-group-prospects`, `list-memberships` and `list-opportunities` (up to 100), and on the User MCP `search-members`, `list-comments`,
  `list-notifications`, `list-schools`, `list-fields-of-study` and `list-education-degrees`. Pass the previous page's `end_cursor` as `after`.

Where `excluded_fields` exists, use it: it cuts more than a smaller page does.

**Two tools take no page size at all**, so plan around them:

- `list-field-of-studies` returns every field of study in one answer (thousands of entries), more
  than a session accepts. Do not call it: pass a field of study by name (`field_of_study_name` on
  `create-user-education` and `bulk-create-user-educations`).
- `list-engagement-rankings` returns the whole ranking in one answer. With `scope: Network`, always
  pass `start_date` and `end_date`: the all-time ranking lists every ranked member. With
  `scope: Topic` (no window allowed) it lists every member of every group: avoid it.

### 2. Ask for a count, not a list

**Never derive a count by paging.** It spends the budget and the number is usually wrong.

For **member counts**, the cheapest correct method is one call: `list-users` with the right filter,
`per_page: 1`, and read **`pagination.total`**. Negligible tokens, exact number. Most list tools expose
the same `pagination.total`, so this works for group memberships, members' memberships
(`list-memberships` with `page_size: 1`) and event attendees too.

For **trends**, run the same filtered count over each window and compare the totals.

**The canonical failure:** a network with ~31,000 created users and ~6,000 activated ones was reported
wrongly because the length of a user list was treated as the activated-member count. On another network the gap was
14,983 records against 5,245 activated members. If a number will drive a decision, say
where it came from.

### 3. Filter server-side, always

Use the filters the tool offers — `updated_since`, `event_id`, `status`, `scope`, date windows —
before you fetch. Fetching broadly and filtering afterwards is the most expensive pattern.

Note the one thing that is not filtered server-side: filtering or aggregating on free-text custom
fields. If a task needs that (grouping members by a typed organization name, say), it means walking
profiles. Warn the admin about the cost before starting, and propose a narrower scope.

### 4. Stop and report instead of paging forever

> "Showing the first 50 of about 3,200 — want me to narrow this to a group or a date range?"

That is a better answer than forty silent pagination calls. Two or three pages is reasonable. **Past about 10 pages of one list, stop**: narrow the question
(a filter, a group, a date window) or say that a full export belongs in the back office. Never ask
for a page past `pagination.total_pages`: it is refused, not answered empty.

Each connector also allows **about 150 calls a minute per person**. Past that, calls are refused
with "Too many requests" until the minute rolls over. Stop the loop, wait about a minute, then
continue more slowly (about 2 calls a second at most). Never retry straight away or in a loop: every
refused retry counts against the same budget. A loop of single calls hits this long before a bulk
tool would.

### 5. Don't call twice for the same record

- **No `get-*` after a list.** The list rows already carry most fields: `list-users`,
  `list-organizations` and the like return the full record. Call `get-*` only for a field the list
  does not return. Per-member list calls (`list-memberships` with one `user_id`, then
  the next) are the same mistake: page the network-wide list once and match on ids.
- **No read-back after a write.** A create or update answers with the record as saved. Re-read only
  when a field you need is missing from that answer, such as a file still being scanned.
- **Drop the heavy fields.** Leave `full_profile` off `list-users` unless the question needs custom
  fields. On `get-customizable-page`, send `excluded_fields: ["content", "short_description"]` unless
  the question is about the page body.

### 6. Summarize, don't echo

Never dump raw tool output into the reply. Pull out the fields the admin asked for and present
them as a short table. A ranked list of ten members needs a name, a score, and maybe one more
column — not the full member record.

## Planning a multi-step task

Before a workflow that touches many records, count the calls out loud in your head:

- **Bounded and small** (a dozen calls with small pages) → proceed.
- **One call per member across hundreds of members** → stop. Say what it would cost and propose a
  sample, a tighter filter, or a filtered `pagination.total` instead.
- **Unknown size** → get the count first, then decide with the admin.

Prefer the `bulk-*` tools for multi-record writes; where none exists (`update-news-post`,
`update-group`, `create-membership`, `cancel-membership`, `create-opportunity`,
`renew-opportunity`), say the loop is expensive and agree a batch size with the admin
before starting. One bulk call beats fifty single ones on both
cost and reliability. They come in three kinds:

- **All-or-nothing** (one failure rolls back the batch): `bulk-create-users` and
  `bulk-update-users` (about 500 per call), `bulk-create-user-experiences` and
  `bulk-create-user-educations` (one member's list).
- **Each item on its own** (the answer lists which items failed; resend only those):
  `bulk-create-event-rsvps`, `bulk-create-forum-discussions` and
  `bulk-create-or-update-organizations` (500 per call), `bulk-create-news-posts`,
  `bulk-create-media-files` and `bulk-create-media-folders` (100 per call),
  `bulk-create-mentoring-program-relationships` (500 per call) and
  `bulk-update-mentoring-program-emails` (one program's emails).
- **Background operations** (up to 10,000 ids, an `Idempotency-Key` required, applied over the
  next minutes): `bulk-update-group-members`, `bulk-update-group-prospects` and
  `bulk-update-user-list-users`. Below 1,000, `add-group-members`, `add-group-prospects` and
  `add-user-list-users` answer at once with the applied and skipped counts.

## Reporting cost honestly

If a request is genuinely expensive, say so before doing it and offer a cheaper shape. Admins pay per
token and usually prefer a narrower scope to an unexpected cost, so tell them first.
