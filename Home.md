Welcome to the book-reading-club wiki!

## GitHub-ready MVP backlog

Create one GitHub issue per story. Keep each issue small enough to implement and review in one pull request.

### Epic: App foundation and accounts

- **US-01 — Set up the app skeleton** · P0 · `feature/us-01-app-foundation`
As a developer, I want a working frontend and API skeleton so the team can build features on a consistent foundation.
**Done when:** the app runs locally from documented steps; frontend can reach the API; configuration is read from environment variables; a health check succeeds.
- **US-02 — Sign up and sign in** · P0 · `feature/us-02-auth`
As a reader, I want to create an account and sign in so my clubs and activity are associated with me.
**Done when:** a user can sign up, sign in, and sign out; protected screens require authentication; a user profile is created or retrieved after sign-in.

### Epic: Clubs and membership

- **US-03 — Create a club** · P0 · `feature/us-03-create-club`
As a reader, I want to create a club with a name and description so I can organize a reading group.
**Done when:** an authenticated user can create a club; the creator becomes its owner; the club appears in their club list.
- **US-04 — Invite members** · P0 · `feature/us-04-invite-members`
As a club owner, I want to invite readers so they can join my club.
**Done when:** an owner can create and share an invite; an authenticated invitee can join; invalid or expired invites are rejected; duplicate membership is prevented.
- **US-05 — View club members** · P1 · `feature/us-05-club-members`
As a club member, I want to see who belongs to my club so I know who I’m reading with.
**Done when:** the club page shows its members; owner and member roles are visible; non-members cannot view member-only club content.

### Epic: Books and reading progress

- **US-06 — Add a book to a club** · P0 · `feature/us-06-add-book`
As a club member, I want to add a book to our club’s shelf so the group can consider or discuss it.
**Done when:** a member can add a book with its title and author; the book appears on the club shelf; required fields are validated.
- **US-07 — Choose the club read** · P0 · `feature/us-07-current-read`
As a club owner, I want to mark a book as the current or upcoming read so everyone knows what we’re reading.
**Done when:** an owner can set a book’s status and optional dates; the current read is clearly shown; a club has no more than one current read.
- **US-08 — Update reading progress** · P1 · `feature/us-08-reading-progress`
As a member, I want to update my progress so I can keep track of how far I’ve read.
**Done when:** a member can record progress for the current read; progress is associated with that member and book; invalid values are rejected.

### Epic: Discussion and meetups

- **US-09 — Post discussion questions and comments** · P1 · `feature/us-09-discussions`
As a club member, I want to post a question and comment on discussions so we can share thoughts about a book.
**Done when:** members can create a discussion and add comments; posts show their author and time; non-members cannot post to the club.
- **US-10 — Schedule a club meeting** · P1 · `feature/us-10-meetings`
As a club owner, I want to schedule a meeting so members know when to meet.
**Done when:** an owner can add a meeting with a title, date/time, and optional location or link; members can see upcoming meetings; invalid dates are rejected.

### Epic: Release readiness

- **US-11 — Deploy the MVP** · P1 · `feature/us-11-deploy-mvp`
As a team, we want a staging deployment so we can test the MVP outside local development.
**Done when:** frontend and API deploy to the chosen AWS environments; secrets are not committed to GitHub; deployment steps are documented.
- **US-12 — Add core tests and access checks** · P1 · `feature/us-12-tests-access`
As a team, we want automated checks for core flows and permissions so changes are safer to release.
**Done when:** CI runs tests and linting on pull requests; core club, book, and discussion flows have tests; unauthorized access is covered by tests.

### Suggested GitHub setup

- **Project board columns:** Backlog → Ready → In progress → In review → Done.
- **Labels:** `epic: foundation`, `epic: clubs`, `epic: reading`, `epic: discussion`, `epic: release`; plus `priority: P0`, `priority: P1`, `frontend`, `backend`, and `blocked`.
- **Branch convention:** use the branch name shown on each story, create it from `main`, and open a pull request back to `main`. Keep secrets and personal credentials out of branches and commits.
- **Starting order:** US-01 → US-02 → US-03 → US-04 → US-06 → US-07. Then take P1 stories as capacity allows