# Changelog

### 1.4.2

- **Events** (`event-lifecycle`): when a member is not registered, the answer now includes their
  attendance at similar events. Asking whether a person is registered now opens this skill.
- **Engagement** (`boost-engagement`): the outcome comes first in the answer.
- **Impact reviews** (`community-impact-review`): the next check-in note is shown in the answer, and
  members who already renewed are counted among those who were due.
- **Recognition** (`member-recognition`): thank-you drafts say only what the data shows.

### 1.4.1

- **Email campaigns** (`comms-and-campaigns`): a campaign can be filed under an email category from
  the assistant, and image links read from the community are kept out of campaign content.
- **Custom pages** (`content-and-translation`): `url` and `owner_id` to send, how to hide a page
  from the menu, and how to keep an embedded frame at the right size.
- **Group directories** (`group-management`): hide a member from one group's directory, the back
  office settings for who it shows, a check for second accounts before adding someone, and where to read a
  group's welcome email.
- **Getting started**: the help center is checked before saying something cannot be done.

### 1.4.0

- **Approvals** (`content-moderation`, `member-onboarding`, `governance-and-audit`,
  `community-briefing`): pending requests are listed by default and can be filtered by status or
  searched. A request can be archived, and its email sent again. Approving or rejecting sends an
  email only when the admin chooses the default or a custom message.
- **Requests to join a group** (`group-management`, `content-moderation`, `community-briefing`):
  the requests to join a group are listed, then approved, rejected or archived one at a time.
- **Clusters** (`custom-fields-and-data-model`, `member-data-operations`): clusters are listed with
  their member counts and whether each one is the default, read one at a time, created and
  renamed.

### 1.3.0

- **Projects** (`careers-and-opportunities`): projects are listed with filters (network or group
  projects, groups, owners, industries, business stage, recent changes, words in the text), created
  for a member with or without a notification, and updated field by field. Team members are added
  at once without an email, or invited; their role can be changed. Projects can be exported to
  Excel.
- **Project form** (`custom-fields-and-data-model`): the project custom fields can be listed,
  created and changed, and the Projects settings (the tab in the member menu, comments, section
  titles, built-in fields) read and changed. The currencies and funding round types a project can
  use are listed.
- **Groups** (`group-management`, `member-onboarding`, `member-recognition`): the members of every
  group are read in one list, filtered by group, status and recent changes. Members are placed in
  a group one group at a time.
- **Payment accounts** (`finance-and-reconciliation`, `event-lifecycle`): each account shows its
  payment provider and the groups that can use it, and a group's accounts can be listed.
- **Journeys** (capability map): journeys can be created, changed, published and unpublished, and
  journey categories listed, created, renamed and reordered.
- `hivebrite-getting-started` gives the current tool counts: 401 on the Admin MCP, 144 on the User MCP.

### 1.2.0

- **Group admins** (`hivebrite-getting-started`): admins of one or more groups can use the Admin
  connector once a community admin gives them the **Use the MCP** permission. At the start of a
  session the assistant checks whether you manage groups or the whole community, and works within
  your groups: lists show your groups only and every count says "in your groups". When a task
  belongs to the community's admins, or needs a group right you don't hold, the assistant says which
  one and suggests asking a community admin.
- The capability map lists, module by module, the group right that opens each module and what stays
  with the community's admins.
- The skills whose plays are community-wide (briefing, health audit, impact review, segmentation,
  member data, onboarding, recognition, comms, donations, finance, governance, events, content) say
  at the start what a group admin can do with them.
- Who can sign in: admins who hold the **Use the MCP** permission, community and group admins alike.

### 1.1.0

- **Opportunities** (`careers-and-opportunities`): the board is read with server-side filters
  (open or expired, status, poster type, category, group, location, text), with its totals in one
  call; expired listings can be renewed; listings, categories, custom fields and settings can be
  reviewed, and exports prepared for a report. New listings publish at once, with or without a
  notification to members. Editing, approving and closing a listing are done in the back office.
- **Memberships** (`membership-growth`, `finance-and-reconciliation`): members' memberships can be
  listed by status, added, given a new end date, cancelled, renewed or ended today, with each
  member's price and amount paid. Renewal risk flags failing renewal payments and checks each plan's
  reminder emails; the plan audit reads each plan's current member count and can take a plan off
  sale. Plans, the memberships page and checkout settings, and exports have their own sections.
  Cash and cheque payments are recorded on a membership and can be listed back.
- **Mentoring** (`mentoring-programs`): mentors, mentees and matches are managed per program
  (enrol, accept, pause, end, decline a mentor; accept, decline, end and reopen a match). New plays
  review applications, create up to 500 matches at once or import past ones, and edit a program's
  automatic emails. Recruiting starts from the members who can be enrolled. Members are emailed
  unless the admin chooses otherwise.
- **Donations** (`donation-campaigns`): points to the campaigns offered at membership checkout.
- **Custom fields** (`custom-fields-and-data-model`): opportunity custom fields and mentoring
  sign-up questions point to their own tools.

### 1.0.0

First release.

- 22 skills for community admins, through the Hivebrite Admin connector: briefings and health audits,
  member segmentation, onboarding and imports, events from draft to attendance, groups, email
  campaigns and notifications, content and translation, moderation, memberships, donations,
  mentoring, careers and opportunities, finance reconciliation, and audit.
- Actions you take as yourself, such as posting, commenting, reacting or replying to an event, go
  through the Hivebrite User connector under your own member account.
- Nothing is published, sent, booked or changed in bulk without a dry run and your confirmation.
- Changes to many records use the bulk tools, planned and confirmed in batches.
