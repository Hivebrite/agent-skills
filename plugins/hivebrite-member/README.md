# Hivebrite member skills

Skills for members of a Hivebrite community who use an AI assistant connected to the
**Hivebrite User** connector. The connector gives the assistant the tools; these skills teach it to
act as you, within what you can see in your community, and to confirm every post, comment, vote or
application with you before sending it.

| Skill | Use it to |
|---|---|
| [`my-community-digest`](skills/my-community-digest/SKILL.md) | catch up on what is new: news, posts, stories, forums, upcoming events and your groups |
| [`find-in-my-community`](skills/find-in-my-community/SKILL.md) | find a group, a member, a document or a file |
| [`engage-in-my-community`](skills/engage-in-my-community/SKILL.md) | post, comment, react, reply, share a story, vote in a poll, join a group, or save something for later |
| [`my-events`](skills/my-events/SKILL.md) | see what is coming up, sign up or join a waiting list, and check your bookings |
| [`my-career-network`](skills/my-career-network/SKILL.md) | look for jobs, internships and projects, and find members working in a field |
| [`my-profile-and-settings`](skills/my-profile-and-settings/SKILL.md) | update your profile, jobs and education, and choose your notifications and privacy |

## Requirements

- The **Hivebrite User** connector, connected to your community. Its address is your community's
  address followed by `/mcp/user`, for example `https://yourcommunity.hivebrite.com/mcp/user`. You
  sign in with your own member login, and the assistant sees and does only what you can on the
  community site. If your community doesn't offer the connector, ask its admins.
- An assistant that supports remote MCP connectors and Agent Skills.

## Install

```
/plugin marketplace add Hivebrite/agent-skills          # Claude Code and Claude Cowork
/plugin install hivebrite-member@hivebrite

codex plugin marketplace add Hivebrite/agent-skills     # Codex, then /plugins
```

The [main README](../../README.md#install) has the steps for every other assistant, including
claude.ai, where you upload the skill folders from the plugin's release zip.

Then ask, for example:

> What's new in my community since last week?

> Which events are coming up this month, and who from my groups is going?

## Privacy

The skills are instructions only: they contain no code that runs on your computer and send nothing
anywhere themselves. Your assistant reads your community's content through the connector, as you,
and your assistant provider processes what it reads under its own terms. Hivebrite's
[privacy policy](https://hivebrite.io/privacy-policy/) covers the connector.

## Documentation and support

Questions and problems: contact your community's admins, or open a ticket at
[support.hivebrite.com](https://support.hivebrite.com). Issues on this repository are not monitored.

## License

[MIT](../../LICENSE)
