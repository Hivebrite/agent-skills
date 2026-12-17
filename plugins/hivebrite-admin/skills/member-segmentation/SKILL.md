---
name: member-segmentation
description: Find exactly the right set of members in a Hivebrite community and count them correctly — using the member search filters for precise server-side filtering, then acting on the segment in bulk. Use when the user asks how many members, users, or activated accounts they have, wants to find members matching criteria, asks for a segment or list of people who did or did not do something, wants to filter by profile field, join date, last login or cluster, or wants to bulk-update a set of members.
metadata:
  category: Communicate
---

# Finding and counting members

**Group admins:** call `get-me` before the first read; when it answers `admin_type: "group"`, the
member directory and member search are for the community's admins. A group admin can list the
members of their own groups with `list-group-members` (with the group right to add members) and
counts them as "in your groups"; a community-wide count comes from a community admin. When
`list-users` is refused, `search-users` and `find-user` are refused too: don't try them, say the
count is for a community admin and carry on. Never retry a refused call or reach the same data
through another tool.

Almost every admin task starts with "which members…". Getting the segment right is what makes the
answer useful, and **a miscounted member total is the error to avoid above all**, because a wrong
number still looks plausible.

Answer in product names: members (`user` in the tools), clusters (`sub_network`), groups (`topic`),
custom fields (`customizable_attributes`), email campaigns (`emailing`).

Read [references/advanced-search.md](references/advanced-search.md) for the full search grammar.
This skill is the workflow around it.

**When the segment feeds a plan** (a win-back, an onboarding push, a renewal drive), start with the
outcome: ask "Which group of members matters for the goal we set?", and make the segment's size the
outcome number. Record today's count, and keep the exact query so the same count can be run again
after the action (`hivebrite-getting-started`, "Outcome first, then proof"). A one-off count or
lookup skips this.

## Two search tools: prefer `search-users` for conditions

- **`search-users`** takes a structured query: `{logical_operator: "and" | "or", conditions: [...]}`,
  each condition `{field, operator, value}` or a nested group of the same shape. **Build it from
  this community's own filters, never from memory:** `list-user-search-filters` gives each filter's
  `identifier` (the `field`), its operators and the value shape each expects, and either the
  accepted values inline or a `values_source` to read with `list-user-search-filter-values` (use
  `keyword` to find one value by name). The filters differ per community: enabled features,
  custom fields and labels.
  - Its field names are not `list-users`' names: a custom field is `custom_attributes.<type>.<name>`
    here (a select takes `is_equal` with a plain string), where `list-users` takes
    `customizable_attributes.<type>.<name>` with `is_one_of` and a list. Never copy a condition from
    one tool to the other.
  - An unknown field, operator or value shape is **refused** (`invalid_query`, naming the
    condition), never silently dropped, so a `search-users` count can be trusted.
  - Account state is a filter too: enabled accounts are `blocked` `is_false`, activated ones
    `confirmed` `is_true`.
  - Page with `page_size` (up to 100) and `after` set to `pagination.end_cursor`;
    `pagination.total` is the full count, so `page_size: 1` answers "how many" (each row is a full
    profile with signed photo links, about 5 KB).
  - Filters that share a group (the same event registration, education, membership) apply to the
    same record only when they sit side by side in one nested group.
  - A user list's members: `{field: "user_list_ids", operator: "is_one_of", value: [list id]}`.
- **`list-users`** with `advanced_search_query` (the grammar below and in
  [references/advanced-search.md](references/advanced-search.md)) still works and is cheap, but it
  ignores conditions it does not understand. Use it for the simple filters the rules below
  cover; use `search-users` for anything on custom fields, and whenever a wrong count would matter.

The same query feeds a dynamic user list (`create-user-list` with `list_type: "dynamic"`), so a
segment built here can be saved and reused for an email campaign (see `comms-and-campaigns`).

## Rule 1 — Count activated members correctly

The length of a member list is not the member count, and the gap can be large: a community can
hold about 31,000 member records of which about 6,000 are activated.

**The correct method:** call `list-users` with an `advanced_search_query` filtering `confirmed_at`
with the `is_not_empty` operator, and read **`pagination.total`** from the response. That total *is*
the back-office "activated users" figure.

Two pitfalls inside that:

- **Do not use the `active` / `is_active` boolean for activation.** It is the admin's
  enable/disable flag, not account activation. They are unrelated numbers. Keep "active / inactive"
  for that account status, and describe behaviour as **engaged / dormant**.
- **Do not report the unfiltered total as "activated".** Unfiltered gives you every member record
  ever created, including people who never confirmed.

| The question | The filter | Read |
|---|---|---|
| How many members do we have (records)? | none | `pagination.total` |
| How many **activated** members? | `confirmed_at` `is_not_empty` | `pagination.total` |
| How many joined in the last 30 days? | `created_at` `is_in_last_n_days` = 30 | `pagination.total` |
| How many logged in recently? | `visited_since` (top-level param, alone) or `last_seen_at` `is_in_last_n_days` inside a query | `pagination.total` |

**Always read the total from pagination — never count rows.** Set `per_page: 1` when all you need
is the number. That is a one-call, near-zero-token answer to a question that could otherwise cost
tens of thousands of tokens and still be wrong.

For a trend ("sign-ups by quarter", "sign-ups by cluster"), run the same filtered count once per
window or per cluster and compare the totals: one small call each. Where a trend cannot be built
from filtered totals, say so plainly; never substitute a paginated list, which is the path that
produces a wrong number.

## Rule 2 — Filter on the server, not in your head

`list-users` accepts `advanced_search_query`: a JSON condition structure, sent as **plain JSON,
not URL-encoded** (the tool's own description says URL-encoded; an encoded query is refused). It is
precise and not guessable, so read the reference before composing one.

The shape, in brief:

```json
{"conditions": [
  {"field": "confirmed_at", "operator": "is_not_empty"},
  {"field": "created_at", "operator": "is_in_last_n_days", "value": 30}
]}
```

**Top-level conditions are always ANDed.** To get OR, wrap them in a group:

```json
{"conditions": [
  {"logical_operator": "OR", "conditions": [
    {"field": "current_job.position", "operator": "contains", "value": "Director"},
    {"field": "current_job.position", "operator": "contains", "value": "VP"}
  ]}
]}
```

Do **not** put an `operator` at the root: it is ignored without an error, so a query meant to OR
will AND and return far too few people. That is why you check the count against a simpler query
when a result surprises you.

Simple top-level parameters cover common cases without the grammar: `visited_since` (signed in
since), `confirmed_since`, `updated_since`, `sub_network_ids` (clusters), `user_ids`,
`has_mobile_devices`.

**Never mix the two.** When `advanced_search_query` is set, every one of those parameters (and
`order`) is dropped without an error, so a cluster passed beside a query returns the whole
community (a three-member cluster passed beside an activation query returns every activated
member). Put every filter inside the query: a cluster is a `sub_network_ids` condition, "signed in
since" a `last_seen_at` condition. The grammar also covers yes/no fields (`is_true` / `is_false`),
lists such as clusters, roles, events and list-type custom fields (`is_one_of`, `is_none_of`), and
an event reply (`network_event_response`) — see the reference. For custom fields, prefer
`search-users`; in this grammar they take three parts, `customizable_attributes.<type>.<name>`, and
any other form is dropped without an error (Rule 4).

## Rule 3 — Two sorting pitfalls

- **`order` is inverse to the usual convention.** The bare field name sorts **descending**
  (`order: "created_at"` = newest first); the `-` prefix sorts **ascending**
  (`order: "-created_at"` = oldest first). This is backwards from almost every other API, so state
  which direction you intended when you report a "top" or "first" list.
- **`per_page` is 25 at most**, with or without `full_profile`; a larger page is refused. Use
  `full_profile: true` only when you genuinely need full profiles; the compact form is much cheaper
  and usually enough.

## Rule 4 — What the filters do not cover

**Custom fields: use `search-users`.** Through `list-users`, a
`customizable_attributes.<name>` condition (number, list and yes/no fields; `is_equal`,
`is_between`, `is_one_of`, `is_empty`, `is_not_empty`) can return the **whole network**, even for a
value only one member holds. The condition is dropped without an error, the opposite of an unknown
field (which returns 0). So before trusting a custom-field segment, run two `per_page: 1` checks:
the same field with `is_empty` and with `is_not_empty`. If either total equals the unfiltered
total, the filter was ignored: say this field is not filtered through the tools on this community,
do not report the number, and run the segment with `search-users` instead (its custom-field filters
are listed by `list-user-search-filters`), or offer the back-office member export. If you stay on
`list-users`, write the condition in three parts, `customizable_attributes.<type>.<name>` (the
field's `type` and generated `name` both come from `list-user-data-fields`): that is the form it
reads. Run the same two checks before reporting the number.

**Where members live.** No location field is documented in the grammar, and `live_location.country`
returns 0 for a country members do live in. "How many live in Germany" is not answered by a
`list-users` filter: check `list-user-search-filters` for a location filter before saying so. `educations.degree` does filter.

**Free-text custom fields.** The tools do not filter or aggregate on open-text fields. So "group
members by the organization name they typed" means fetching profiles and processing them locally,
which takes many calls.

When a request needs that, say so **before** starting, give the likely cost, and offer a narrower
scope: a single cluster, recent joiners only, or a sample to validate the approach first. This comes
up often on communities that keep important data in open-text fields.

## Common segments

**"Member type" can mean three different things.** Before filtering on it, find which one the
community uses: a custom select field (`list-user-data-fields`), a paid membership plan
(`list-membership-types`, the members' memberships in `membership-growth`) or a member role (`list-roles`).
If more than one fits, ask the admin which they mean rather than spending calls on each. Filter a
custom field with `search-users`, or with its three-part name in `list-users` (Rule 4); check the
total against the unfiltered one before reporting it.

Compose these rather than reaching for a broad list:

| Segment | Approach |
|---|---|
| Activated members | `confirmed_at` `is_not_empty` |
| Never activated | `confirmed_at` `is_empty` — a real, actionable onboarding segment |
| Dormant (lapsed) | `confirmed_at` `is_not_empty` + `last_seen_at` `is_before_date` the date the admin picks (in one query — `visited_since` would be dropped beside it) |
| New joiners this week | `created_at` `is_in_last_n_days` = 7 |
| Never engaged (never signed in since joining) | `confirmed_at` `is_not_empty` + `last_seen_at` `is_empty` — keep apart from the lapsed: they need onboarding, not a win-back. Imported members can have no last visit recorded and still sign in (some have hundreds of sign-ins): check `sign_in_count` with `get-user` on the people you will contact |
| A cluster or class year | `sub_network_ids` |
| By seniority | `current_job.position` `contains`, ORed in a group |
| Birthdays this month | `birthday` with a date operator |

**Registered on an event** is answered in one call: a `network_event_ids` condition with
`is_one_of` (or `is_none_of` for "did not register"), combined with any other condition. **On its
own it also counts people who cancelled** (an event with two live registrations and one
cancellation counts three). Add `network_event_response` `is_equal` `attend` to keep
only the members still coming, or `cancel` for those who cancelled. That reply field covers RSVP
events; for ticketed events the condition is `network_event_participation_status`.

**Find the event ids cheaply first.** For "events in the last 3 months", call `list-events` with
`status: finished`, `starts_after` the window start, `sort_by: start_date`, `sort_order: desc` and a
small `limit` (5): each event row is large and cannot be trimmed, so keep only the ids and names.

**Actually attended (checked in) is not in the grammar** for RSVP events. Read it per event from
`list-event-rsvps-by-event` with `check_in_status: attended` (or `list-event-attendees-by-event`
with `check_in_status: show` for ticketed events), `limit` 25, reading `pagination.total`: one call
per event. So "who registered" is one call for any number of events; "who showed up" is one call
per event. Say which one you answered. For other
"did or did not do X" segments — posted, donated — the member list alone is not enough. Pull the
activity from the relevant module (`list-donation-orders`, `list-posts`) and intersect with the
member segment locally. Keep both sides bounded and say what window you used.

## Acting on a segment

Once the segment is right:

- **Bulk updates** — `bulk-update-users`, up to about 500 members per call. Each item needs `id`
  plus the fields to change. **It is transactional: if one item fails, the entire batch is rolled
  back.**
  So validate the data first, and on failure report that *nothing* was applied rather than leaving
  the admin unsure how far it got. **Dry-run first:** match every row to an existing member, list the
  rows that could not be matched and those that already hold the target value, show old → new
  values, save the current values (id plus each field to change) to a local CSV or JSON backup and
  say where it is, and get a yes on the list before writing. The update is final: only another
  update reverses it (see `hivebrite-getting-started`, Step 3 rule 1).
  You can match on `external_id` or `previous_id` instead of the internal id by setting `key` at
  the root — essential when working from an external system's export.
- **Email campaigns** (`emailing`) — the segment becomes a user list (`create-user-list` with its
  first `user_ids`, a dynamic list from the same `query`, or an existing list), and the campaign is
  sent to it. See the `comms-and-campaigns` skill for the workflow.
- **Group placement** — `add-group-members` (Admin MCP, because it places other members), one
  call per group with up to 1,000 `user_ids`; `bulk-update-group-members` above that. The group's
  welcome email goes out unless you send `send_confirmation_email: false`: ask the admin. Confirm
  the members, group and count first (see `group-management`).
- **Personal outreach** — hand off to `member-recognition`.

## Reporting a segment

- **Give the number and how you got it.** "6,087 activated members (`confirmed_at is_not_empty`,
  from `pagination.total`)" is verifiable. "About 6,000 members" is not.
- **Distinguish records from people.** "31,045 member records, of which 6,087 activated" is the
  honest framing of a database that looks much bigger than the community.
- **Never present a page as a total.** If you show 25 people out of 400, say so in the same
  sentence.
- **Sanity-check surprises.** If a count is wildly off what the admin expected, re-run with a
  simpler query before reporting. An OR group read as AND (an `operator` at the root) is the usual
  cause.
- **Close a plan on the segment that moved.** At the check-in, run the saved query again and lead
  with how many members left (or joined) the segment against the starting count: "412 dormant
  members on 1 March, 351 today: 61 came back", tagged with its area (usually *Member value* or
  *Organization outcome*) and the next check-in date. Emails sent or posts made along the way are
  supporting signals, not the result.
