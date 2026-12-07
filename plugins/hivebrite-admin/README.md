# Hivebrite admin skills

Skills for community admins who run their Hivebrite community through an AI assistant connected to
the **Hivebrite Admin** connector. The connector gives the assistant the tools; these skills teach
it how to use them well: which tool answers which question, how to count members correctly, which
calls look successful but change nothing, and when to stop and ask before writing to live data.

| Skill | Use it to |
|---|---|
| [`hivebrite-getting-started`](skills/hivebrite-getting-started/SKILL.md) | confirm which community and account you are connected as, and find the right tool for a goal |
| [`community-briefing`](skills/community-briefing/SKILL.md) | get a weekly or monthly view: top content, new members, upcoming events, pending approvals |
| [`community-health-audit`](skills/community-health-audit/SKILL.md) | triage dormant groups, members drifting away and memberships about to lapse |
| [`community-impact-review`](skills/community-impact-review/SKILL.md) | set quarterly goals with one number each, check them later, and summarize the value for leadership |
| [`member-segmentation`](skills/member-segmentation/SKILL.md) | find exactly the right set of members and count them correctly |
| [`member-onboarding`](skills/member-onboarding/SKILL.md) | clear join requests, rescue members who never activated, and welcome newcomers |
| [`member-data-operations`](skills/member-data-operations/SKILL.md) | import and update members in bulk from a spreadsheet or CRM export |
| [`member-recognition`](skills/member-recognition/SKILL.md) | find the people carrying the community and recognize them |
| [`boost-engagement`](skills/boost-engagement/SKILL.md) | lift participation: amplify top content, restart quiet groups, win back former champions |
| [`group-management`](skills/group-management/SKILL.md) | audit groups, find leaderless or dormant ones, and place members in the right groups |
| [`event-lifecycle`](skills/event-lifecycle/SKILL.md) | run an event end to end, from draft to attendance reconciliation |
| [`comms-and-campaigns`](skills/comms-and-campaigns/SKILL.md) | draft email campaigns, push notifications and updates to event participants |
| [`content-and-translation`](skills/content-and-translation/SKILL.md) | create and maintain news, pages, posts and Media center entries, and translate them |
| [`content-moderation`](skills/content-moderation/SKILL.md) | review comments and discussions, and work the approval queue |
| [`files-and-content-migration`](skills/files-and-content-migration/SKILL.md) | attach files and images, and copy content with its files between communities |
| [`custom-fields-and-data-model`](skills/custom-fields-and-data-model/SKILL.md) | discover the profile fields, custom fields and reference lists your community uses |
| [`membership-growth`](skills/membership-growth/SKILL.md) | catch members lapsing before renewal and find free members worth upgrading |
| [`donation-campaigns`](skills/donation-campaigns/SKILL.md) | track campaigns against goal and find donors worth re-engaging |
| [`finance-and-reconciliation`](skills/finance-and-reconciliation/SKILL.md) | reconcile receipts, unpaid payments and outside Hivebrite transactions |
| [`mentoring-programs`](skills/mentoring-programs/SKILL.md) | spot stalled matches, clear the unmatched backlog and recruit mentors |
| [`careers-and-opportunities`](skills/careers-and-opportunities/SKILL.md) | keep the opportunities board, projects and organization directory current |
| [`governance-and-audit`](skills/governance-and-audit/SKILL.md) | answer who did what and when, who holds which permissions, and what was deleted |

## Requirements

- The **Hivebrite Admin** connector, connected to your community. Its address is your community's
  address followed by `/mcp/admin`, for example `https://yourcommunity.hivebrite.com/mcp/admin`. You
  sign in with your admin account; the assistant can only do what your admin permissions allow.
  If your community doesn't offer the connector yet, contact Hivebrite support.
- For actions you take as yourself (posting, commenting, reacting, voting), the **Hivebrite User**
  connector for the same community, at `/mcp/user`, signed in with your own member login. The skills
  tell you when a request needs it.
- An assistant that supports remote MCP connectors and Agent Skills.

Try the skills on a sandbox community first. They show what they will change and ask before every
write to live data, but changes made through the connector are real.

## Install

```
/plugin marketplace add Hivebrite/agent-skills          # Claude Code and Claude Cowork
/plugin install hivebrite-admin@hivebrite

codex plugin marketplace add Hivebrite/agent-skills     # Codex, then /plugins
```

The [main README](../../README.md#install) has the steps for every other assistant, including
claude.ai, where you upload the skill folders from the plugin's release zip.

Then ask, for example:

> Give me a weekly briefing: top 3 feed posts this week by reactions and comments, new members who joined this week, events in the next 7 days, anything pending my approval, and the biggest engagement riser this week.

> List members whose paid membership expires in the next 30 days and don't have auto-renewal enabled. For each, show their plan name, price, and last login date.

The [prompt library](https://support.hivebrite.com/hc/en-us/articles/28771152290076-Prompt-library-for-the-Hivebrite-Admin-MCP)
has many more.

## Privacy

The skills are instructions only: they contain no code that runs on your computer and send nothing
anywhere themselves. Your assistant reads and changes your community's data through the connector,
with your admin permissions, and your assistant provider processes what it reads under its own
terms. Hivebrite's [privacy policy](https://hivebrite.io/privacy-policy/) covers the connector.

## Documentation and support

- Prompt library: [Prompt library for the Hivebrite Admin MCP](https://support.hivebrite.com/hc/en-us/articles/28771152290076-Prompt-library-for-the-Hivebrite-Admin-MCP)
- Questions and problems: open a ticket at [support.hivebrite.com](https://support.hivebrite.com).
  Issues on this repository are not monitored.

## License

[MIT](../../LICENSE)
