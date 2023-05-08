# Agile Overview

WDCC structures all project teams as agile scrum teams, with slight variations
to the scrum methodology to work in a university context.

# Sprints
Sprint cycle length: 2 weeks
### First week
- Monday 6-8pm:

# Tickets and Responsibilities
> Taken from [Agile Ground Rules](https://serena-lau.notion.site/Agile-Ground-Rules-51b14ba60d1b44c6af598ea498ad8b63)
## Responsibilities

- Please ensure that anything you work on has a GitHub board ticket created before you begin working on it - especially before you make any commits!
- Everyone is responsible for moving their own tickets as they progress with the ticket task
    - **To Do:** Ticket has not been started yet
    - **In Progress:** Ticket is being worked on
    - **Waiting Test:** ACs have been completed and PR is open for reviews
    - **Under Test:** PR has been reviewed and merged, and ticket ACs are being manually tested
    - **Resolved:** All testing has passed and verifies ACs have been successfully implemented

## GitHub Tickets

- **User story:**
    - This should be a SMALL task related to one of the Epics
    - Acceptance Criteria to describe exactly what is required for this ticket to be resolved
    - Set Parent to the feature it is related to and any other parent user stories
    - Set any other related user stories
- **Bug:**
    - An issue with the application discovered while testing a specific user story ticket that has not yet been resolved
    - Create bug ticket as child of the related user story
- **Defect:**
    - An issue with the application related to user story tickets that have already been resolved
    - Set Parent to the user story it is related to

## Ticket Life Cycle
A high-level overview of a ticket's life cycle from start to finish.

1. Ticket is created by the PM and added to the project backlog.
2. Ticket is reviewed and estimated by the team, pulled into the current sprint, and assigned to a developer.
3. The developer creates a branch for the ticket and begins implementation. Dev changes are continuously pushed to this branch.
4. After implementation and testing is complete and all required changes are on the branch, the developer creates a Pull Request on the GitHub web interface.
5. Tech Lead + other developers review the ticket, and changes are requested and made if necessary.
6. Once the review process is complete, Tech Lead merges this Pull Request into the main branch, and the ticket is closed.


### --> Next
Take a look at the project's [milestones](https://github.com/UoaWDCC/wdcc-clubs-mem-checker/wiki/Milestones)