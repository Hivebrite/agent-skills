# Changelog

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
