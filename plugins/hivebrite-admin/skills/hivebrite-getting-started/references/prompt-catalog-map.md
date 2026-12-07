# Prompt library → skill map

Hivebrite publishes a [prompt library for the Admin MCP](https://support.hivebrite.com/hc/en-us/articles/28771152290076-Prompt-library-for-the-Hivebrite-Admin-MCP)
— around 55 validated prompts across nine outcome categories. This plugin turns each of those
categories into a skill, so an admin gets the workflow rather than a prompt to copy.

**How they fit together:** each prompt is a good single request. A skill adds the workflow around
it: the outcome it should move (asked first, measured again at the end), the call budget, the
order of steps, the points to check, and the follow-through.

## The nine categories

| # | Prompt library category | Skill | What the skill adds beyond the prompts |
|---|---|---|---|
| 1 | **Community intelligence** | `community-briefing` | Progress on the admin's goal first, then blocking items; a strict call budget and correct counting |
| 2 | **Grow membership** | `membership-growth` | The `is_recurring` filter that separates real churn risk from members who auto-renew; the warning that cancelling stops renewal, not access |
| 3 | **Boost engagement** | `boost-engagement` | Reading the engagement score's actual composition before presenting a ranking; diagnostic plays from distinct signals, each measured as members moving from dormant to engaged |
| 4 | **Reduce churn** | `community-health-audit` + `membership-growth` | Two-window rank comparison to find *fallen* champions rather than members who were never engaged |
| 5 | **Run events** | `event-lifecycle` | Full lifecycle ordering, the publish-validation rule, and the two attendance vocabularies |
| 6 | **Mentoring and programs** | `mentoring-programs` | Profile ids kept apart from member ids; clear about which session data the tools return |
| 7 | **Donations and giving** | `donation-campaigns` | Fund totals from gifts; mass recurring cancellation; currency discipline |
| 8 | **Group management** | `group-management` | `member_count` on every group, `list-group-members` per group, and the welcome email `add-group-members` sends by default |
| 9 | **Comms and outreach** | `comms-and-campaigns` | Says *first* how the send goes out, reuses or creates the user list it goes to, and keeps `notify-user` for what it is (an invitation email, not a message) |

## Skills beyond the prompt library

These cover needs that come from the tools themselves rather than from a prompt category:

| Skill | Why it exists |
|---|---|
| `hivebrite-getting-started` | A starting point: which connector and tool fit a goal, across 317 admin tools (122 on the User MCP), for admins new to AI assistants. |
| `member-segmentation` | The `advanced_search_query` grammar behind most member questions, and the correct way to count activated members. |
| `member-recognition` | Draws on categories 1 and 3 and spans both connectors: find with Admin, thank with User. |
| `content-and-translation` | Multilingual content: translating news, events and pages in place, and checking coverage, where a missing language shows the default one. |
| `governance-and-audit` | Answers "what has the assistant done in my community?", with the Audit log add-on. |

## Prompts whose last step is in the back office

An admin who has read the prompt library may ask for these. The assistant does what the tools
cover and says up front which step is finished in the back office:

| Prompt shape | What the back office does |
|---|---|
| "Audit which pages have a French version" | Custom pages: a missing language shows the default one. News and events can be checked one by one with `include_all_locales: true` |
| "Bulk upload these files to the Media center" | Nothing, with code execution (`presign-upload` per file, then `bulk-create-media-files`, 100 per call); without it, the assistant adds links and the files are uploaded in the back office |
| "% of mentees with at least one session" | Mentoring session reports |
| Anything asking to **delete** | Deletion, by design: the tools offer no delete (apart from `remove-trusted-external-domain`), so nothing is removed in bulk by mistake |

"Add these registrants, don't send confirmation emails" now completes: `create-event-rsvp`,
`bulk-create-event-rsvps` and `create-event-booking` send no confirmation email unless you set
`send_confirmation_email: true`.

## Keeping this current

When the prompt library gains a category, add or extend a skill rather than appending prompts to an
existing one: the value is in the workflow. When the tools gain a capability listed above, update the
affected skill *and* `mcp-capability-map.md` in the same change.
