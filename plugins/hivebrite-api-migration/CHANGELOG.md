# Changelog

### 1.4.0

- Projects, project team members, payment accounts and group rosters: with `--target v4`, their v3.1 calls move to
  `/admin/v4/projects`, `/admin/v4/projects/{id}/team-members`, `/admin/v4/payment-accounts`,
  `/admin/v4/group-members` and `/admin/v4/groups/{id}/members`. The scan says what changes beyond the path: a
  group's project is created with `group_id`, the project id moves into every team member path, a team member is
  added or invited with `send_invitation` instead of `status`, and group members are added and removed one group
  per call.
- The network-wide list of project team members (`GET /admin/v3.1/ventures/team_members`) stays on v3.1 for now:
  it is not deprecated, and the scan says so.
- `reference/v4-mode.md` lists the renamed fields for these modules (website and social links, `founded_on`,
  locations' `latitude` and `longitude`, payment accounts' `gateway`), and the new defaults of the group member list.
- Opportunities, memberships and mentoring: with `--target v4`, their v3.1 calls move to
  `/admin/v4/opportunities`, `/admin/v4/memberships`, `/admin/v4/membership-types` and
  `/admin/v4/mentoring-programs`. The scan says what changes beyond the path: the mentoring program id moves
  into the path, payment options become a field of the membership type, a group's membership type is created
  with `group_id`, a membership is deleted by its id in the path, and a relationship status change becomes
  one call per new status (accept, decline, end, reopen).
- `reference/v4-mode.md` lists the renamed fields, the new paging and the status actions for these modules,
  and what stays on v3.1 for now.
- The scan no longer reports a resource name inside a v3.1 URL (`/admin/v3.1/topics/{id}/memberships/types`)
  as a second, legacy call.

### 1.3.0

- New skill `hivebrite-jwt-to-embedded-app`: moves a custom page, group page or event tab that reads
  `Hivebrite.data.jwt` (the deprecated custom JavaScript JWT) to an Embedded Connected App. It finds every
  copy of the page code, maps each JWT claim to the ID token or `GET /user/v1/me`, rewrites the page snippet
  and the app's server check, and lists what has to be done by hand in the Back Office.
  It rolls out without breaking the live pages: sandbox first, a new page beside the old one for cutover
  and fallback (copied with the Admin MCP where it can), and the Shared Key kept until the new flow works.

### 1.2.0

- Moves code already on v3.1 to v4: the skill keeps the authentication as it is and changes only the
  endpoints. Code on v1, v2 or v3 can go straight to v4, without writing a v3.1 version of the calls that move.
- Groups: `/topics` moves to `/admin/v4/groups` with `--target v4`. Group followers go to the v4 group members,
  and the group roster calls are flagged as optional moves.
- `compare.py` compares an old path with its new one (`"OLD=>NEW"`), including v3.1 against v4, and needs no
  legacy token when the old side is on v3.1. `smoke-test.sh` also checks v4 paths (`v4/groups?limit=1`).

### 1.0.2

First release.

- `scan.py` inventories every legacy Admin API call in a repository, in any language, with its v3.1 path,
  the interface change it needs, and its v4 successor and sunset date from the live API reference.
- Rewrites to Service App authentication (`client_credentials`, `audience=partner`) and the v3.1 or v4 endpoints.
- Applies the v1 interface changes on educations, groups (`/topics`) and user deletion, and moves push
  notifications, allowed domains and audit logs to v4.
- Verification on a sandbox: re-scan to zero, `smoke-test.sh`, and `compare.py` to diff legacy and v3.1
  response shapes.
