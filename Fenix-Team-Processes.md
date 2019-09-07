## Important
The Fenix team uses the ZenHub add-on to manage their project. Zenhub overlays additional useful features to the regular Github UI. It allows us to use Epics, estimates (by numbers) and allows to add dependencies and blockers. The tool also works cross-repos making it easy to cross-reference issues as well as assign epics to issues that might rely on other teams and repos. 
This browser add-on tool, when used properly can help, provide a detailed view on progress and remaining work streams and dependencies.

**We ask everyone who works in this repo to install the [browser add-on](https://www.zenhub.com/extension)**.

[Link to Process Doc & Flowchart](https://docs.google.com/document/d/1w_6G4uCfQjyBh0ilQZKz3G-0IvBhzExlg80kaJrBA3c/)

## Communication channels
We have a variety of communication channels for internal dev, and best practices are [documented here](https://docs.google.com/document/d/1Qr-uVqbTO9mGGCvF1IW0s0OM2Cdkr2UYwCzrIzqVdnA/edit#).

## Triage
* During Triage meetings, review all new issues (bugs and enhancement requests) to determine whether they should be addressed in MVP or added to backlog:
* Add priority (P1/P2 consider for MVP. P3 pushout)
* Move bugs to Bugs milestone. 
* After triage, Product Team reviews all of the P1/P2 enhancement request items, and:
* Make into User story (set as an Epic and provide User Story details in preparation for backlog grooming).
* Assign to MVP backlog as appropriate.

## Sprint Planning
### Sprint pre-planning:
* Build sprint plan based on what is ready (UX/dependencies), priority, and complexity.
* Add selected user stories to sprint milestone up to capacity.

### During Sprint Planning:
* Review all stories/bugs assigned to sprint to make sure there are no open questions.
* Size stories as needed.
* Create engineering tasks for each story in sprint.

## Backlog Grooming
* During Backlog Grooming, review and size all user stories assigned to an MVP Backlog that have not been sized.

## During Sprint
* Engineers will label stories as “in progress” as they work begin work on them, and assign story to themselves.
* IF a user story has a UX component that needs review, when it is ready for review, engineer will label story as “UX Review Needed”, and will @mention the designer in the user story.
* When a PR has been merged in, the Merger will add the Milestone this code will ship in to the issue. (Careful around soft code freeze! The release may have already been cut, which affects the current milestone.)
* Engineers will label stories as “QA needed” when the ticket is ready to be tested.
* QA will label the story as “QA verified” and close the ticket (which will move it to the “Done” column).
* If a ticket becomes blocked, engineers will label it “blocked” and remove the “in progress” label if applicable.
* Engineers will remove the “blocked” label and re-apply the appropriate label (“in progress,” “QA needed”).


## Templates
- We've created templates for new issues with instruction on how to fill them out based on their request/nature [here](https://github.com/mozilla-mobile/fenix/issues/new/choose)


## Open Questions
* Numeric estimates will be applied to all issues and metas (for an accurate burndown)
* Size labels will only apply to engineering work (to help with sprint planning)
