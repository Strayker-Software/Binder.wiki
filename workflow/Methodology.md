 ## Project's Board Management

Currently there are 7 columns for ticket status:

- "Product Backlog",
- "Ready for Development",
- "Sprint Backlog",
- "In Progress",
- "Ready for Testing",
- "Testing",
- "Done",

Also there are 4 views:

- "Backlog",
- "Sprint Backlog",
- "Non-Sprint Development",
- "Bugs",

"Backlog" view provides info about general state of work, what was added to backlog, what is ready to be implemented and what is already done.

"Sprint Backlog" is configured to show ticket in development's flow in scope of sprints. It can show what is currently in development and in testing during given sprint.

"Non-Sprint Development" provides non-standard view to show tickets flow, when there are no active sprints.

When ticket has been created, automation bot adds it to Product Backlog column. After that, project's management sets ticket's data to fulfill [Definition of Ready](#definition-of-ready) and moves ticket to Ready for Engineering.

From Ready for Engineering column, DevTeam, during Sprint Planning sessions, creates scope for sprint and sets priority for sprint's scope.

When given developer starts work over given ticket, manual moving to In Progress column is required.

After finishing work on ticket, PR should be created. When PR is merged, automation bot will close ticket and move it to Ready for Testing column.

Depending on ticket's ACC/requirements, ticket should be move to In Test column to perform testing of the new value, or directly to Done (always fulfilling [Definition of Done]()).

Quick memo about tickets states in board can also be found in board's ReadMe panel.

### Definition of Ready

General:
- ticket follows [Ticket Types](#ticket-types)
- ticket was created with use of issue template,
- ticket has correct labels assigned,
- ticket is not on "blocked" status,
- ticket is possible to finish in single sprint,

For technical tickets:
- there is sufficient description/screenshot to start work,
- ticket must describe ONLY one element on frontend/single block of code on backend,

For Story tickets:
- There is User Story in the following pattern:

> As a [insert-user-type-here],

> I would like to [description].

- There is at least one Acceptance Critiria,
- Acceptance Critiria is described in the following pattern:

> ACC[insert-number-if-more-acc-exists]:

> Given [work-area]

> When [condition]

> Then [description]

### Definition of Done

- Business requirements are all fulfilled,
- Functional Testing passed (if required by ticket type),
- Code Quality gate on SonarQube is passed (if required by ticket type),
- Code Coverage on SonarQube is at least 70% (if required by ticket type),
- Reviewer approval,
- Updated documentation (if needed),

## Tickets Types

### General Types

There are three main types of tickets currently defined in repo: Bug report, Environment Issue, Feature Request.

For more details regarding content of tickets, refer to issue templates folder in repo.

### Work Description Types

Currently there are two types of ticket descriptions in repo: technical ticket and story ticket.

- Technical ticket requests only to create given component/block of code, description is in technical language,
- Story ticket presents User Story and Acceptance Critiria, describes everything necessary to implement complete feature, but not in technical language-way,