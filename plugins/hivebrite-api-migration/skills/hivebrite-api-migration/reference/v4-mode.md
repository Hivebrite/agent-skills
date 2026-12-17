# `--target v4`: moving endpoints straight to their v4 replacement

v4 is where the Admin API develops: new capability lands there only, and each v3.1 endpoint it
replaces is deprecated, then removed on the date the API reference gives for it (`x-sunset-date`). In `--target v4`, every endpoint that **has** a v4
successor moves now; everything else lands on v3.1. The result is one migration instead of two.

## Find the successors mechanically

Do not rely on a hand-written list: the contract is updated every release. `scripts/scan.py --target v4`
already marks every call with a successor as V4-MOVE, legacy and v3.1 calls alike, with the v4 path as its
target. To look up paths that aren't in the code yet, run:

```bash
scripts/v4_successors.sh /admin/v3.1/network_events /admin/v3.1/news /admin/v3.1/companies ...
```

For each path and method it prints `deprecated`, `x-successor` (resolved to the v4 method + path),
`x-deprecated-date` and `x-sunset-date`. No successor means the endpoint stays on v3.1, even in
v4 mode. A sunset date on or before 15 Feb 2027 means v4 is **required**, not optional.

Then read the successor operation in the contract (request schema, response schema, error codes)
before writing any code. Extract only the operations you need with `jq`; the full contract is several MB:

```bash
spec="$(mktemp -d)/hb-admin.json"
curl -s https://docs.hivebrite.com/partner/admin/openapi.json -o "$spec"
jq '.paths["/admin/v4/news"].post' "$spec"
```

## v4 is a redesign, not a re-mount

Expect real code changes per endpoint:

| Module (v3.1 → v4) | Watch for |
|---|---|
| Events: `network_events` → `admin-events` + sub-resources | registrations replace RSVPs; registration questions replace event custom fields; tickets, bookings, attendees and registrations are listed per event or across all events; publish, unpublish and cancel are separate calls |
| News: `news`, `news/categories` → `news`, `news-categories` | `published_at` replaces `published`; files are uploaded first; `locale` picks the translation returned rather than filtering |
| Forums: `forums/discussions` → `forum-discussions`, `forum-categories` | `on_behalf_of_user_id` replaces `user_id`; deleting keeps the replies; reaction and comment counts are on each discussion |
| Organizations: `companies`, `categories` → `organizations`, `organization-categories` | cursor paging; `search` matches part of a name, `name[]` exact names; `jurisdiction` replaces `juridiction` |
| Media Center: `media_center/folders`, `/files` → `media-folders`, `media-files` | UUID ids; moves are a PATCH of `parent_id`; download links come with every read; files up to 1 GB |
| Posts, comments: `posts`, `comments` → `posts`, `comments` | files via presigned upload (below); post scheduling and bulk comments are v4-only |
| Audit logs: `audit_logs/logs` → `audit-logs` | see `interface-changes.md`; required, not optional |
| Groups: `topics`, `topics/{id}`, `topics/categories` → `groups`, `groups/{id}`, `group-categories` | groups in `data` instead of `groups`; `limit` / `offset` and `pagination.total` instead of `page`, `per_page`, `Link` and `X-Total`; `meta.scoped_by_permission` instead of the `X-Scoped-By-Permission` header; `name` is `search`, `updated_since` is `updated_after` (exclusive); updates are a `PATCH` |
| Group members: `topics/users`, `topics/{id}/followers` → `group-members`, `groups/{id}/members`, `groups/{id}/prospects` (and `/bulk`) | the network-wide read `GET topics/users` is `GET group-members`: `page_size` and the `after` cursor instead of `page` and `per_page`, `updated_since` is `updated_after`, and `status` takes singular values, several at once (`status[]=member`, `prospect`, `left`); the default is members only, where v3.1 defaulted to `all`, so send the three for the same rows; `notifications` is no longer returned. Adding and removing take one group per call instead of a list of `{group_id, user_ids}`: loop over the groups; prospects in the same v3.1 `POST` go to `groups/{id}/prospects`. Up to 1,000 ids synchronously, more through `/bulk`; adding is idempotent, and sends the welcome email unless `send_confirmation_email: false` (`send_email_invitation` is kept); removing marks the member `left` (listed with `status[]=left`) instead of deleting the membership |
| Opportunities: `business_opportunities` → `opportunities` | a flat body instead of `business_opportunity`; `description` is `content`, `kind` is `category_id` (`category` in responses), `company_id` is `organization_id`, `topic_ids` is `group_ids`, `start_date` is `starts_at`, `apply_by` is `application_method`, `url` is `apply_url`, the salary fields are under `salary`, `pinned` is `pinned_to_feed`; files by `blob_id`; the list pages with `page_size` and the `after` cursor instead of `page` and `per_page`; an update is a `PATCH` that writes no `status`: renewing is the `renew` action; a read by external id (`key=external_id`) has no v4 equivalent, so keep the Hivebrite id; drafts are never returned |
| Payment accounts: `payment_accounts` → `payment-accounts` | ids are strings; `limit` / `offset` and `pagination.total` instead of `page`, `per_page` and `X-Total`; a read is not wrapped in `payment_account`; `account_type` is `gateway`, in lower case (`Stripe` is `stripe`, `FakeGateway` is `fake_gateway`); `group_ids` replaces the embedded `groups` (empty when the account is available to all groups); `group_id` lists the accounts one group can use |
| Projects: `ventures`, `topics/{id}/ventures` → `projects` | a flat body instead of `venture`; a group's project is created with `group_id` in the body, and read, updated and deleted by its id alone; the owner is `on_behalf_of_user_id` on a create (`user_id` on an update hands the project over); `parent` and `parent_id` are `parent_scope` and `group_ids[]`, the `user_id` filter is `user_ids[]`; `company_website` is `website_url`, `twitter` is `x_url`, `facebook`, `linkedin` and `angel_list` take `_url`, `video_html` is `video_url`, `created_date` is `founded_on`, `fundraising_at` is `fundraising_started_at`, `customizable_attributes` is `custom_attributes` keyed by `custom_attribute_id`; locations take `latitude` and `longitude` instead of `lat` and `lng`, and funding rounds `closed_on` instead of `closed_date`; the logo and cover picture are uploaded first and passed as `blob_id`, not sent as multipart files; `created_at` keeps a migrated project's date; a create notifies members unless `suppress_notifications: true` or a past `created_at` is sent, and answers `200`; an update is a `PATCH`; the team is not part of the project body: write it with the team member calls; ids are strings, `limit` / `offset` paging |
| Project team members: `ventures/{id}/team_members`, `ventures/team_members/{id}` → `projects/{id}/team-members`, `projects/{id}/team-members/{team_member_id}` | the project id is in the path of every call, read, update and delete included: keep each member's `venture_id` (v4 `project_id`) with its id; a flat body instead of `team_member`; `status` is not sent: `send_invitation: false` (the default) adds the member as accepted and emails no one, `true` invites them (`pending`); an update writes `role` only, and a status can't be set: remove and add the member again; the owner is not added to the team automatically |
| Memberships: `memberships/subscriptions` → `memberships` | a flat body instead of `subscription`; ids are strings; `parent` and `parent_id` are `parent_scope` and `group_ids[]`, `updated_since` is `updated_after`; `canceled_at` is `cancelled_at`, `is_recurring` is `recurring`, `created_by_admin` is `added_by_admin`; the renewal counters are gone (read `status`, `expires_at`, `total_paid`); cancel and renew are a `POST`; a delete takes the id in the path instead of `destroy?memberships_subscription_id=`; the list pages with `page_size` and cursors |
| Membership types: `memberships/types`, `memberships/types/{id}/payment_options`, `topics/{id}/memberships/types` → `membership-types` | payment options are the type's `payment_options` field: read with the type, written in the same create or `PATCH` (`periodicity` is `duration`; `recurring_mode` `no_recurring`, `recurring_allowed`, `recurring_only` are `never`, `optional`, `always`; `expire_month` is `fixed_expiry_month`); a group's type is created with `group_id` in the body; a flat body instead of `type`; `active` is `status`, changed with the publish and unpublish actions; `limit` / `offset` paging |
| Mentoring programs: `mentoring/programs` → `mentoring-programs` | a flat body instead of `program`; `mode` is `matching_mode` (`user_match` is `user_selected`, `admin_match` is `admin_assigned`); a group's program is read, updated and duplicated by its id alone, and `group_id` replaces `parent_type` and `parent_id`; one list holds network and group programs; the cover picture is a `blob_id`; `limit` / `offset` paging |
| Mentees, mentors, profile questions, relationships: `mentoring/mentee_profiles`, `mentor_profiles`, `customizable_attributes`, `relationships` → `mentoring-programs/{id}/mentees`, `/mentors`, `/profile-questions`, `/relationships` | the program id moves from `program_id` into the path: list the programs first, and loop over them to cover every program; a profile's id is `id` (v3.1 `mentee_id`, `mentor_id`); answers are `custom_attributes` keyed by question id, not `customizable_attributes` keyed by question name; `filters[statuses][]`, `filters[relationship_statuses][]`, `filters[mentor_id]`, `filters[mentee_id]` are `status[]`, `relationship_status[]`, `mentor_id`, `mentee_id`; a create now emails the members unless `suppress_notifications: true` (v3.1 sent nothing unless `send_notification: true`), and refuses an existing profile or pair instead of updating it; `name` is `user.name`, and `location` and `skills` are read from the member; questions use `role` for `customizable_type` and `profile_type`, `label` for `display_name`, `answer_type` for `type` |
| Status changes: `PUT mentoring/relationships/{id}`, `PUT mentoring/mentee_profiles/{id}`, `PUT mentoring/mentor_profiles/{id}` | a relationship's status is no longer written: each change is its own `POST`, `/accept`, `/decline` (was `rejected`, with `decline_message`), `/end` (was `terminated`, with `end_message`) or `/reopen`, and statuses read `declined` and `ended`, with `accepted_at`, `declined_at` and `ended_at` instead of `status_transition_dates`. A profile's `PATCH` writes its answers only: its status changes with the `accept`, `pause` and `end` actions, and `decline` for a mentor |

Not on v4 yet, so keep v3.1 for:
- linking events to a news post
- the industries list (`GET /admin/v3.1/settings/industries`)
- members' Media Center portfolios
- categories for emailings, donations and portfolios
- approving and rejecting an opportunity (the `status` of the v3.1 `PUT /business_opportunities/{id}`)
- declining or reopening a mentee, and reopening a mentor (the `status` of the v3.1 profile `PUT`)
- listing the team members of every project at once (`GET /admin/v3.1/ventures/team_members`): it is not
  deprecated, so keep it on v3.1 for now; v4 lists one project's team (`GET /admin/v4/projects/{id}/team-members`)

The contract is authoritative: re-check with the script.

v4 also has resources with no v3.1 counterpart, for new code or to replace a workaround:
`users/search` (the advanced member search, with its filters read from `users/search-filters`,
instead of `advanced_search_query` on `GET /users`), `user-lists`, `journeys` and `email-templates`.

## The contract says what changed

Most v4 operations that replace a v3.1 one end their description with a paragraph that starts
"Migrating from Admin API v3.1": the renamed parameters and fields, the new paging, what is gone. Read it
for every operation you move, with the request and response schemas:

```bash
jq -r '.paths["/admin/v4/groups"].get.description' "$spec"
```

## Shared v4 conventions

- **Files**: `POST /admin/v4/uploads/presign` → `PUT` the bytes to the returned URL → reference the
  upload by its `blob_id` in the create or update call. That is two extra calls per file, done before
  the batch that uses them, and it replaces multipart uploads on every v4 resource that takes a file:
  posts, comments, events, news, organizations, forum discussions and the Media Center. Uploads are
  virus-scanned before they are served, so a file link can be empty for a few seconds after the write;
  file links expire (`expires_at`), so read the record again rather than storing them.
- **Bulk**: most v4 writes have a `/bulk` variant. Batches of about 100 items keep responses quick
  and count as one request against the 300/min limit.
- **Paging**: cursor (`after` / `before`, `page_size`) on the newer resources. There is no total
  count; walk until `has_more: false`.
- **Retries**: v4 writes are safe to retry. Read the contract for the idempotency header an operation supports.
- **Refusals**: 403 `forbidden_permission` names `required_permission`; 403 `forbidden_entitlement`
  means the community does not have the feature. When a list has `meta.scoped_by_permission: true`,
  an empty page does not prove there is no data.
- **Lists lag writes**: a new record can take a moment to appear in list endpoints. Read by id to confirm.

## Order of work

From v3.1 (the code is already on the new stack):
1. Leave authentication alone: the same token and API host call v4.
2. Move v4-required endpoints first (push notifications, allowed domains, audit logs).
3. Then one module at a time: implement the v4 call next to the v3.1 one, compare them on the
   sandbox (`compare.py "OLD=>NEW"`), switch, and remove the v3.1 call.
4. Report what is still on v3.1, and the sunset date of anything deprecated.

## Straight from v1-v3

1. Do the stack change first (step 2 of SKILL.md): v4 calls need it too. The legacy token can't call v4.
2. Move v4-required endpoints.
3. Then one module at a time, rewrite each legacy call directly to its v4 successor. Don't write a v3.1
   call for an endpoint that moves: it would be removed again. The v4 changes add up: the
   "Migrating from Admin API v3.1" paragraph lists the differences from the v3.1 (latest) interface,
   and a v1 call also has the v1 → v2 differences of `interface-changes.md` (educations, groups).
4. Compare on the sandbox with `compare.py "LEGACY=>V4"` (both credentials set), switch, and remove the
   legacy call.
5. Calls with no successor go to v3.1 as in the v3.1 target. Report them, and anything deprecated, with
   their sunset dates.
