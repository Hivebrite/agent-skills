---
name: my-career-network
description: Help a member with jobs, internships and their professional network in their Hivebrite community. Use when a member looks for a job, internship, volunteer role or project, asks about an organization or who works there, applies to an opportunity, or posts, edits or deletes one of their own.
---

# Opportunities, organizations and your professional network

This runs on the Hivebrite **User MCP**, as the member. It finds opportunities and organizations,
finds members connected to them, and applies only when the member says so. **An application cannot
be withdrawn.**

## Finding opportunities

1. **Know the categories.** `list-opportunity-categories` gives the community's own names
   ("Job listing", "Internship listing", "Volunteer opportunity listing", "Seeking mentor"...).
   Map the member's words to one and pass its id as `category_id`.
2. **List them** with `list-opportunities`, with `limit` 5 and only the filters the member gave:
   - `contract_type`: `permanent`, `fixed_term`, `part_time`, `freelance`,
     `apprenticeship`, `vie`, `via`, `professional` or `other`.
   - `experience_type`: `between_0_and_2`, `between_3_and_5`, `between_6_and_10`,
     `more_than_10`, `doesnt_matter`.
   - `remote` `true` for remote work, `industry_ids` for industries, `group_id` for one
     group's board.
   - `q` for words in the title or description. **Every word must appear, as typed**: it is a
     substring match, with no typo tolerance and no ranking. Use one or two words ("marketing",
     not "senior marketing manager role in Paris"). If nothing matches, drop a word before dropping
     the search.
   - `sort_by` `published_at` for the newest; the default puts pinned ones first, then by
     expiry.
   There is no location filter. Read each result's location and filter it yourself, and say so.
3. **Open the one or two worth it** with `get-opportunity`: description, organization, pay,
   start, duration and expiry.

Filters combine with AND, so a search with four filters often returns nothing. Start broad and
narrow. Say which filters you used.

## Organizations

- `list-organizations` with `search` for a name: it matches **part of the name, exactly as
  spelled**, not a fuzzy search. "bnp" finds "BNP Paribas", a misspelling finds nothing. Try a
  shorter fragment before concluding the organization is not listed. `industry_ids`,
  `category_ids` (from `list-organization-categories`) and `jurisdiction` (a country code)
  narrow by sector, category and country. `page_size` 5; page with `after`.
- `get-organization` for the full record: descriptions, website, size, industries, address.
- An opportunity carries its organization's id, so "tell me about the company" is one
  `get-organization` call.

## Members connected to an organization or field

- **At an organization:** `search-members` with `company_ids` set to the organization's id from
  `list-organizations`. It matches members who **work or worked** there, which narrows a
  directory of several hundred members to a handful.
- **In a field:** `search-members` with `query` (it matches headline, organization, industry and
  education) or `industry_ids`, plus `city` or `country_code` if the member cares where.
- `page_size` 5 to 10; page with `after` set to `pagination.end_cursor`.

**Say what the directory shows.** Each `search-members` row carries `current_experience` (position,
organization, start date) when the member shares one, and `get-member-profile` adds their
experiences, educations, skills and industries. `company_ids` also matches past jobs, so say someone
still works at an organization only when `current_experience` names it, or one of their experiences
there has no end date (`to` empty). Quote positions as the response gives them; never invent a job
title.

There is no messaging here. Give the profile link so the member can reach out in the community.

## Applying

An opportunity says how to apply:

- **application_method `external_link`:** the member applies on the organization's site. Give
  them apply_url. Nothing is sent from here.
- **can_apply `true`, application method `application`:** use `create-opportunity-application`,
  and only after the member confirms.
- **application_method `none`:** the poster takes no applications here; say so and give the
  contact details the opportunity shows, if any.
- **can_apply `false`:** the member cannot apply here (already applied, expired, or the poster
  takes no applications). Say which when the data shows it (has_applied).

Before applying, **always say first that an application cannot be withdrawn**, and that a member
applies once per opportunity. Then show:

1. the opportunity and organization;
2. the message, word for word, drafted with the member, short and specific, with no claims you
   cannot verify;
3. which resume goes. With no attachment, the community sends the resume on the member's profile,
   if they have one; check `get-my-profile`, and if it has none, say nothing will be attached.
   Attaching a different file (up to two PDFs) means uploading it with `presign-upload`, which
   needs the assistant's code execution with internet access. If that is not available, say so and
   offer to send the profile resume or to apply in the community.

Apply only after the member confirms that exact message and resume. The application and its
attachments are emailed to the poster.

## Posting an opportunity

`create-opportunity` posts one with the member as its author, network-wide or in a group
(`group_id`). `title`, `content` (HTML) and `category_id` (from `list-opportunity-categories`) are
required. Show the whole posting and post it after a yes; `list-my-opportunities` shows what the
member has posted.

**Changing it.** No tool edits an opportunity: the member changes it on the community's website
or app, from the opportunity's page. Read it with `get-opportunity` to show what it says today.

**Deleting it.** `delete-opportunity` deletes an opportunity the member posted, **for good**:
nothing brings it back. Always ask the member for an explicit yes first, naming the opportunity
("Delete your posting 'Product designer, Lyon'? This cannot be undone."), and never delete one on
your own initiative or as part of a larger task: a listing that is out of date is better edited. One
yes covers that one opportunity.

## Done in the community

Saved job alerts, messaging the poster and withdrawing an application. Say so and point to the
community. Updating the member's own profile, jobs or resume is the `my-profile-and-settings`
skill; finding a mentor is in `engage-in-my-community`.
