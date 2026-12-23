---
name: careers-and-opportunities
description: Run the Hivebrite career and business surface — the opportunities board (jobs, volunteering, RFPs, team-member searches), member projects, and the organization directory. Audit expired or stale listings and renew the ones still open, export the board, review the posting form, reconcile free-text company names against the directory, and match opportunities to the right members. Use when the user asks about jobs, job postings, the job or opportunities board, volunteering roles, projects, companies, employers, or the career centre, or wants to sync a job feed or a company list into Hivebrite.
metadata:
  category: Engage and grow
---

# Careers, opportunities and organizations

Three related areas, each worth a regular audit: **Opportunities** (`opportunity` in the tools:
jobs, internships, volunteering…), **Projects** and the **Organizations** directory
(`company`, `organization`). They share one data-quality point: **free-text organization names
that are not linked to the directory.** Answer the admin in these product names.

**Before a board audit, a matching push or a careers review**, ask "Are members finding work and
connections through us?" The outcome numbers are **opportunities filled** and **member-to-member
hires**, never listings posted. Each listing carries `applicants_count` (members who applied in the
community), a supporting signal; there is no "filled" status, so agree the closest count: listings
the poster confirms as filled (ask them in the nudge of Play 1), and members whose new work
experience (`list-experiences` with `filter[from]` in the period and `filter[companies_company_id]`)
is at an organization that posted on the board. Record today's values (`hivebrite-getting-started`,
"Outcome first, then proof"). A one-off listing edit or a directory sync skips this.

Every create here is final from the assistant: a created listing, project, organization or
opportunity custom field stays until removed in the back office, and an update is reversed only by
another update. Confirm each write, and keep a backup of the current values before updating (see
`hivebrite-getting-started`, Step 3 rule 1).

## The opportunities board

Every opportunity tool needs the admin's back-office right to manage opportunities, even to read,
and the Opportunities module on the community. An answer `forbidden_entitlement` means the module is
not part of this community's plan: say so, and point the admin to their Hivebrite contact rather
than to a permission. Ids are text (`"3936"`), and drafts are never returned.

| Tool | Use it for |
|---|---|
| `get-opportunity-report` | The board in one call: `active_count` (open listings) split by who posted them (`posted_by_admins_count`, `posted_by_users_count`, `posted_by_recruiters_count`, `posted_by_external_providers_count`), then `total_count`, `pending_count`, `expired_count`, `rejected_count`. `group_id` narrows to listings posted from one group. The status figures overlap (an expired listing that was never approved also counts as pending or rejected), so never add them up |
| `search-opportunities` | The back-office filters: `expiry` (`open` or `expired`), `status` (a list: `pending`, `approved`, `rejected`), `creator_type`, `search` (words in the title or company), `category_ids`, `industry_ids`, `group_ids`, `location`. Latest expiry first. Pages with `limit` (up to 100) and `offset`, which must be a multiple of `limit` and at most 9,900: narrow the filters beyond that. With `search` or `location`, a change made seconds ago may not show yet |
| `list-opportunities` | Walking the whole board, by ascending id: `status[]`, `category_ids[]`, `group_ids[]`, `organization_id`, `updated_after`. `page_size` up to 100; leave `after` out for the first page, then send `pagination.end_cursor` as `after` while `pagination.has_next_page` is true. A cursor only works with the filters it came with |
| `get-opportunity` | One listing, with `expand: custom_attributes` for its custom field answers |
| `list-opportunity-categories` | The categories (full-time job, internship, volunteering…), `enabled` or not, with the built-in fields each posting form shows (`native_fields`). A dozen at most |
| `get-opportunity-settings` | Whether the Opportunities tab is `published` in the member menu, `comments_enabled`, the public recruiter page, and whether a daily job-feed import is on (`multiposting_enabled`, `multiposting_url`) |

`pagination.total` on any of the lists is the count: use it, never the length of a page.

Fields each listing carries:

| Field | Notes |
|---|---|
| `category` | The category it is filed under (an id and name from `list-opportunity-categories`) |
| `status` | `pending` (waiting for approval), `approved` or `rejected` |
| `public` | Visible to visitors who are not signed in |
| `expires_at` | **The key field for auditing** |
| `published_at` / `renewed_at` | When it went live, and when it was last renewed |
| `company_name` | **Free text** |
| `organization_id` | **Often `null` — not linked to the directory** |
| `creator_type` / `user_id` | Who posted it: a member (`user`, then `user_id` names them), the community (`admin`), the public recruiter page (`external_recruiter`) or a job feed the community imports (`external_provider`) |
| `applicants_count` | Members who applied in the community; null for a feed listing, which collects no applications |
| `discarded_at` | Set when an admin hid the listing from members after a report |
| Applying | `application_method`: `application` (applications are emailed to `email`), `external_link` (to `apply_url`) or `none` |
| Salary | `salary` with `display`, `yearly`, `monthly`, `daily` and `currency` |
| Other | `contract_type`, `experience_type`, `remote`, `location`, `duration`, `starts_at`, `industries`, `group_ids` (groups it is shared in), `creator_group_id` (the group it was posted from), `pinned_on_index_page`, `pinned_to_feed` |

Editing a listing's content, closing it (rejecting it) or approving a pending one is done in the
back office, on the listing. The assistant finds them, renews expired ones and posts new ones.

## Start here — the board at a glance

One `get-opportunity-report` call sizes the board before any listing is read: how many listings
are open, who posts them (members, the community, recruiters, a job feed), and how many are
expired, pending or rejected. Add `get-opportunity-settings` when the question is "why is nobody
using the board": a board whose tab is not `published` is hidden from the member menu, and that is
the first thing to fix (in the back office). Then go to the play that matches the largest number:
expired listings (Play 1), pending ones waiting for approval (list them with `search-opportunities`
and `status: ["pending"]`, then approve them in the back office), or few member-posted listings
(Play 3).

## Play 1 — Expired listings still on the board

**The highest-value play here.** Opportunities with `expires_at` in the **past** keep
`status: "approved"`, so they are still listed.

An expired posting costs more than it seems: members apply and hear nothing, which erodes trust in
the board.

1. `get-opportunity-report` gives `expired_count`. When it is zero, say so and stop there.
2. `search-opportunities` with `expiry: "expired"` and `status: ["approved"]`, `limit` 25 to 50.
   Page with `offset` up to `pagination.total`, and say how many there are.
3. Report: title, organization, who posted it, how long expired, `applicants_count`. Collect the
   distinct `user_id`s first and look each person up once, not once per listing (often most
   listings come from a handful of members), with one `list-users` call filtered on `user_ids`.
   Titles can arrive HTML-escaped (`&amp;`); unescape them before showing them.
4. Recommend per listing: **renew** (the role is still open), **close** (in the back office), or
   **contact the poster**. A listing with applicants but no word from the poster is the one to
   chase first.

Because members post their own opportunities, the fix is usually a nudge to the creator rather than an
admin action. Draft that message, and have it ask whether the role was filled and by a member: the
answers are the filled count for the outcome.

**Renew the listings still open** with `renew-opportunity`, one call per listing, after a yes on
the exact list. Show each listing with its current `expires_at` and say what renewing does: the
expiry moves to today plus the community's listing lifespan, and the listing goes back to the top
of the board and the feed (`published_at` becomes now). That is final: keep the current
`expires_at` and `published_at` of each one in a local file first (say where), as the record of
what changed.

- Only an expired listing renews, and never one imported from a job feed (it keeps the feed's
  expiry): anything else answers `opportunity_not_renewable`. A renewal that already went through
  answers the same on a retry, so on any doubt read the listing with `get-opportunity` and check
  `expires_at` before trying again.
- Setting a different expiry date, without bringing the listing back to the top, is done in the
  back office.
- For a member's listing, renew after the poster confirms the role is still open.

## Play 2 — Reconcile organization names against the directory

`company_name` is free text while `organization_id` is frequently null. So the board says "Northwind
Consulting" as a string with no link to the organization record, and the same employer appears under
three spellings across three postings.

1. Collect the distinct `company_name` values of the listings whose `organization_id` is null
   (walk `list-opportunities` once, `page_size` 100).
2. `list-organizations` with all of them in `name` (whole-name match, ignoring case, up to 100
   values in one call), rather than reading the whole directory: five names are one call. For the
   names that did not match, try `search` on a distinctive part of the name to catch spelling and
   legal-suffix variants.
3. Match, and report: exact matches that could be linked, near-misses (spelling and legal-suffix
   variants), and names absent from the directory entirely.
4. Link from now on: a new listing sent with `organization_id` takes the organization's name (and
   its logo, unless one is sent). Relinking an existing listing is done in the back office, on the
   listing. Once listings are linked, `list-opportunities` with `organization_id` returns every
   listing of one organization in one call.

This is the groundwork for a useful "browse by employer" experience, and it is easy to overlook.

**The same free-text point applies here:** the tools do not group by organization name, so this is
local work on a bounded set. Keep the set bounded.

## The organization directory

`list-organizations` has many filters. Beyond a `search` on the name: exact-match lists on `name`,
`company_identifier`, `company_number`, `email`, `external_id`, **`siret_nb`, `siren_nb`,
`code_naf`** (French statutory identifiers) and `employee_count_range`; `industry_ids` and
`category_ids`; `jurisdiction`, `status` (`draft` / `checked`), `activity_status` (`active` /
`ceased`) and `do_not_contact`; and `updated_since`, `created_after`, `created_before` for recent
changes.

Practical notes:

- **Each item is the full organization**: addresses, identifiers, around forty fields that are often
  empty, and two image objects with several default links each, about 2–3 KB an organization.
  There is no option to leave fields out, so filter on `name` or `external_id` rather than reading
  the directory, and keep `page_size` small (10 to 25) when you only need names. The organization
  `id` comes back as text (`"1234"`).
- **Sort with `sort_by` and `sort_order`**, and page by passing the previous page's
  `pagination.end_cursor` as `after`.
- **Send SIRET, SIREN and NAF codes as text**, not numbers, in filters and writes alike.
- **Update by your own reference:** `update-organization` with `key` set to `external_id` (or
  `company_identifier`) addresses the organization without looking up its Hivebrite id; keep its
  current values before the update.
- **Always resend `status` and `activity_status` on `update-organization`.** An update that leaves
  `status` out sets it back to `draft`, which hides a checked organization from members. Send
  `status` and `activity_status` with their current values (or the new ones), so a ceased
  organization also stays ceased, and check both in the answer.
  `bulk-create-or-update-organizations` keeps them when they are left out, so prefer it for updates.
  To sync many at once, `bulk-create-or-update-organizations` takes up to 500 per call (an item with
  an id updates, one without creates) and handles each item on its own: a failed item does not stop
  the others, so read the per-item errors.

The statutory fields (SIREN/SIRET/NAF) matter for European customers doing genuine company
reconciliation — they are the reliable join key where names are not.

**Useful audits:** organizations with `status: draft` (never checked), `activity_status: ceased`
still attached to current member experiences, duplicates by name or SIREN, and organizations with no
linked members at all.

## Projects

The project tools (`list-projects`, `get-project`, `create-project`, `update-project`) manage what
the back office calls **Projects**; the older API word is `venture`, and an admin may say either.
Answer with "projects". Ids are text. They need the admin's back-office Projects right, or the
right to manage projects in the project's group.

`list-projects` filters: `parent_scope` (`any`, the default, `network` or `all_groups`),
`group_ids[]` (group ids from `list-groups`), `user_ids[]` (owners), `industry_ids[]`,
`business_stage` (`seed_startup`, `growing`, `established`, `unknown`), `updated_after` (exclusive;
a team change does not move it) and `keyword` (words in the name, tagline, pitch, product or help;
served by the search index, so a project written seconds ago may not show yet). Sort with `sort_by`
(`created_at`, `updated_at`, `company_name`) and `sort_order`. Pages with `limit` (up to 100) and
`offset`; `pagination.total` is the count. Custom field values come only with
`expand=custom_attributes`: leave it out unless the question needs them. An admin who manages
projects in some groups only gets `meta.scoped_by_permission: true`: that page is not the whole
community, so say so.

The team is read apart: `list-project-team-members` (project `id`) gives each member's `user_id`,
`role` and `status` (`pending`, `accepted`, `declined`). `list-venture-team-members` still lists
team members across projects, by `venture_id`.

**Writes.** Show the project, the team member or the change, and write after a yes:

- `create-project` needs `company_name`, `high_level_pitch`, `product`, `on_behalf_of_user_id` (the
  owner) and one entry in `locations`; send `group_id` for a group's project, which cannot move
  later. Members and the owner's followers are notified unless `suppress_notifications: true`: ask
  which the admin wants. The owner is not added to the team.
- `update-project` sends only what changes and notifies no one. `industry_ids`, `locations` and
  `funding_rounds` replace the stored lists, so read the project first, keep it as the backup, and
  send the full list back with the change; `user_id` hands the project to another member.
- `create-project-team-member` (project `id`, `user_id`, optional `role`) adds the member at once,
  `accepted`, and emails no one. With `send_invitation: true` they are invited instead, `pending`,
  and emailed: say so before the yes.
- `update-project-team-member` (project `id` and `team_member_id`) changes the `role` only; show
  the current and new role. The status cannot be set: an invited member accepts or declines on the
  community. To confirm a pending one, the admin removes them in the back office and adds them
  again with `create-project-team-member`.

Send an `Idempotency-Key` on every project write so a retry applies once.

**Useful plays:** projects with no team members (an incomplete signup), projects whose team members
are all still `pending` (nobody confirmed), projects by `business_stage` (who is fundraising, who
has launched), and projects whose `company_name` is missing from the organization directory — the
same reconciliation as Play 2.

**Export.** `create-project-export` (`{}` for the community's own projects, with a column per
custom field, or `group_id` for one group's) starts an Excel file in the background; poll
`get-project-export` until `status` is `completed`, then hand over `download_url` before
`expires_at`. Each call starts a new export, so send an `Idempotency-Key`. The project form (custom
fields, built-in fields, section titles) is in `custom-fields-and-data-model`.

## Play 3 — Match opportunities to members

The reason the board exists. Cross an opportunity's requirements against member profiles:

1. Read the opportunity — `industries`, `location`, `experience_type`, `contract_type`. Start with
   the open listings that have the fewest applicants (`search-opportunities` with `expiry: "open"`,
   then sort locally on `applicants_count`): those gain most from a personal note.
2. Segment members on profile signals (see `member-segmentation`): job title via
   `current_job.position`, cluster, location.
3. Report a shortlist with **the specific reason each person matches**, and draft a personal note.

A targeted note to eight plausible people outperforms a board announcement, and the assistant does
the matching that would take an admin hours. Record the shortlist and the listing's
`applicants_count`, and at the check-in (a month on, or the listing's `expires_at` if sooner) read
the listing again and ask the poster whether one of them was hired: that hire, not the notes sent,
is the result.

**Close an audit or a push on the outcome**: opportunities filled and member-to-member hires
against the starting values, tagged *Member value* (jobs, connections), with the next check-in
date. Listings posted, renewed or closed, and applications received, are supporting signals.

The admin sends the note themselves, from the community. `notify-user` sends Hivebrite's
invitation email only, with no text of your own, so it is not a way to deliver the note. For an
email campaign (`emailing`) to a list, see `comms-and-campaigns`.

## Play 4 — Sync a job feed into the board

The admin has an external feed (a careers site, a job board export) and wants its listings on the
board without duplicates.

1. **Check the community's own feed import first.** `get-opportunity-settings`: when
   `multiposting_enabled` is true, the community already imports a job feed every day from
   `multiposting_url`, and those listings arrive with `creator_type: "external_provider"`. If the
   admin's feed is that one, nothing needs posting by hand; say so and stop.
2. **Read the board once** for the whole run: walk `list-opportunities` (`page_size` 100) and keep,
   for each listing, its title, `company_name`, `organization_id` and category. This is the only
   read.
3. **Match each feed item locally** on title plus company (and, when the community keeps a feed
   reference field, on that: see below). Sort the feed into new, changed and unchanged.
4. **Dry run, then a yes.** Show the admin the counts and the first few new items, and agree two
   choices: the category of each kind of item (`list-opportunity-categories`, enabled ones only),
   and whether members are told about each new job. A new listing is published at once, approved
   and visible, and sends members its usual notifications, push messages and emails; for an import,
   `suppress_notifications: true` posts quietly. Posting has no bulk tool, so each listing is a
   call: say how many calls the run will make and agree a batch size (for example 50 at a time)
   before writing.
5. **Post only what is new.** `create-opportunity` with `title`, `content` (HTML), `category_id`,
   and `organization_id` (from Play 2; it names the company and wins over `company_name`) or
   `company_name`. For a job that is applied for on the feed's site, `application_method:
   "external_link"` with `apply_url`. A salary amount needs `salary.currency`; with no amount, leave
   `salary` out. `expires_at` defaults to the community's listing lifespan. Send an
   `Idempotency-Key` built from the feed's own reference (for example `feed-` and the item's id), so
   a retried call never posts the same job twice. Add each create's answer to your index instead of
   re-reading the board, and never rescan the board before each create.
6. **Changed items**: editing a listing is done in the back office. List each changed item with old
   → new values for the admin to apply there, or, when the only change is that a still-open job has
   expired on the board, renew it (Play 1).
7. Pace the writes under the rate limit (about 150 calls a minute per person). On "Too many
   requests", stop, wait about a minute, and continue; never retry in a loop.

**A feed reference field makes the next run exact.** Title plus company matches most items, but a
renamed job slips through. With the admin's yes, create one custom field for it (Play 7) with
`type: "text"`, `visibility: "admin_only"` (members neither see nor fill it) and a `max_length`
long enough for the feed's ids, then answer it on each create in `custom_attributes`, and read it
back with `expand: custom_attributes`. It is added to every enabled category's posting form and
stays there, so agree it once, before the first run.

## Play 5 — Sync the organization directory in bulk

The admin has a list of organizations (a portfolio, partners, employers) with their own reference for
each, and wants the directory to match.

1. **Look up what exists by your reference, not by reading the directory.** `list-organizations`
   with up to 100 values in `external_id` per call returns the existing records and their Hivebrite
   `id`. One value can match more than one organization: report those for the admin to resolve.
2. **Dry run, then a yes.** Show how many will be created and updated, old → new values on the
   updates, and save the current values of the organizations about to change to a local file (say
   where). New organizations stay until removed in the back office.
3. **Write in bulk.** `bulk-create-or-update-organizations` takes up to 500 items a call: an item
   with an `id` updates that organization, an item without one creates it. Set `external_id` on every
   new item so the next sync matches it. New organizations are created as drafts (`status: draft`)
   until set to `checked`.
4. **Read the answer.** It reports `created_count`, `updated_count` and `failed_count`, with the
   errors by position: each item stands on its own, so resend only the failed ones. Do not call
   `get-organization` per record to check the result, and do not loop `create-organization` or
   `update-organization` where the bulk tool fits.

## Play 6 — Export the board to a spreadsheet

For a board review with colleagues, a partner report or an archive, `create-opportunity-export`
prepares an XLSX file, one row per listing with its built-in fields and custom fields.

1. Agree the scope: `{}` for every listing of the enabled categories, `group_id` for the listings
   shared in one group, and `filters` named as on `search-opportunities` (`expiry`, `status`,
   `creator_type`, `category_ids`…). Drafts are never exported.
2. Say what happens, then start it after a yes: the file is built in the background, and the admin
   receives an email when it is ready, unless `suppress_notifications: true` (then only the
   assistant checks). Send an `Idempotency-Key`: each call starts a new export.
3. Check it with `get-opportunity-export` until `status` is `completed` (or `failed`, with
   `failure_reason`), then give the admin `download_url`. The link expires at `expires_at`: read the
   export again for a fresh one.
4. `list-opportunity-exports` finds an export started earlier (every admin who manages
   opportunities sees them all); `cancel-opportunity-export` stops one that is still pending or
   processing, if the scope was wrong.

## Play 7 — Review the posting form (categories and custom fields)

What members fill in when they post decides how searchable the board is, and how much effort a
posting takes.

1. `list-opportunity-categories`: which categories are `enabled`, and which built-in fields each
   form shows (`native_fields`). For each enabled category, `list-opportunities` with
   `category_ids[]` and `page_size: 1` gives its listing count in `pagination.total`.
2. `list-opportunity-custom-attributes`: the custom fields added to the form, each with `type`,
   `required`, `visibility` (`everybody` or `admin_only`) and the `categories` whose form shows it.
3. Report the exceptions, each with a decision: enabled categories with no listings (disable or
   promote, in the back office), required custom fields that ask a lot of a member posting a job,
   and categories whose form lacks a field the others have.

**Add a custom field** with `create-opportunity-custom-attribute`, after a yes on the exact field:
`label` (unique among opportunity fields, ignoring case) and `type` (`text`, `number`, `date`,
`boolean`, `select` or `double_select`), which cannot change later. A `text` field needs
`max_length`; a `select` needs `options` as `[{label}]`, and a `double_select` needs options that
each carry `children` (a list of labels), with `child_label` naming the second level. Optional:
`required`, `multi`, `placeholder`, `help_text`, `visibility`. Send an `Idempotency-Key`: a plain
retry of a create that went through is refused as a duplicate label. Nobody is notified. The field
is added at once to every **enabled** category's form; changing or removing it later is done in the
back office.

- `add-opportunity-custom-attribute-category` adds an existing field to a category that was disabled
  when the field was created (or enabled since), with the field's own `id` and the `category_id`.
  Adding it to a form that already shows it changes nothing, so a retry is safe.
- **Two ids per field.** `get-opportunity-custom-attribute` and
  `add-opportunity-custom-attribute-category` take the field's own `id`. An answer on a listing
  (`custom_attributes` on `create-opportunity`) takes `categories[].custom_attribute_id` for the
  listing's category, with `value_text`, `value_number`, `value_date`, `value_boolean`,
  `value_choices` (option labels) or `value_double_select`. A required field of the category must be
  answered on create.

## Rules

- **Members own their postings.** `creator_type: "user"` means an admin acting on someone's listing
  is intervening in their content. Prefer nudging the creator; confirm before renewing. Listings
  with `creator_type: "admin"` were posted by the community and can be renewed after the usual
  confirmation.
- **Filter on the server.** `search-opportunities` for expiry, status, poster type and words;
  `list-opportunities` for a full walk or the changes since a date (`updated_after`). Never read
  the whole board to count: `get-opportunity-report` and `pagination.total` give the numbers.
- **Say "projects".** `venture` is the older API word for the same thing.
- **`organization_id: null` is the norm, not an error.** Report it as a data-quality opportunity,
  not a bug.
- **Expired ≠ closed.** An expired listing stays visible and keeps attracting applicants.
- **Small pages.** Company records are large; keep `page_size` on `list-organizations` small. Each
  row is already the full record: never follow a list with `get-organization` per row.
- **Read once, write from what you read.** In any sync, read the board or the directory once, match
  locally, then write. Never re-list between writes, and never read back what you just wrote: the
  create or update answer is the record.
