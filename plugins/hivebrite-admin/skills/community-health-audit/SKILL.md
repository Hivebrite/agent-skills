---
name: community-health-audit
description: Audit the health of a Hivebrite community and produce a triage list with a recommended action per item — dormant or leaderless groups to archive, merge or revive, members drifting toward churn, memberships lapsing without auto-renewal, plan sprawl, and members isolated from every group. Use when the user asks for a health check, group audit, churn or at-risk analysis, renewal risk, "which groups are dead", "who is about to leave", "what should I clean up", or a quarterly community review.
metadata:
  category: Engage and grow
---

# Community health audit

**Group admins:** call `get-me` before the first read; when it answers `admin_type: "group"`, a
group admin can run the group lens on their own groups (the lists show only their groups). The
member, churn and isolation lenses read the member directory, which is for the community's admins;
say so rather than estimating them. Never retry a refused call or reach the same data through
another tool.

An audit is only useful if every row ends in a decision. A list of dormant groups is a report; a
list of dormant groups each marked **archive / merge / revive** with a first action is an audit.
Always produce the second.

Pick the lens the user actually asked for rather than running all four — each one costs real calls.

**Step 0 — the outcome.** Ask: *"Which groups are doing the job they were created for?"* (or, for
the member and renewal lenses, who the community needs to keep). Propose one outcome number: **the
share of each group's members engaged vs dormant in the window** (for the renewal lens, revenue at
risk), and record today's value so next month's audit can show the change. See
`hivebrite-getting-started` ("Outcome first, then proof"). Post counts are signals, never the score.

**Vocabulary.** Describe member behaviour as **engaged** or **dormant**, and keep active / inactive
for the back-office account status. Always separate members who were **never engaged** from those
who **lapsed** — they need different actions. Answer in the names the admin sees: groups (`topic` in
the tools), memberships (plans and members' memberships, not belonging to a group), members.

## Lens 1 — Group health

The foundational monthly check. A group with 200 members and no posts is a membership count, not a
community.

**Gather:**

1. `list-groups` with `limit: 10` or less: each row is the whole group, with its signed cover
   and logo links and its description, and no field can be left out, so lower the limit when
   descriptions are long (a page past 100 KB fails). Each row carries `member_count`. Read
   `pagination.total` for the number of groups, and set aside the ones with `published: false` — they are already out of members' sight.
   If there are many more groups than a page or two, ask the admin to scope it (by category, or a
   named shortlist) rather than walking every group.
2. Per group, and **only for the groups you will actually report on**, three counts, each one small
   call read from `pagination.total` (the member count is already on the row):
   - posts in the window: `list-posts` with `group_id` and `created_at` `gt` the window start,
     `per_page: 1` (with `group_id` it returns that group's posts only);
   - discussions in the window: `list-forum-discussions` with `group_ids` and `created_at_after`,
     `limit: 1`;
   - the group's leaders: read `list-admins` once first; if no admin lists any
     `managed_topic_ids`, skip this axis for every group (a 0 there means "not recorded", not "no
     leader"). Otherwise `list-admins` with `managed_topic_id`, then check
     whether any of them authored a post in the window (`list-posts` with `group_id` and `user_id`).
     When the axis is skipped, say so and ask the admin who leads the groups you flag.

**Watch the call budget.** Four or five calls per group across 80 groups is 400 calls, more than a
session can hold.
So: get the group list first, tell the admin how many there are, and agree a scope. For "which of
my groups are dead", it is legitimate to check the largest 15 and say that is what you did.

**Score each group on three axes** — members who logged in recently, posts in the window, whether
the group admin has posted. A group failing all three is the real finding; failing one is noise.

**Rate each group green, amber or red, with a one-line reason**: green meets its purpose (an
engaged core and a leader who posts), amber fails one axis or is sliding, red fails two or more.
Show only amber and red. Every red gets **one revival action and an owner**. If the admin shares
last month's audit, compare group by group: which moved colour, and which share of engaged members
went up or down.

**Group activity is not a field.** No tool returns a group's activity or its members' logins, so say
what you used instead: posts and discussions filtered to the group. "Members visiting" needs the
group's member ids (`list-group-members`, up to 100 a page) crossed with `list-users` filtered on
`user_ids` and `visited_since` — a few calls for a 200-member group, and `list-users` has no group
filter to do it in one. Do it only for the groups that are still undecided after the counts, and say
so.

**Recommend per group:**

| Signal | Recommendation |
|---|---|
| Few members, no activity, no unique purpose | **Archive** |
| Low activity, overlaps another group's topic | **Merge** — name the target group |
| Members visiting but no posts | **Revive** — a facilitation gap, not an engagement one. Draft a conversation starter. |
| Members visiting, admin absent | **Reassign the leader** — the accountability check no dashboard surfaces |

The "revive" case is the most valuable and most missed: members visiting with no posts means the
members are there and nobody is starting conversations. Draft the first post rather than just
flagging it.

### Small groups: archive, merge or revive

Groups with **fewer than 10 members and no post or discussion in 60 days** (the member count and
the two activity counts above, read from `pagination.total`). These are cheap to check in full:
`list-group-members` with the group's `id` and `page_size: 10` returns every member in one call.

- **Archive**: no distinct purpose, members also in larger groups.
- **Merge**: name the target group and the **overlap** (how many of its members are already in the
  target, from the target's memberships matched on `user_id`); the members not yet there are the
  ones affected.
- **Revive**: a purpose no other group serves; draft its first post for the group admin.

Give the members affected for each. This pass is read-only: the decision and any `update-group`
stay with the admin, under the Rules below.

## Lens 2 — Members drifting toward churn

**Gather:** `list-engagement-rankings` with `scope: "Network"` and a `start_date`/`end_date` pair
(both required together). Run it for the recent window and for an earlier comparable window, then
compare ranks to find people who **fell**. Exclude admins and staff.

**Check the result is non-empty first.** When Engagement Scoring is not enabled, the answer is
`{"rankings": []}` as a **success**, and reading it at face value gives "no members are drifting",
which is not a finding. If it is empty, say engagement scoring has no data for this community and
switch this lens to a sign-in proxy: members with an activated account and no recent
`visited_since`. Label it as a proxy: it is a weaker signal.

That comparison is the whole point. A list of currently-low-engagement members is mostly people who
were never engaged. A list of members who were in the top tier and have dropped — the lapsed — is a
list of former champions with an existing relationship — a far higher recovery rate, and worth a
personal message rather than a campaign.

Remember: rankings return `user_id`, rank and score with **no names**. Resolve the ones you will
report in one call, `list-users` with `user_ids`. Do not use `scope: "Topic"` for a group lens: it
takes no group and returns every member's score in every group in one unpaginated answer (about 500
rows for 15 groups).

Cross-reference with `get-user` for last login and `list-event-bookings` / `list-event-rsvps` for
whether they have anything upcoming. Someone with a booking next week is not churning.

## Lens 3 — Membership and renewal risk

**Gather:** `list-memberships` with `status` [`active`] (each row carries its `price` and
`currency`), a second small call with `status` [`retry`] for the automatic renewals whose payment is
failing, plus `list-membership-types` for plan names.

Most membership churn is passive — people forget rather than decide to leave — so the window
matters. Surface memberships **expiring in the next 30 days** without auto-renewal (`recurring`
false; if the field is not returned, say auto-renewal status is unknown rather than treating every
expiry as a lapse). The expiry window is not a filter, so read `pagination.total` first
(`page_size: 1`) and agree the walk if it is more than a few pages of 100; filter on `expires_at`
yourself, and count an empty `expires_at` as "no end date", not as expiring. List the failing
payments apart, first: those members chose to stay. Then split the lapsing ones:

- **Engaged** (seen recently) — a renewal reminder is enough.
- **Dormant** — a personal call. A high-paying member going quiet before renewal is the single
  most recoverable churn signal there is.

Sort each list by revenue and give the **total revenue at risk**. The `membership-growth` skill has
the full renewal play.

**Plan sprawl** is the second pass: plans with no purchases in six months, plans with very few
current members (`active_membership_count` on each plan), and duplicate durations or inconsistent
pricing. Plan sprawl is invisible until members start choosing the wrong plan by mistake. Retiring
a plan is `unpublish-membership-type` once the admin chooses it (see `membership-growth`, Play 5).

## Lens 4 — Isolated members

Members in at least one group stay markedly longer than members in none.

**Gather:** `list-users` for recent joiners (small `per_page`), then `list-user-groups` per member
to find those in no group. Keep this to a genuinely recent cohort — the last 7 days of joiners, not
the whole member base.

Then, for each: read their profile for their headline, current organization and interests, match
against `list-groups` output, and **suggest two specific groups with a reason**. A generic "join a
group" nudge is easy to ignore; "you mentioned product management — the PM Circle and the Founders group are
both active" works.

The first week decides whether a new member becomes a contributor or a lurker, so this lens has a
short shelf life. Run it weekly or not at all.

## Presenting the audit

One table per lens, **exceptions only** — red (act this week) and amber (watch), not every row you
reviewed; give the count of healthy items in the heading. Sorted by severity, capped at about ten
rows, every row ending in an action with a reason and an owner:

```markdown
## Group health — 14 groups reviewed, 9 green, 5 need attention

| | Group | Members | Engaged (30d) | Admin posted | Reason → action | Owner |
|---|---|---|---|---|---|---|
| 🔴 | Class of 2019 | 212 | 4% (was 9%) | No | No leader post in 90d → **reassign leader** | You |
| 🔴 | Berlin Chapter | 8 | 0% | No | Tiny, overlaps Germany group (6 of 8) → **merge** | You |
| 🟠 | Product Circle | 94 | 12% | Yes | Members visit, nobody starts threads → **revive**, starter below | Group admin |
```

Then: what you checked and which data you used (say how "engaged" was measured, for example
distinct post and discussion authors plus members who signed in), what you did **not** check and
why, and the two or three things worth doing this week. Close on the outcome number (for example
"share of members engaged across the 14 groups: 11%"), tagged *Member value*, with a re-check date in
30 days, so the admin can show the audit changed something.

## Rules

- **Recommend, never execute.** Archiving a group, cancelling a membership and messaging a member
  are the admin's calls. Offer to carry each one out after they choose, following
  `hivebrite-getting-started` Step 3 rule 1: show each record and its current → new value, confirm with an
  explicit yes, save the current values to a local backup file before an update (`update-group`),
  and say the change is final (a sent message cannot be taken back, and a cancelled membership the
  member bought with automatic renewal does not renew again until they buy it again).
- **Say what you sampled.** "The 15 largest groups" is honest and useful. Implying full coverage
  when you sampled is what makes an audit unreliable.
- **Deleting is done in the back office.** "Archive" here means unpublish or make inactive. When
  deletion is the right call, recommend it as a back-office step.
- **Do not double-count.** The same member can legitimately appear in the churn lens and the
  renewal lens. Cross-reference and mention it — they are the priority, not a duplicate row.
- **Watch for free-text fields.** Grouping members by a typed organization name has no filter, so it
  means walking profiles. Warn about the cost before starting, and propose a
  narrower scope.
