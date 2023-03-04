## DevTeam's Agile Workflow

DevTeam in Strayker Software responsible for Binder is working in Scrumban framework.

Scrumban config for this project:

- sprint length: 14 days,
- max tickets per dev on single sprint: 5,
- max tickets on "In Progress" status on board: 2 \* current amount of devs,
- ticket priority: currently specified by management, will change in future to estimation poker,
- project's ceremonies: currently Daily, Planning, Refinement and Retrospective,
- publicity of ceremonies: private, only for DevTeam's members on Discord, 

## Project's Board Management

Currently there are 7 columns for ticket status:

- "Product Backlog",
- "Ready for Engineering",
- "Sprint Backlog",
- "In Progress",
- "Ready for Testing",
- "In Test",
- "Done",

When ticket has been created, automation bot adds it to Product Backlog column. After that, project's management sets ticket's data to fulfill [Definition of Ready](#definition-of-ready) and moves ticket to Ready for Engineering.

From Ready for Engineering column, DevTeam, during Sprint Planning sessions, creates scope for sprint and sets priority for sprint's scope.

When given developer starts work over given ticket, manual moving to In Progress column is required.

After finishing work on ticket, PR should be created. When PR is merged, automation bot will close ticket and move it to Ready for Testing column.

Depending on ticket's ACC/requirements, ticket should be move to In Test column to perform testing of the new value, or directly to Done (always fulfilling [Definition of Done]()).

Quick memo about tickets flow in board can also be found in board's ReadMe panel.

### Definition of Ready

### Definition of Done

## Tickets Types