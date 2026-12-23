---
name: custom-fields-and-data-model
description: Discover and manage what a Hivebrite community actually stores — the member profile schema, custom fields across every module, and the reference lists (industries, job functions, fields of study, citizenships, currencies) that other data depends on. Use when the user asks what fields or custom fields exist, what data they hold on members, wants to add a custom field, asks why a field cannot be filtered or found, or before writing any segmentation query against an unfamiliar field.
metadata:
  category: Data and governance
---

# The data model

**Read this before writing a segmentation query against a field you have not used.** The most
common cause of a wrong or empty result is guessing a field name, because **the display name an
admin sees is not the API name you must query.**

Talk to the admin in product names: custom fields (`customizable_attributes` in the tools), members
(`user`), clusters (`sub_network`), groups (`topic`), projects (`venture`), opportunities
(`business_opportunity`, `bizopp`), organizations (`company`).

## `list-user-data-fields` — the map

Start here. It returns the **entire member profile schema**. Not paginated; the envelope is
`{"fields": [...]}`.

Per field: `name` (the API name), `display_name` (what the admin sees), `type`, `options` (for select
fields), `customizable` (`true` = custom field, `false` = predefined), `read_only`,
`multiple_options_allowed`.

**Custom fields have generated API names.** A custom field the admin sees as "Member type" comes back
named like `_1a2b3c4d__Member_type`. Copy the `name` exactly; in an advanced search it is
`customizable_attributes.<type>.<name>`, with the field's `type` from this list (`select`,
`double_select`, `decimal`, `date`, `boolean`, `text`), for example
`customizable_attributes.select._1a2b3c4d__Member_type`. **The two-part form
(`customizable_attributes.<name>`), which the tool's own description shows, is dropped without an
error** and returns the unfiltered total. So check a custom-field count once: if it equals the
unfiltered total, the condition was not applied (see `member-segmentation`).

**Display name versus API name:**

| Admin sees | Name in this schema |
|---|---|
| Cluster | `sub_networks` (but filter with `sub_network_ids` — see below) |
| Citizenship(s) | `nationalities` |
| Birth date | `birthday` |
| X profile URL | `twitter` |
| Primary email | `email` |

An admin asking to "filter by Cluster" needs `sub_network_ids`, both as the `list-users` parameter
and as the advanced-search field (with `is_one_of`); the schema calls the same data `sub_networks`.
Guessing `cluster` returns nothing, and in the advanced-search grammar an unknown field gives **no
error**: the empty result looks like a real finding. **Resolve the name first**, and check it
against the field list in the `member-segmentation` skill.

Types returned: `string`, `text`, `date`, `select`, `object`, `attachment`, and for custom fields
also `decimal` (a Number field) and `boolean`. Note that `object` fields (`live_location`,
`postal_personal`, `sub_networks`, `industries`, `nationalities`) are structured, so they do not
behave like text in a filter.

**Watch `read_only`.** `skills` is read-only: it is derived, not set. A write to it is refused, so
do not offer to bulk-populate skills.

**`options` on select fields is how you avoid invalid values.** On a predefined select field they are
`{label, value}` pairs, and the valid values are the `value` keys, not the labels: writing "Mrs."
where `mrs` is expected fails. On a **custom** select field they are plain strings (`["Alumni",
"Student", "Staff"]`), and the string is the value. To write one, send it as a list holding the
exact option (`["Alumni"]`): a plain string, or a different case, saves the field empty while
answering success. Check the field in the write's answer.

## `list-customizable-attributes` — custom fields everywhere

Custom fields are not a member-only concept. This tool spans **17 entity types**, and the
`customized_type` filter tells you where each lives:

`user`, `ne_event`, `ne_ticket`, `event_addon`, `donation`, `donation_campaign`, `donation_user`,
`education`, `experience`, `memberships_topic`, `memberships_user`, `mentoring_program_mentee`,
`mentoring_program_mentor`, `topic_approval`, `ventures_venture`, `bizopp`, `bizopp_kind_config`.
In product terms: `ne_event` and `ne_ticket` are events and tickets, `ventures_venture` is
projects, `bizopp` and `bizopp_kind_config` are opportunities. For opportunities,
`list-opportunity-custom-attributes` is the richer read: each field with the categories whose
posting form shows it, and the id a listing's answer uses (see `careers-and-opportunities`).
For projects, `list-project-custom-attributes` is the richer read (see "Project fields" below).

Returns id, `name`, `display_name`, `type` (`CustomizableAttribute::Text` / `Number` / `Date` /
`Boolean` / `Select` / `DoubleSelect`), `customizable_type`, `options`, `multi`, `visibility`
(`everybody` or `admin_only`), `required` and `user_editable`. Not paginated.

**Call shape:**

- `ne_event`, `ne_ticket`, `bizopp` and `bizopp_kind_config` attributes belong to one record. Pass
  `customizable_id` with the type to get one event's (or ticket's) questions. Without it the call is
  not refused: it returns every event's questions across the network, which is most of the volume.
- Everything else is global-level and needs only `customized_type`.
- With no filter at all, it returns every type at once, event and ticket questions included (easily
  100 rows). For a data-model audit, ask per global-level type instead.

**Creation is per-entity, not generic.** There is no single "create custom attribute" tool — use the
matching one: `create-user-customizable-attribute`, `create-event-customizable-attribute`,
`create-education-customizable-attribute`, `create-experience-customizable-attribute`,
`create-donation-campaign-customizable-attribute`. Linking also has its own tools
(`link-donation-campaign-customizable-attribute`). Mentoring forms are per program: their questions
are read, created and changed with `list-mentoring-profile-questions`,
`create-mentoring-profile-question` and `update-mentoring-profile-question` on the program's id (a
new question stays off the form until `enabled` is true; see `mentoring-programs`). The experience
tools (`create-experience-customizable-attribute`, `update-experience-customizable-attribute`) are
not listed on every connection: when the connection does not list them, experience custom fields are
created and changed in the back office. Before creating, show the name, type, options, visibility
and whether it is required, and create only after a yes: a new field stays until removed in the back
office. Before changing an existing field (the `update-*-customizable-attribute` tools, or
`update-mentoring-profile-question`), keep its current definition, from
`list-customizable-attributes` (or `list-mentoring-profile-questions`), as the backup and show old →
new. Event fields are the exception: `create-event-customizable-attribute` adds a registration
**question** to one event (its `id`, a `label` and an `answer_type`), linked to tickets or add-ons
by the question's own `ticket_ids` / `addon_ids`, and read back with `list-event-questions`.

## Project fields

The project form has its own tools; each needs the admin's right to manage projects, even to read.

- **`list-project-custom-attributes`** lists the custom fields asked on every project, in display
  order: `id`, `label`, `type`, `options`, `visibility`, `required`. A project's answers name each
  field by its `custom_attribute_id`. Options have no ids: an option is its label.
- **`create-project-custom-attribute`** needs `label` (unique among project fields, ignoring case)
  and `type`, which cannot change later; a `text` field needs `max_length`, a `select` field
  `options` (labels), a `double_select` field `options` with `children`. `visibility: admin_only`
  makes it not required, and `required: true` makes it visible to everybody. It also needs the
  right to manage member settings.
- **Changing a project custom field** (its label, options, order, visibility or whether it is
  required) has no tool: it is done in the Back Office. Give the admin the current definition from
  the list and the change to make there.
- **`get-project-settings`** tells whether the Projects tab shows in the member menu (`published`),
  whether members can comment, whether project custom fields apply (`custom_attributes_enabled`,
  part of the plan and read-only), the section titles, and which built-in fields the form and the
  page show (`fields`). Project custom fields show on the form only while
  `custom_attributes_enabled` is true.
- **Changing the Projects settings** has no tool either: it is done in the Back Office. Read them
  with `get-project-settings` and tell the admin what to switch there.

Every one of these writes notifies no one. Confirm each with the admin first.

## Free-text fields: say it early

**Open-text custom fields are read per member; the tools do not filter or aggregate on them.**

So a `Text`-type custom field can be read on each profile but not searched. "Group members by the
organization name they typed" means reading profiles one call per member, so budget it first.

`Select` and `DoubleSelect` fields do not have this problem — they have bounded options and filter
server-side with the three-part name. So when an admin is *designing* a field and wants to segment
on it later, **advise Select over Text.** That advice is the reason this skill sits upstream of
segmentation.

When the ask needs free-text aggregation: state the cost before starting, propose a narrower scope (a
single cluster, recent joiners), and offer a sample first.

**Custom field values come back in two shapes.** On a member, `custom_attributes` is a list of
objects with `id`, `name`, `type` and `value`; on an education it is a plain map from the field's
`name` to its value. Read each in its own shape: parsing one like the other drops the values.

Related pitfall: custom field values come back keyed by **internal names** in some modules (donation
orders return things like `{"_d3f5805e_Alohomora_33914": null}`) rather than a readable name. Do not
try to parse a label out of those; match the key against `list-customizable-attributes` `name`
where you can, and otherwise say the label is not shown by that tool.

## Reference lists

Bounded lookup tables that other records depend on. Resolve ids from these rather than passing
strings:

| Tool | Notes |
|---|---|
| `list-clusters` | Clusters. Returns `id`, `name`, whether it is the default cluster and its member counts; `get-cluster` reads one, `create-cluster` and `update-cluster` add and rename one. Required on member creation. |
| `list-industries` | Used on profiles, organizations, opportunities |
| `list-job-functions` | Used on experiences |
| `list-field-of-studies` | Used on educations. One list **shared by every Hivebrite community**, returned whole in one answer (thousands of entries, too large for a session). Pass a field of study by name with `field_of_study_name` instead. `create-field-of-study` adds to that shared list, so the entry appears in every community: create one only when the admin confirms it is missing and the name is right |
| `list-citizenships` | Or pass ISO alpha-2 via `citizenship_country_codes` |
| `list-currencies` | **Not paginated**, envelope `{"currencies": [...]}`. Returns id, name, ISO code, symbol |
| `list-project-currencies` | Every currency a project amount can be in (the same world list on every community): a code for a project's `fundraising_currency` or a funding round's currency. Not the community's payment currencies, which `list-currencies` gives |
| `list-project-funding-round-types` | The kinds of funding round the project form offers, such as Seed or Series A: send the name as a funding round's `funding_type` so it reads like one entered in the back office |
| `list-categories` | Network categories, used by events and campaigns |
| `list-roles` | Member roles |
| `list-current-locations` | Location reference data |

**Check the currency before any price:** `list-currencies` returns only the currencies **enabled on
this network** (often just two or three, such as EUR and USD). A ticket, membership plan or campaign
priced in a currency that is not enabled produces a generic *"Sorry, an error occurred"* for members
at checkout, with nothing on the record to explain why. **Check `list-currencies` before setting any
price.**

## Auditing the data model

A useful read-only job, and a good first task on an unfamiliar community:

0. **Start from the goals.** Ask "Do we store the information we need to prove our goals?" and
   take the community's goals (or the outcome numbers other plays set: renewals, mentoring
   results, hires). For each, name the field that would prove it (a graduation year, an employer,
   a membership plan). The outcome number is the share of those fields that exist and are filled
   in; record today's value (`hivebrite-getting-started`, "Outcome first, then proof").
1. **`list-user-data-fields`** → how many fields, how many are custom, which are read-only.
2. **`list-customizable-attributes`** per global-level `customized_type` (`user`, `education`,
   `experience`, the `donation*`, `memberships_*` and `mentoring_program_*` types, `topic_approval`,
   `ventures_venture`) → where custom data lives. Leave event and ticket questions out unless asked:
   they are per event, and there are many.
3. Flag: **`Text` fields that look like they should be `Select`** (a "Department" or "Chapter" free-text
   field is a future segmentation problem), required fields that may block activation, and fields with
   no values populated.
4. **`list-currencies`** → whether anything is priced in a disabled currency.

Present it as: what exists, what is queryable, and what will cause problems later. **Lead with
the goals:** for each one, whether its field exists and how full it is, as `is_not_empty` against
activated members (two `per_page: 1` counts, `pagination.total`), against the starting value. For a
custom field, use the three-part name and check the total against the unfiltered one; if it still
matches, give a sampled fill rate and say it is a sample. Tag it *Organization
outcome* (the community can prove its goals) and set a check-in date, for example after the next
import or sign-up season.

## Rules

- **Resolve the API name before querying.** Display names differ, and an unknown field gives no error.
- **Check `options` before writing a select value.** Values, not labels.
- **Respect `read_only`.** Derived fields cannot be written.
- **Recommend Select over Text** when the admin wants to segment on it later. Changing the type once
  data exists means migrating every value.
- **Filter custom fields with `search-users`** (its filters come from `list-user-search-filters`;
  there the field is `custom_attributes.<type>.<name>`). In `list-users`, use
  `customizable_attributes.<type>.<name>`. The two forms are not interchangeable. Either way, check
  the total against the unfiltered one.
- **Creating a custom field is final from the assistant**; removing one is done in the back office.
  Confirm name, type and options before creating, and keep the current definition before updating
  (`hivebrite-getting-started` Step 3 rule 1).
- **Check the currency is enabled** before any price is set anywhere.
