---
name: careers-and-opportunities
description: Run the Hivebrite career and business surface — the opportunities board (jobs, volunteering, RFPs, team-member searches), member projects, and the organization directory. Audit expired or stale listings, reconcile free-text company names against the directory, and match opportunities to the right members. Use when the user asks about jobs, job postings, the job or opportunities board, volunteering roles, projects, companies, employers, or the career centre, or wants to sync a job feed or a company list into Hivebrite.
metadata:
  category: Engage and grow
---

# Careers, opportunities and organizations

Three related areas, each worth a regular audit: **Opportunities** (`business_opportunity` in the
tools: jobs, internships, volunteering…), **Projects** (`venture`) and the **Organizations**
directory (`company`, `organization`). They share one data-quality point: **free-text organization
names that are not linked to the directory.** Answer the admin in these product names.

**Before a board audit, a matching push or a careers review**, ask "Are members finding work and
connections through us?" The outcome numbers are **opportunities filled** and **member-to-member
hires**, never listings posted. The tools hold no applications and no "filled" status, so agree
the closest count: listings the poster confirms as filled (ask them in the nudge of Play 1), and
members whose new work experience (`list-experiences` with `filter[from]` in the period and
`filter[companies_company_id]`) is at an organization that posted on the board. Record today's
values (`hivebrite-getting-started`, "Outcome first, then proof"). A one-off listing edit or a
directory sync skips this.

Every create and update here is final from the assistant: a created listing, project or
organization stays until removed in the back office, and an update is reversed only by another
update. Confirm each write, and keep a backup of the current values before updating (see
`hivebrite-getting-started`, Step 3 rule 1).

## The opportunities board

`list-business-opportunities` — jobs, volunteering roles, RFPs, collaboration and team-member
requests. **Its only parameters are `page` and `per_page`**, so every filter is applied locally.
`per_page` is 25 at most (a larger page is refused). Stop at
`pagination.total_pages`: the page after the last one is refused, not returned empty.

Fields each row carries:

| Field | Notes |
|---|---|
| `kind` | The type, for example `"full_time_job"`, `"offer_internship"`, `"find_internship"`, `"short_term_project"`, `"voluntary_opportunity"`, `"find_a_team_member"`, `"find_contacts"`, `"call"`, `"find_mentorship"`, `"other"`. The tool takes any text, so for a new listing reuse a `kind` already on the board |
| `status` | e.g. `approved` |
| `draft` | Boolean — unpublished |
| `public` | Visible to non-members |
| `expires_at` | **The key field for auditing** |
| `renewed_at` | When it was last refreshed |
| `company_name` | **Free text** |
| `company_id` | **Often `null` — not linked to the directory** |
| `creator_id` / `creator_type` | Who posted it: a member (`creator_type: "user"`) or staff (`"admin"`) |
| `email` | The listing's contact address |
| Salary | `salary`, `daily_salary`, `monthly_salary`, `yearly_salary`, `currency` |
| Other | `contract_type`, `experience_type`, `remote`, `location`, `duration`, `apply_by`, `industry_ids`, `topic_ids` (groups), `external_provider`, `pinned_on_index_page`, `custom_attributes` (custom fields) |

## Play 1 — Expired listings still on the board

**The highest-value play here.** Opportunities with `expires_at` in the **past** keep
`status: "approved"`, so they are still listed.

An expired posting costs more than it seems: members apply and hear nothing, which erodes trust in
the board.

1. `list-business-opportunities`, bounded `per_page` (about 1 KB a listing, so 25 a page is fine).
   Rows are not sorted by expiry: read every page, and say how many listings there are.
2. Filter locally for `expires_at` earlier than today (from `server_time`), excluding `draft: true`.
   When none has expired, say so ("none of the N listings has expired; the next expiry is on …")
   and stop there.
3. Report: title, organization, who posted it, how long expired. Collect the distinct `creator_id`s
   first and look each person up once, not once per listing (often most listings come from a handful
   of members), with one `list-users` call filtered on `user_ids`. Titles can arrive HTML-escaped
   (`&amp;`); unescape them before showing them.
4. Recommend per listing: **close**, **renew** (if the role is still open — `renewed_at` shows whether
   anyone has been maintaining it), or **contact the poster**.

Because members post their own opportunities, the fix is usually a nudge to the creator rather than an
admin edit. Draft that message, and have it ask whether the role was filled and by a member: the
answers are the filled count for the outcome.

**If the admin does edit a listing** (`update-business-opportunity`), save the listing's current
values first, show old → new, and update after a yes:

- **Editing a draft listing publishes it.** Any update leaves `draft` at false, and `draft: true` sent
  afterwards is ignored, so an update cannot return a listing to draft. Edit a draft listing only
  when it is meant to go live.
- **Renew** by moving `expires_at` into the future and setting `renewed_at`.
- **Close** with `status: "rejected"` (the board shows `approved` listings); it is accepted, but
  check in the back office how your community then shows it. Expired listings stay listed
  otherwise.
- `create-business-opportunity` refuses a listing without `currency`, even with no salary
  ("required: missing properties"): send the community's currency. `kind` is required too. Passing
  `company_id` links the listing to the directory and fills `company_name` from it; send
  `company_id` **or** `company_name`, never both, or the listing is refused. A `company_name` equal
  to an organization's name is not linked to it: look the organization up (Play 2) and send its
  `company_id` to link the listing.

## Play 2 — Reconcile organization names against the directory

`company_name` is free text while `company_id` is frequently null. So the board says "Northwind
Consulting" as a string with no link to the organization record, and the same employer appears under
three spellings across three postings.

1. Collect the distinct `company_name` values from the board.
2. `list-organizations` with all of them in `name` (whole-name match, ignoring case, up to 100 values
   in one call), rather than reading the whole directory: five names are one call. For the names that did not match, try `search`
   on a distinctive part of the name to catch spelling and legal-suffix variants.
3. Match, and report: exact matches that could be linked, near-misses (spelling and legal-suffix
   variants), and names absent from the directory entirely.

This is the groundwork for a useful "browse by employer" experience, and it is easy to overlook.

**The same free-text point applies here:** the tools do not group by organization name, so this is
local work on a bounded set. Keep the set bounded.

## The organization directory

`list-organizations` has many filters. Beyond a `search` on the name: exact-match lists on `name`, `company_identifier`, `company_number`, `email`, `external_id`,
**`siret_nb`, `siren_nb`, `code_naf`** (French statutory identifiers) and `employee_count_range`;
`industry_ids` and `category_ids`; `jurisdiction`, `status` (`draft` / `checked`),
`activity_status` (`active` / `ceased`) and `do_not_contact`; and `updated_since`, `created_after`,
`created_before` for recent changes.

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
  organization also stays ceased, and check both in the answer. `bulk-create-or-update-organizations` keeps
  them when they are left out, so prefer it for updates. To sync
  many at once, `bulk-create-or-update-organizations` takes up to 500 per call (an item with an id
  updates, one without creates) and handles each item on its own: a failed item does not stop the
  others, so read the per-item errors.

The statutory fields (SIREN/SIRET/NAF) matter for European customers doing genuine company
reconciliation — they are the reliable join key where names are not.

**Useful audits:** organizations with `status: draft` (never checked), `activity_status: ceased`
still attached to current member experiences, duplicates by name or SIREN, and organizations with no
linked members at all.

## Projects (`venture` in the tools)

`list-ventures` manages what the back office calls **Projects**. An admin may say either word; answer
with "projects".

`list-ventures` filters: `parent` (`network` | `topic` | `all`, default `all`), `parent_id` (**required
only when `parent=topic`**, and it is the *group* id, not a project id), `user_id`.

Returns id, `company_name`, `business_stage`, `locations`, custom field values, team summary.
Each row carries nested collections, so send `excluded_fields` with `funding_rounds`, `team_members`,
`customizable_attributes` and `locations` unless the question is about one of them (keep that one),
and keep `per_page` low (25 at most).

`create-venture`, `create-venture-team-member`, `create-group-venture` handle the write side: show
the project (or the team member and role, or the group) and write after a yes.
`list-venture-team-members` reads the team.

**Team member status:** a new team member is `pending` until confirmed. To confirm one, send
`status: "accepted"` with `update-venture-team-member` (`approved` is refused with "Status is not
included in the list"). Show the member and the current and new status, and confirm first.

**Useful plays:** projects with no team members (an incomplete signup), projects whose team members
are all still `pending` (nobody confirmed), projects by `business_stage`
(who is fundraising, who has launched), and projects whose `company_name` is missing from the
organization directory — the same reconciliation as Play 2.

## Play 3 — Match opportunities to members

The reason the board exists. Cross an opportunity's requirements against member profiles:

1. Read the opportunity — `industry_ids`, `location`, `experience_type`, `contract_type`.
2. Segment members on profile signals (see `member-segmentation`): job title via
   `current_job.position`, cluster, location.
3. Report a shortlist with **the specific reason each person matches**, and draft a personal note.

A targeted note to eight plausible people outperforms a board announcement, and the assistant does
the matching that would take an admin hours. Record the shortlist, and at the check-in (the
listing's `apply_by` or a month on) ask the poster whether one of them was hired: that hire, not
the notes sent, is the result.

**Close an audit or a push on the outcome**: opportunities filled and member-to-member hires
against the starting values, tagged *Member value* (jobs, connections), with the next check-in
date. Listings posted, renewed or closed are supporting signals.

The admin sends the note themselves, from the community. `notify-user` sends Hivebrite's
invitation email only, with no text of your own, so it is not a way to deliver the note. For an
email campaign (`emailing`) to a list, see `comms-and-campaigns`.

## Play 4 — Sync a job feed into the board

The admin has an external feed (a careers site, a job board export) and wants its listings on the
board without duplicates.

1. **Read the board once** for the whole run: page `list-business-opportunities` to
   `pagination.total_pages` and keep, for each listing, its title, company and the feed's own
   reference (`external_provider_ref`, which every row carries). This is the only read.
2. **Match each feed item locally** on that reference, or on title plus company when there is none.
   Sort the feed into new, changed and unchanged.
3. **Dry run, then a yes.** Show the admin the counts and the first few new and changed items, with
   old → new values for the changed ones, and save the current values of every listing about to
   change to a local CSV or JSON file (say where). Creating and updating listings has no bulk tool,
   so each one is a call: say how many calls the run will make and agree a batch size (for example
   50 at a time) before writing.
4. **Write only what is new or changed.** `create-business-opportunity` for new items, with
   `external_provider_ref` set so the next run can match them, `kind`, `currency` and either
   `company_id` or `company_name`; `update-business-opportunity` for changed ones (remember it
   publishes a draft). Add each create's answer to your index instead of re-reading the board, and
   never rescan the board before each create.
5. Pace the writes under the rate limit (about 150 calls a minute per person). On "Too many
   requests", stop, wait about a minute, and continue; never retry in a loop.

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

## Rules

- **Members own their postings.** `creator_type: "user"` means an admin editing someone's listing is
  intervening in their content. Prefer nudging the creator; confirm before editing. Listings with
  `creator_type: "admin"` were posted by staff and can be edited after the usual confirmation.
- **No filters on the opportunities board.** All filtering is local, so bound the fetch.
- **Say "projects".** `venture` is the tools' word for the same thing.
- **`company_id: null` is the norm, not an error.** Report it as a data-quality opportunity, not a bug.
- **Expired ≠ closed.** An expired listing stays visible and keeps attracting applicants.
- **Small pages.** Company records are large; keep `page_size` on `list-organizations` small. Each
  row is already the full record: never follow a list with `get-organization` per row.
- **Read once, write from what you read.** In any sync, read the board or the directory once, match
  locally, then write. Never re-list between writes, and never read back what you just wrote: the
  create or update answer is the record.
