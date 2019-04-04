## Important
The Fenix team uses the ZenHub add-on to manage their project. Zenhub overlays additional useful features to the regular Github UI. It allows us to use Epics, estimates (by numbers) and allows to add dependencies and blockers. The tool also works cross-repos making it easy to cross-reference issues as well as assign epics to issues that might rely on other teams and repos. 
This browser add-on tool, when used properly can help, provide a detailed view on progress and remaining work streams and dependencies.

**We ask everyone who works in this repo to install the [browser add-on](https://www.zenhub.com/extension)**.

[Link to Process Doc & Flowchart](https://docs.google.com/document/d/1w_6G4uCfQjyBh0ilQZKz3G-0IvBhzExlg80kaJrBA3c/)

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
* Engineers will label stories as “QA needed” when the ticket is ready to be tested.
* QA will label the story as “QA verified” and close the ticket (which will move it to the “Done” column).
* If a ticket becomes blocked, engineers will label it “blocked” and remove the “in progress” label if applicable.
* Engineers will remove the “blocked” label and re-apply the appropriate label (“in progress,” “QA needed”).


## Github Milestones
- UX Backlog: UX and product make sure this backlog stays up-to-date and complete. It's prioritized by P* labels and organized in a list (highest priority at the top). UX/product should only move an issue into a sprint if the UX task has been t-shirt sized, and assigned to a designer. User story/What/Acceptance criteria should be filled out by either PM or UX.
UX work should ideally always trailing the corresponding eng work by 1-2 sprints (depending on the work). If UX issues are too big, make the main issue into an Epics and create individual issues, reporting back to the epic, and move them into the Milestone x backlog.
- Meta MVPs: This is the list of meta's (epics) that we know will need to be finished, broken down into, for MVP. Metas, when using Zenhub. Issues in this milestone stay and won't be removed, rather closed to see overall progress towards the MVP
- Milestone x backlog: Broken down issues that should have an epic assigned (where applicable), sized and ready for eng. 

How do you know what Meta Eng or UX issues belong to what milestone, use this board to review: https://github.com/orgs/mozilla-mobile/projects/5 or check the "Projects" label inside the individual issue.


## Milestones
- Milestones represent gates needed to deliver the MVP. We currently anticipate 5 milestones until end of June 2019. 
- Milestones cover 2 2-week sprints for the APT team, and 4 1-week sprints for the A/C team.
- The milestone description should include the main purpose and goal of the milestone and what high-level features and functionality should be delivered at the end
- A demo is suggested at the end of the second milestone sprint

## Templates
- Use [Epic templates](https://github.com/mozilla-mobile/fenix/issues/new?template=--epic.md) for creating meta feature issues

## Open Questions
- should we continue to use MVP board (projects)? Yes
- should we move to numeric estimates via Zenhub? 
* Numeric estimates will be applied to all issues and metas (for an accurate burndown)
* Size labels will only apply to engineering work (to help with sprint planning)
