---
name: community-impact-review
description: Set a Hivebrite community's goals for the quarter with one number each and today's value, check them again later from the admin's check-in notes, and build a value summary for leadership or a customer review in three areas (organization outcome, admin gain, member value). Use when the user asks "what did the community achieve", for a quarterly or annual review, an impact or value report, a board or leadership report, results for a business review, to set this quarter's goals, or brings back a check-in note.
metadata:
  category: Engage and grow
---

# Community impact review

**Group admins:** call `get-me` before the first read; when it answers `admin_type: "group"`, a
group admin can set and check goals for their own groups, from what their group rights open; every
number is "in your groups". Community-wide goals (members, renewals, donations) come from a
community admin. Never retry a refused call or reach the same data through another tool.

The other skills each move one number. This skill sets the few numbers that matter for the
quarter, measures them again later, and turns them into the summary an admin puts in front of their
board, their leadership or a customer review. It reads only: it creates, changes and sends nothing.
Answer in the names the admin sees (members, groups, opportunities, email campaigns), not the
tools' technical names. The shared rule is in `hivebrite-getting-started` ("Outcome first, then
proof"); this skill is where its check-in notes come back.

Confirm the community with `get-mcp-context` first, and note `server_time`: every window below is
counted from it.

## Play 1 — Set the quarter's goals

1. **Ask the question:** *"What are you trying to achieve this quarter, for your organization and
   for your members?"* If the admin is unsure, suggest two or three outcomes from what the
   community uses: a community with paid memberships suggests renewals; donation campaigns, funds
   raised against the goal; mentoring programs, completed matches; an opportunities board,
   opportunities filled; a small admin team, hours saved.
2. **Keep two or three goals**, one number each, the one the admin would show their board. For
   each, agree the source and the period, and how it is measured, the way the skill that owns it
   does:

   | Area | Number | Measured as in |
   |---|---|---|
   | Organization outcome | Renewal rate and membership revenue kept | `membership-growth` |
   | Organization outcome | Funds raised against the goal, returning donors | `donation-campaigns` |
   | Organization outcome | Revenue through the community against its cost | `finance-and-reconciliation` |
   | Admin gain | Admin hours saved (recorded actions through the assistant × agreed minutes each) | `governance-and-audit` (needs the Audit log add-on) |
   | Member value | Members back after six months away, members moving from dormant to engaged | `boost-engagement`, `member-segmentation` |
   | Member value | Matches that completed, and the result for the mentee | `mentoring-programs` |
   | Member value | Opportunities filled, member-to-member hires | `careers-and-opportunities` |
   | Member value | Days from joining to a first meaningful action | `member-onboarding` |

   A number the tools cannot measure (a mentee's result, a filled job) is agreed as the closest one
   they can, with how the rest is collected (asking the poster, a profile field), and said so.
3. **Record today's value** of each, with the query used, so the next measure is identical. Counts
   come from a filtered `pagination.total` with `per_page: 1`, never from the length of a page.
4. **Give the admin one check-in note** for the quarter: each goal, its number, the source and
   query, today's value and the check-in date. Save it as a local file when files can be saved;
   otherwise show it as a block to keep.
5. **Point each goal to its skill** for the actions that move it ("renewals at risk this month:
   `membership-growth`, Play 1").

## Play 2 — The check-in

The admin comes back with one or more check-in notes, from this skill or any other.

1. **Read each note** and measure its number again with the same source, query and period. If the
   note has no query, measure it the way the owning skill does and say the method may differ. If
   it relies on a saved cohort file that is gone, say the number cannot be measured the same way,
   ask for the file, and give a labelled proxy at most: never rebuild a past cohort from
   `last_seen_at`, which holds only the latest sign-in.
   For renewals, a membership that renewed during the period no longer expires in it: its
   `expires_at` has moved on a period. Members due in the period are those whose `expires_at` is
   still in it (not renewed) plus those whose `expires_at` is one period later and whose
   `updated_at` falls in it (`updated_at` also moves on a cancellation or an edit, so say this part
   is an indication).
2. **For each number:** its area (*Organization outcome*, *Admin gain* or *Member value*, from the
   table in Play 1; always name it), starting value, today's value, the change, and what likely moved it: the
   plays run since (from the notes, or from the audit log with the Audit log add-on). Say "not
   evidenced" where nothing links an action to the change, rather than claiming it.
3. **Decide per goal:** on track, keep going; behind, one action and the skill that does it;
   reached, set the next level or retire the goal.
4. **End the answer with the next check-in note itself**, as a quoted block, with today's values
   as the new starting point: the admin keeps the note, so a file path alone is not enough (save it
   as a local file too when files can be saved). A cohort goal gets
   its next cohort, defined the same way as of today (for example members away six months or more
   on today's date), with its count; save its ids as the note did, without asking first.

## Play 3 — The value summary

For leadership, a board or the customer review with the account manager. Build it from the
check-in (Play 2), not from a fresh list of activity.

- **Lead with the outcomes**, grouped by area:
  - *Organization outcome*: revenue, retention, funds raised.
  - *Admin gain*: time or effort saved for the team running the community.
  - *Member value*: what members got: connections, jobs, learning, support. Each line: the number,
  the starting value, today's value, the period, the source.
- **Then the signals**, one short line: posts, event registrations, campaign opens. They show that
  things are moving; they are never the headline.
- **Then what is not proven**: goals with no starting value, numbers the tools cannot measure, and
  what would make them measurable next quarter (a custom field, see
  `custom-fields-and-data-model`; a question to posters).
- **End on the next quarter**: two or three actions, each with the skill that does it and the
  number it should move.

Write it for the audience: for the admin, terse with the queries; for leadership, narrative with no
internal ids. Never call a result "achieved", "up" or "better" without the two values behind it.

## Pitfalls

- **No starting value, no change.** A number first measured today is a starting point, not a
  result. Say so and set the check-in.
- **Same query, same period.** A count measured with a different filter or window is not
  comparable: re-measure the starting value the new way, or say the change is indicative.
- **Missing data is said, not filled.** Views, auto-renewal status and mentee results may not be
  returned; name what was used instead.
- **Rankings and counts exclude admins and staff** wherever they would inflate a member figure.
- **Budget the calls.** One small, filtered call per number (`per_page: 1` for counts); the
  owning skills list the exact calls.
