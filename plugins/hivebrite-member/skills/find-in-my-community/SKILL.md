---
name: find-in-my-community
description: Find something or someone in your Hivebrite community. Use when a member asks where something is, whether there is a group for a topic, who works in a field or lives in a city, how to find a member, or where a document or file is kept.
---

# Finding things in your community

This runs on the Hivebrite **User MCP**, as the member, so it only finds what that member can
already see. It reads and never writes. Joining a group, replying or saving something is a separate
step the member asks for (see `engage-in-my-community`).

## The rule: search once before you browse

**Start with `search-community`.** One call searches posts, news, events, groups, forum
discussions, organizations, opportunities, pages, files and folders, and members. Pass the member's
question as they asked it, in natural language ("is there a group for volunteers in Lyon?"), not as
keywords. Never list module by module (groups, then news, then events...) when one search can answer:
that costs five or six large responses instead of one.

**Keep it small and narrow it.**
- `limit` 5. Results come back whole, every group and event with its images in seven sizes
  and long signed links: five mixed results already come to about 50 KB.
- Pass `entity_types` whenever the member asked for one kind of thing: `group` for "is there a
  group", `user` for people, `media_center_file` and `media_center_folder` for documents,
  `admin_event` and `user_event` for events, `opportunity`, `company` for organizations. Narrowed
  results are far smaller (three folders came to about 2 KB).
- Pass `group_ids` when the member asks about one group's content ("in the Volunteers Hub").
- **One typed search per intent.** When the question asks for two kinds of thing ("a group for
  parents, and the gala slides"), make two searches, each with its own `entity_types`, rather than
  one mixed search where the larger kind crowds out the other.

**Read the results carefully.**
- Search returns past events as well as upcoming ones, and cancelled ones (cancelled_at is set).
  Say when an event is over or cancelled, or drop it; for upcoming events, use `list-events` instead
  (see `my-events`).
- **Check that the results match the question.** Search can return results that have nothing to
  do with it (five welcome images for "the gala slides"). Read each result's name or title: if none
  matches what the member asked for, say you did not find it, rather than offering the closest
  thing as the answer.
- An empty result means "not found in what search covers", not "it does not exist". Comments,
  stories, polls, surveys and direct messages are not searched. Say so, then try one narrower
  route below before giving up.
- Link only to the url a result carries. Never build a community link yourself.

## People

1. **The community's own fields.** If the member asks for people by something the community
   records (a chapter, a graduation year, a programme), call `list-member-directory-filters` once.
   It lists the fields this member may filter on, with the allowed options. Many communities define
   none (the list comes back empty), and then you filter only on the standard
   fields below.
2. **Search the directory.** `search-members` with:
   - `query` for a name or free text: it matches name, headline, organization, industry and education.
   - `city`, `region` or `country_code` for location ("who lives in Paris": `city` Paris).
   - `custom_attributes` for the community's own fields, one entry per condition, in the
     form the filter list gives (`chapter:Paris`; for numbers and dates, `min_` or `max_` before the
     field name).
   - `company_ids` with organization ids from `list-organizations`, for people who work or
     worked at an organization (see `my-career-network`).
   - `page_size` 5 to 10. Page with `after` set to the previous `pagination.end_cursor`, never
     per_page. `pagination.total` gives the count.
3. **Open one or two profiles** with `get-member-profile`, never the whole list.

**Say what a profile holds.** A search result has a name, a headline, a photo, a profile link and
`current_experience` (position and organization) when the person shares one. The profile adds the
introduction, current location, clusters, nationalities, any emails the person shares, and their
experiences, educations, skills and industries. `company_ids` also matches past jobs, so check
`current_experience` before saying someone works somewhere now. Do not state an employer or a skill
the response does not show.

Surnames are often shortened to an initial ("Maria L") where the community hides them. Use the
name as given; do not guess the rest.

Contacting someone happens in the community, where messaging lives. Give the
profile link so the member can reach out in the community.

## Groups

Answer "is there a group for..." with `search-community` and `entity_types` `group`. If that finds
nothing, try `list-community-groups` with `search` (a name match) and a small `limit` (3 to 5:
each group carries several large images). A result says whether the group is closed or has
restricted access, so say whether the member can join directly or has to ask. Joining is
`engage-in-my-community`'s job, and only when the member asks.

## Files and documents

1. **Search folders first:** for "the slides", "the files" or "the documents from...", start with
   `search-community` and `entity_types` `media_center_folder` alone. A folder result shows its path
   (breadcrumbs) and its group, which is often the answer to "where is the...", and folder results
   are small, while file results carry long signed links. Search `media_center_file` next only if
   no folder fits, and keep only files whose names match the ask.
2. **Browse only if search misses,** one level at a time:
   - `list-media-folders` with no parameters gives the top level of the community library;
     `group_id` gives a group's library; `parent_id` goes one level down. Pass `sort_by` `name` and a
     `limit` of 10 or so. Each folder gives its item count, which includes sub-folders as well as
     files.
   - `list-media-folder-files` on the folder you settle on, with `sort_by` `updated_at`,
     `order` `desc` and a `limit` of 5 to 10. Use `file_type` `application` for documents such as
     PDFs. Keep `offset` small when `file_type` is set: deep pages are refused.
3. Each file carries its own download link, valid for about a month; there is no need to call
   `get-media-file` unless that link has expired. Give the file's community url rather than the
   raw download link where you can.

Do not walk the whole tree. If two levels do not find it, say where you looked and suggest the
member ask in the relevant group.

## Answer like a person

Lead with the answer ("Yes: the Volunteers Hub is an open group"), then the one or two things worth
opening, each with its link. If you are not sure it is the right match, say so and show the next
best one. Do not paste the raw results.
