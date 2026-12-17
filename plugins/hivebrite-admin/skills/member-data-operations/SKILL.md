---
name: member-data-operations
description: Move member data in and out of a Hivebrite community at scale — bulk-create and bulk-update members from a spreadsheet or CRM export, match on external ids, enrich profiles with work history and education, and clean up inconsistent data. Use when the user wants to import or onboard many members at once, sync from a CRM or another system, bulk-update profiles, fix data across many records, add experiences or educations in bulk, asks about external ids and deduplication, or wants to export all members.
metadata:
  category: Data and governance
---

# Bulk member data operations

**Group admins:** call `get-me` before the first read; when it answers `admin_type: "group"`,
imports and bulk changes to members are for the community's admins. A group admin can add existing
members to their own groups (`add-group-members`, with the group right to add members); for the
rest, suggest asking a community admin. Never retry a refused call or reach the same data through
another tool.

This skill handles the repetitive, high-volume member work: imports, syncs and corrections across
hundreds of members (`user` in the tools) in a few calls. Two things make it safe: **the member bulk
tools are transactional**, and you validate before you write. Answer the admin in product names
(members, clusters, custom fields, organizations), not the tools' technical ones.

**Every write is final.** There is no delete from the assistant, by design: created members stay
until removed in the back office, and an update is reversed only by another update. So confirm each
write with the admin first, and keep a backup before any update (see `hivebrite-getting-started`,
Step 3 rule 1).

## The two bulk tools

**`bulk-create-users`** — root `users`, an array. Up to **~500 per call**.
Per-member required: **`email`** (unique in the network) and **`sub_network_ids`** (at least one).

**`bulk-update-users`** — root `users`, an array. Up to **~500 per call**.
Per-item required: **`id`**.

**Both are transactional: if any single record fails, the entire batch is rolled back.** So are
`bulk-create-user-experiences` and `bulk-create-user-educations` (one member's history per call).
These four are the only all-or-nothing bulk tools. The other six (news, Media center files and
folders, forum discussions, organizations, event RSVPs) handle each item on its own and report
which items failed — see the skill that owns each module.

That is the most important property in this skill, and it cuts both ways:

- **Good:** you never end up half-imported. There is no partial state to reconcile.
- **Report it precisely:** when a batch fails, **nothing was applied**. Say that explicitly: an
  admin who thinks 400 of 500 landed will plan the next step on the wrong basis.

So the workflow is always: **validate → small pilot batch → full run**.

## Matching on external identifiers

`bulk-update-users` accepts a root-level **`key`** of `external_id` or `previous_id`. When set, each
item puts the *external* value in its `id` field instead of the Hivebrite id.

This is the CRM-sync primitive, and it is what makes repeatable syncs possible without storing
Hivebrite ids on the other side. Two fields, two purposes:

- **`external_id`** — the identifier in the customer's external system (CRM, HR, student records)
- **`previous_id`** — the identifier from their *previous* community platform (migration lineage)

Set `external_id` on import even when nobody has asked for it. It is the difference between a
second sync being a one-call update and being a manual reconciliation exercise.

## Before any import: validate

Work through this before writing anything. Most failed imports fail on items 1–3.

0. **Will this data help us measure what matters?** An import is a one-off task, so there is no
   outcome question to settle, but check the file against the community's goals: name the
   columns behind them (graduation year, employer, membership plan, a consent field) and flag
   goal fields the file leaves empty or that have no field in the community yet
   (`custom-fields-and-data-model`). Mapping them now is what lets the community measure those
   goals later.

1. **Clusters** (`sub_network`). `list-sub-networks` — every new member needs at least one, and the
   ids must exist. Map the spreadsheet's class year / chapter / cohort column onto real ids and
   **show the admin the mapping** before running. A wrong cluster on 500 members takes a second
   500-row update to correct.
2. **Emails.** Unique within the network. Check for duplicates *inside* the input file, then against
   existing members: `list-users` with an `advanced_search_query` holding an OR group of `email`
   `is_equal` conditions checks up to 25 addresses per call (`per_page: 25`) and returns only the ones
   that already exist; `find-user` with `field: email` checks one. A duplicate anywhere fails the whole
   batch, and the error ("Email has already been taken") does not say which row.
3. **Roles.** `list-roles` if `role_id` is being set; otherwise the network default applies.
4. **Field names.** Use `list-user-data-fields` to confirm the real API names. Display names and API
   names differ — "Cluster" is `sub_network_ids` on the user tools (the profile schema lists it as
   `sub_networks`), "Citizenship(s)" is `nationalities`. See the `custom-fields-and-data-model` skill.
5. **Custom fields.** Passed as `custom_attributes`: an array of `{name, value, type}` objects,
   using the attribute's `name` (not its display name: it can be an internal string with a
   random prefix) and its `type` as listed (for example `CustomizableAttribute::Number`).
   Get both from `list-customizable-attributes` with `customized_type: user`. **A select value is
   a list holding one of the field's `options`, spelled exactly** (`["Alumni"]`), even for a
   single-choice field. A plain string, or a value in the wrong case, is answered as a success and
   leaves the field empty. The same holds on educations and experiences. The write answers
   with the saved profile, so check the field's `value` in that answer on the pilot rows: this is the
   one write worth checking field by field.

**Send `advanced_search_query` as plain JSON**, not URL-encoded: an encoded query is refused.

**Matching on one identifier at a time with `find-user`.** Before looping it over a file, try two or
three rows to see which identifier (`email`, `external_id` or `previous_id`) the network actually
fills in. A wrong guess misses on every row and wastes the whole loop. For emails, prefer the
batched `list-users` check above to one `find-user` per row.

## Exporting members

**"Export all members" belongs in the back office.** Its member export produces the full
spreadsheet in one step. Walking `list-users` page by page for the whole network takes hundreds of
calls, runs into the rate limit, and can break the session long before it finishes. Use the MCP for
narrowed questions instead: a segment (see `member-segmentation`), a count (`pagination.total` with
`per_page: 1`), or a list short enough to stay within about 10 pages. Leave `full_profile` off
unless the question needs custom fields: it makes every row several times heavier.

## The invitation-email decision

The `notify_after_create: <email field>` setting on `bulk-create-users` controls whether new
members get an invitation, **and which email field it uses**: `primary_email`, `email`, `email2`, `email3`, or a fallback chain
(`email1then2`, `email1then2then3`, `email2then1`, `email3then2then1`, `email1and2`,
`email1and2and3`).

**Ask about this explicitly. Never guess.** Members imported without an invitation can be invited
later; an invitation sent to 500 people cannot be recalled. The fallback chains matter for alumni
data where personal addresses go stale — `email1then2` tries the primary and falls back to the
secondary.

If the admin wants to import quietly now and invite later, leave that setting out and say that
the invitation will need a separate step: `notify-user` sends the same invitation email to one
member later, with `recipient_type` picking the email field.

## Running the import

1. **Show a dry run and get an explicit yes**: total rows, the field mapping, cluster assignment, whether emails will be
   sent, 2–3 sample records rendered as they will be created, and the rows that will **not** go in
   as new members — emails that already belong to a member, and rows that could not be mapped. For a
   bulk update, the dry run shows each field's current and new value on sample rows, and lists the
   rows whose `id` or external key matched no member.
2. **Pilot with 5–10 records.** Confirm they landed correctly with `list-users`. This catches field
   mapping errors at a cost of ten records rather than five hundred.
3. **Then the full run**, in batches of about 50 even though the tool accepts ~500. Both bulk tools
   answer with the **full profile of every member written**, about 4,000 characters each, so a 500-row batch returns about 2 MB and can break the
   session. Do not read the profiles back: check the count instead (step 4). For several batches,
   report after each one.
4. **Verify** with a count: `list-users` filtered on what you just created, `per_page: 1`, reading
   `pagination.total`. Compare against the input row count and state both numbers. Then say how
   many imported rows carried each goal field from item 0, so the admin knows what they can now
   measure.

If a batch fails, report the error, state that **nothing in that batch was applied**, and fix the
data before retrying. Do not retry unchanged. A batch of one new email and one existing email is
refused and the new member is not created; an update batch with one unknown `external_id` is
refused and the valid row is not changed. The error names no row, so if the dry run missed the
cause, split the batch in halves to find it.

## Bulk updates

Same shape, and the same care. **Before any update, save the current values** (each member's id
plus every field about to change, read with `list-users`) to a local CSV or JSON file and tell the
admin where it is: it is what a reverse update is built from. Then show old → new values and wait
for a yes. For a single member, `update-user` also works by your own reference:
set `key` to `external_id` (or `previous_id`) and put that value in `id`. To look someone up by
email use `find-user` — `get-user` does not accept an email. Common jobs:

- **Backfill a field** across a segment — build the segment with `member-segmentation`, then update.
- **Correct imported data** — a wrong cluster, a mis-mapped field.
- **Set `external_id`** retroactively so future syncs can match.
- **Flag members** — `do_not_contact`, `is_active`, `deceased`.
- **Notification settings** — not through the bulk tools: `update-user-notification-settings`
  changes one member per call. Read one member with `get-user-notification-settings`, then send only
  the keys to change under `preferences` (for example `activity` › `event` › `email: false`); the
  answer is the saved settings, so no read-back. Never send a channel that reads `null`. Read
  `preferences`, not the older flat flags beside it, which do not follow the change. Keep the
  settings you read as the backup. For many
  members, say the cost first (one call each, about 150 a minute at most), agree batches with the
  admin, and pace them; for a whole community, the back office may be quicker.
- **Privacy config** — the `config` object (`private_profile`, `opt_out_of_directory`,
  `opt_out_of_messaging`, `share_*`).

**Two fields deserve a confirmation of their own**, because they change what the member experiences:

- **`is_active: false`** disables the account. This is *not* the same as deactivating a membership,
  and it is not account activation — see the activation note below.
- **`do_not_contact: true`** removes them from communications. Right for a genuine opt-out, wrong as
  a bulk tidy-up.

## Profile enrichment

`bulk-create-user-experiences` and `bulk-create-user-educations` add work history and education in
bulk — the shape of "enrich profiles from a LinkedIn export or an alumni records system".

Reference data to resolve first: `list-organizations`, `list-industries`, `list-job-functions`.
**Fields of study:** pass them by name with `field_of_study_name` on `create-user-education` and
`bulk-create-user-educations` rather than looking up ids. `list-field-of-studies` returns the whole
list in one answer (thousands of entries, with near-duplicates that differ only in case), too large
for a session. That list is shared by every Hivebrite community, so `create-field-of-study` adds an
entry every community sees: use it only for a field of study confirmed missing, with the admin's yes
on the exact name.

**Which id each tool takes.** The tools named "user-" take the **member's** id as `id`:
`create-user-education`, `create-user-experience`, `bulk-create-user-educations`,
`bulk-create-user-experiences`, `list-user-educations`, `list-user-experiences`. The others take the
**record's** own id: `update-education`, `update-experience`, `get-education`, `get-experience`.
A member id passed to `update-education` is read as an education id. Read the
record ids from `list-user-educations` or `list-user-experiences` first. The field names differ too:
the school is `school_name` on the "user-" tools and `school` on `update-education`. Prefer the
"user-" tools for adding: `create-education` also adds one, but takes the member as `user_id` inside
the education, the school as `school` and the field of study as free text (`field_of_study`). There
is no bulk update: correcting many records is one `update-education` or `update-experience` call
each.

**Note that experiences carry company as free text unless you link a company id.** If the admin
cares about a clean organization directory, resolve names against `list-organizations` before importing —
see `careers-and-opportunities`.

## Activation is a separate thing

`is_active` is the admin's enable/disable flag. **Account activation is `confirmed_at`.** They are
unrelated, and conflating them is how member counts go wrong.

Creating a member does not activate them. `activate-user` exists but has real prerequisites — an SSO
identifier, a valid `live_location`, and all required fields populated, or it returns `422`. See
`member-onboarding`. On a community that uses SSO, include `sso_identifier` and `live_location` in
the import (`create-user` and `bulk-create-users` take both): that is what makes `activate-user`
usable on those members later, without a second update.

## Rules

- **Transactional means all-or-nothing. Report it that way.**
- **Pilot first.** Ten records to validate the mapping is always worth it.
- **Never guess on emails.** The invitation setting on `bulk-create-users` is the
  highest-consequence parameter here.
- **Show the field mapping** before writing. Most import errors are mapping errors, and they are
  invisible afterwards.
- **Writes are final.** Deleting members is done in the back office; from the assistant,
  `is_active: false` (through `bulk-update-users`) disables accounts and leaves the records in
  place. Say so before the pilot, and use test rows you would be comfortable leaving disabled.
- **Back up before updating.** Save the current values to a local file and say where it is.
- **Set `external_id`.** It costs nothing now and saves the second sync.
- **Prefer bulk.** Fifty single `update-user` calls will be slower and may hit per-user rate limits.
  The same goes for work history: `bulk-create-user-experiences` and `bulk-create-user-educations`,
  not a `create-user-experience` per line.
- **No read-back.** A bulk write answers with what it saved; check a batch with one count, never a
  `get-user` per member.
- **On "Too many requests"**, stop, wait about a minute and continue more slowly (about 150 calls a
  minute per person at most). Never retry in a loop.
- **Full exports go to the back office.**
