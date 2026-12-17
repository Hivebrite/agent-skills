---
name: my-profile-and-settings
description: Help a Hivebrite community member keep their profile and settings up to date (headline, photo, resume, jobs, education, notifications, privacy) and see their memberships and receipts. Use when a member wants to update their profile, add a job or degree, change emails or notifications, hide from the directory or choose who sees their details, check when their membership ends, or find a receipt.
---

# Your profile and settings

This runs on the Hivebrite **User MCP**, as the member, on their own profile only. Every change is
visible to the community (or changes what the member receives), so **show each field's current
and new value, and have the member confirm before writing**. Keep a backup of the current values in
the conversation before an update, so another update can put them back. There is no delete tool for jobs or
educations here: they are removed in the community app.

Answer in the community's words: profile, experience (a job), education, notifications, privacy.

## Read before you write

1. `get-my-profile` gives the current profile, with each custom field's `id` and its `editable`
   flag. A change to a field the member may not edit refuses the **whole** update
   (`profile_field_not_editable`), so leave those fields out and say an admin manages them.
2. For jobs, `get-my-experiences-config`; for education, `get-my-educations-config`. They say
   whether the member may edit that section at all (`editable`), which fields the community shows
   (a value for a hidden field is refused: communities often hide the job function), its labels,
   and which custom questions are required.

## The profile itself

`update-my-profile` changes only the fields sent; `null` clears one.

- Header and about: `firstname`, `lastname`, `headline`, `introduction`, `summary`, `website` and
  the social links.
- **Lists replace what is stored:** `skills`, `industry_ids` (ids from `list-industries`) and
  `citizenship_ids`. Read the current list first and send the full new one, or the member loses the
  entries you left out.
- `custom_attributes`: one entry per field, by its `id` from `get-my-profile`; a choice is written
  as the option's label.
- Photo, cover image and resume (a PDF): upload with `presign-upload` first, then send
  `{"blob_id": …}`. That needs the assistant's code execution with internet access; without it,
  say so and point to the community app. A new image can show as the default image for a minute,
  until its virus scan is done.
- Emails, clusters, language and time zone are not changed here: point to the community app.

## Experience and education

| The member wants to | Tool | Notes |
|---|---|---|
| See their jobs or education | `list-my-experiences`, `list-my-educations` | Ongoing ones first |
| Add a job | `create-my-experience` | `position` is required, and the organization: `organization_id` from `list-organizations`, or `organization_name` typed (an unknown name adds an organization), never both. `industry_id` from `list-industries`, `job_function_id` from `list-job-functions`. Dates `YYYY-MM-DD`; no `to` for a current job |
| Add an education | `create-my-education` | A school: `school_id` from `list-schools`, or `school_name` typed. Field of study the same way (`list-fields-of-study`). `degree` is free text; `list-education-degrees` gives the ones members already use, so pick a matching one |
| Correct one | `update-my-experience`, `update-my-education` | By the record's `id`, only the fields that change. An education an admin locked is refused (`education_locked`) |

Search before typing a new name, so the member's school or organization matches the one other
members use: `query` (part of the name) on `list-schools`, `list-fields-of-study` and
`list-education-degrees`, and `search` on `list-organizations`. `list-industries` and
`list-job-functions` have no text filter: read the list and pick the match. Send a fresh `Idempotency-Key` on each
create, so a retry does not add the same job twice.

## Notifications and emails

1. `get-my-notification-settings` lists each notification (by `key`) with its channels (`email`,
   `bell` for the notification centre, `push` for the mobile app), the groups of notifications that
   can be switched off together, `do_not_contact`, the contact consents and the community's email
   categories.
2. `update-my-notification-settings` with only what changes: `preferences` (rows by `key`, each
   with only the channels that change), `preference_groups`, `do_not_contact`, `contact_consents`
   or `email_categories`. Only rows and channels the read listed can be set.
3. How often **one group** emails the member is set per group with `update-group-notifications`
   (`none`, `instant`, `daily` or `weekly`).

`do_not_contact` stops the community's emails to the member: say so plainly before setting it.

## Privacy

`get-my-privacy-settings`, then `update-my-privacy-settings` with only the fields that change:

- `private_profile`, `opt_out_of_directory` (also takes them off the members map),
  `opt_out_of_group_directories` (each group's `group_id` with `visible` true or false), `opt_out_of_messaging`, `opt_out_of_celebration`,
  `opt_out_of_internal_event_registration`.
- `custom_attribute_visibilities`: who sees each custom field (`custom_attribute_id` with a
  visibility, the same values as `share_*`).
- Who sees each field: the `share_*` fields (`share_email`, `share_mobile_perso`,
  `share_experiences`…), each `with_all` (every member), `with_bookmarked_users` (the members
  they follow) or `with_admin` (admins only).
- `email_tracking_allowed` is refused when the community has switched email tracking off.

Show the before and after of each setting, in plain words ("your mobile number: every member → only
admins"), and write after a yes.

## Memberships and receipts

Reading only: buying, renewing or cancelling a membership is done in the community.

- `list-my-memberships` gives the member's memberships as their "My memberships" page does: running
  ones by default (a cancelled one stays until its end date), ended ones with `status: past`. Each
  carries its membership type, dates and payments; `get-my-membership` reads one by id. Use it to
  answer "when does my membership end?" with the date the record gives.
- `list-membership-types` lists the membership types the member can see (community-wide, or one
  group's with `group_id`; `search` for words in the name or description), each saying whether and
  how they can get it; `get-membership-type` adds its payment options. Give the facts, and point to
  the community's Memberships page to join.
- `list-my-receipts` lists their receipts, newest first, for event tickets, memberships and
  donations (`item_type`: `event`, `membership`, `donation`). `get-my-receipt-pdf` returns one
  receipt's PDF file: use it only when the assistant can save the file for the member (code
  execution); otherwise give the receipt's details from the list and point to "My receipts" in the
  community to download it.

Prices, dates and amounts come from these records only: never estimate a renewal price or date.
