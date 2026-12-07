# The advanced search grammar

`list-users` accepts an `advanced_search_query` parameter: a JSON condition structure in Hivebrite's
own format. It is not a database query and not a query language — it is a nested JSON envelope.
Field names are the tools' technical ones (`sub_network_ids` for clusters,
`customizable_attributes.<type>.<name>` for custom fields); answer the admin in the product names.

**On encoding:** the tool's description calls this a "URL-encoded JSON string", but it takes **plain
JSON**: the connector encodes it. Send the raw envelope; a URL-encoded query is refused, so never
pre-encode it.

## Shape

```
{"conditions": [ <item>, <item>, ... ]}
```

Each `<item>` is either a **leaf** or a **group**:

```json
// leaf
{"field": "confirmed_at", "operator": "is_not_empty"}
{"field": "created_at", "operator": "is_in_last_n_days", "value": 30}

// group
{"logical_operator": "OR", "conditions": [ <item>, <item> ]}
```

## Two rules that give a wrong answer without an error

**1. Top-level conditions are always ANDed.** There is no way to change that at the root.

**2. An `operator` at the root is ignored without an error.** So this looks like an OR
and behaves as an AND:

```json
// WRONG — the "operator" is ignored, these get ANDed
{"operator": "OR", "conditions": [
  {"field": "current_job.position", "operator": "contains", "value": "Director"},
  {"field": "current_job.position", "operator": "contains", "value": "VP"}
]}
```

Nobody is both a Director and a VP in the same field, so this returns nothing and looks like "we have
no senior members".

For example, with `per_page: 1` and reading `pagination.total`:

| Query | Total |
|---|---|
| Proper OR group over two first names | **18** |
| Same conditions with `operator` at the root | **0** |
| One branch alone | **1** |

So the malformed form returns **zero, with no error**: the conditions are applied and ANDed. It is indistinguishable from a genuine empty result unless you know to check.

The correct form wraps the alternatives in a group:

```json
// RIGHT
{"conditions": [
  {"logical_operator": "OR", "conditions": [
    {"field": "current_job.position", "operator": "contains", "value": "Director"},
    {"field": "current_job.position", "operator": "contains", "value": "VP"}
  ]}
]}
```

**Because there is no error, always sanity-check a surprisingly small result** by re-running one
branch of the OR on its own. If the single branch returns more people than the "OR", the group is
malformed.

## Operators by field type

**Text** — `is_equal`, `is_not_equal`, `contains`, `not_contains`, `is_empty`, `is_not_empty`

Known text fields: `firstname`, `lastname`, `primary_email`, `email`, `maidenname`,
`current_job.position`, `educations.degree`.

**Number** — `is_equal`, `is_not_equal`, `is_greater_than_or_equal`, `is_less_than_or_equal`,
`is_between` (value as `[min, max]`), `is_empty`, `is_not_empty`

Known number field: `id`.

**Date** — `is_in_last_n_days`, `is_in_next_n_days`, `is_before_date`, `is_after_date`, `is_between`

Known date fields: `created_at`, `last_seen_at`, `confirmed_at`, `birthday`,
`extended_updated_at`.

**Boolean** — `is_true`, `is_false`

Known boolean fields: `active` (the admin enable/disable flag, not activation), `deceased`,
`do_not_contact`, and "has a value" checks on `website`, `twitter`, `mobile_pro`, `mobile_perso`,
`external_id`, `sso_identifier`.

**Multiselect** — `is_one_of`, `is_all_of`, `is_none_of` (value as a list), `is_empty`, `is_not_empty`

Known multiselect fields: `sub_network_ids` (clusters), `role_ids`, `network_event_ids` (events the
member is registered on), `network_events_waitlisted_event_ids`, and list-type custom fields (see
below).

**Select** — `is_equal`, `is_not_equal`

Known select fields: `network_event_response` (`attend`, `maybe_attend`, `no_response`, `cancel`,
`all`, for RSVP events) and `network_event_participation_status` (for ticketed events).

**Custom fields take three parts: `customizable_attributes.<type>.<name>`.** `<name>` is the
field's generated `name` (`_1a2b3c4d__Member_type` style) and `<type>` is its kind, one of `text`, `select`, `double_select`, `decimal` (Number), `date` or `boolean`:
`list-user-data-fields` gives both (`name` and `type`), or read the `type` from
`list-customizable-attributes` (`CustomizableAttribute::Select` is `select`, `Number` is `decimal`).
For example `{"field": "customizable_attributes.select._1a2b3c4d__Member_type", "operator":
"is_one_of", "value": ["Alumni"]}`. Operators follow the kind: list fields `is_one_of` /
`is_none_of`, number fields `is_equal`, `is_between`, `is_greater_than_or_equal`, yes/no fields
`is_true` / `is_false`, and `is_empty` / `is_not_empty` on each.

**The tool's own description shows a two-part form (`customizable_attributes.<name>`): that form is
dropped without an error**, and so is the attribute id in place of the name. Unlike an unknown field,
which returns 0, a dropped custom-field condition returns **everyone**. So check every custom-field
count once: if its total equals the unfiltered total (or both `is_empty` and `is_not_empty` give the
unfiltered total), the condition was not applied: fix the field name before reporting anything.

**No location field.** `live_location.country` and `live_location.country_code` return 0 even
when members have a country set: they are unknown fields. Country of residence is not filtered by
this grammar. `educations.degree` `is_not_empty` does filter.

**The field list above is what the tool schema documents, not necessarily everything supported.**
Other profile and custom fields may work. If you need a field that is not listed, try it on a
`per_page: 1` count query first and check the total is plausible before building a workflow on it.

## Rule 3: the query replaces every other filter

`sub_network_ids` alone returns the cluster's members; the same parameter next to a `confirmed_at`
query returns every activated member of the network; the cluster as a condition inside the query
returns the cluster again. `visited_since` alone and a `last_seen_at` `is_after_date` condition
return the same members. Without a query, simple parameters do combine: `user_ids[]` with
`visited_since` returns which of those members signed in since the date, with names and emails.

When `advanced_search_query` is set, **every other filter is dropped without an error**:
`sub_network_ids`, `user_ids`, `updated_since`, `confirmed_since`, `visited_since`,
`has_mobile_devices` and `order`. A cluster passed as a parameter next to a query returns the whole
community while looking scoped. Put every filter inside the query instead (a cluster is a
`sub_network_ids` condition; "signed in since" is a `last_seen_at` date condition).

## Event attendance in one call

"Which members of this cluster registered on these events" is one `list-users` call, not a sweep of
every attendee list:

```json
{"conditions": [
  {"field": "network_event_ids", "operator": "is_one_of", "value": [411, 412]},
  {"field": "sub_network_ids", "operator": "is_one_of", "value": [914]}
]}
```

Use `is_none_of` for "did not register", and read `pagination.total` for the count.

**Cancelled registrations count as registered.** An RSVP event with two live registrations and one
cancelled one returns 3 members for `network_event_ids` `is_one_of` alone. Adding
`network_event_response` `is_equal` `attend` returns the 2 still coming; `cancel` returns the 1 who
cancelled. Without an event condition,
`network_event_response` matches a reply on any event.

```json
{"conditions": [
  {"field": "network_event_ids", "operator": "is_one_of", "value": [43688]},
  {"field": "network_event_response", "operator": "is_equal", "value": "attend"}
]}
```

**Check-in is not filterable here.** Whether a member actually showed up lives on the event's
registration list (`list-event-rsvps-by-event`, `check_in_status: attended`) or attendee list
(`list-event-attendees-by-event`, `check_in_status: show`), one call per event. Event ids are
returned as text by the event tools; the condition accepted them as numbers or as text.

## `confirmed_at` is the activation field

This is the single most important field in the grammar.

```json
{"conditions": [{"field": "confirmed_at", "operator": "is_not_empty"}]}
```

with `per_page: 1`, reading `pagination.total`, gives the **back-office "activated users" count**.

**For example:** 14,983 unfiltered member records versus **5,245** with
`confirmed_at is_not_empty`, a 65% gap. Reporting the unfiltered number as "members" would overstate
the community by nearly three times; this method prevents that miscount.

- `confirmed_at` `is_not_empty` → activated
- `confirmed_at` `is_empty` → created but never activated
- **`active` / `is_active` is a different thing entirely** — the admin enable/disable flag. Never use
  it for activation.

## Worked segments

**Activated members who have never signed in**

```json
{"conditions": [
  {"field": "confirmed_at", "operator": "is_not_empty"},
  {"field": "last_seen_at", "operator": "is_empty"}
]}
```

**Joined in the last 7 days**

```json
{"conditions": [
  {"field": "created_at", "operator": "is_in_last_n_days", "value": 7}
]}
```

**Activated, but not seen in a long time** — combine a date operator with activation:

```json
{"conditions": [
  {"field": "confirmed_at", "operator": "is_not_empty"},
  {"field": "last_seen_at", "operator": "is_before_date", "value": "2026-06-01"}
]}
```

**Senior job titles (OR), among activated members (AND)**

```json
{"conditions": [
  {"field": "confirmed_at", "operator": "is_not_empty"},
  {"logical_operator": "OR", "conditions": [
    {"field": "current_job.position", "operator": "contains", "value": "Director"},
    {"field": "current_job.position", "operator": "contains", "value": "Head of"},
    {"field": "current_job.position", "operator": "contains", "value": "VP"}
  ]}
]}
```

Note how the AND/OR mix works: the activation leaf and the OR group sit side by side at the top
level, so they are ANDed with each other while the titles alternate inside the group.

## Simple parameters that avoid the grammar

Do not build a condition envelope when a plain parameter does the job — but these only work
**without** `advanced_search_query` (see Rule 3):

| Need | Parameter |
|---|---|
| Signed in since a date | `visited_since` |
| Profile confirmed since a date | `confirmed_since` |
| Profile updated since a date | `updated_since` |
| Specific people | `user_ids[]` |
| A cluster | `sub_network_ids[]` |
| Has the mobile app | `has_mobile_devices` |

## Sorting: inverse convention

`order` is **backwards from the REST norm**:

- `order: "created_at"` → **descending** (newest first)
- `order: "-created_at"` → **ascending** (oldest first)

Available: `id`, `email`, `firstname`, `lastname`, `maidenname`, `email2`, `email3`, `external_id`,
`sso_identifier`, `school_user_identifier`, `is_active`, `created_at`, `updated_at`,
`extended_updated_at`, `deceased`, `do_not_contact` — each with a `-` variant.

Because it is inverse, **say which direction you meant** when reporting a "first" or "latest" list.

## `full_profile`

`full_profile: true` returns full profiles. The compact form is much cheaper. Use full profiles
only when you genuinely need fields the compact form omits, and never on a large sweep.

`per_page` is **25 at most** whether or not you ask for full profiles; a larger page is refused.

## Counting cheaply

For any "how many" question:

1. Build the condition.
2. Set `per_page: 1`.
3. Read `pagination.total`.

One call, negligible tokens, and the number is right. Never page through results to count them.
