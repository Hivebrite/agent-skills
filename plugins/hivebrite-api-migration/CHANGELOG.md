# Changelog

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
