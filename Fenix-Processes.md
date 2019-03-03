## Important
The Fenix team uses the ZenHub add-on to manage their project. Zenhub overlays additional useful features to the regular Github UI. It allows us to use Epics, estimates (by numbers) and allows to add dependencies and blockers. The tool also works cross-repos making it easy to cross-reference issues as well as assign epics to issues that might rely on other teams and repos. 
This browser add-on tool, when used properly can help, provide a detailed view on progress and remaining work streams and dependencies.

**We ask everyone who works in this repo to install the [browser add-on](https://www.zenhub.com/extension)**.

## Triage
- Review incoming [issues](https://github.com/mozilla-mobile/fenix/issues?q=is%3Aopen+is%3Aissue+no%3Amilestone) that have not been assigned to a Github Milestone.
- During triage, issues will stay either in the list because more info / follow-up is needed, or the ticket will be assigned a milestone, prioritized and sized (where possible). The issue can land in the current sprint if it's a P0 bug, or can be moved into a sprint milestone or goes into another milestone.

## Sprint Planning
- Friday at the end of every 2 week sprint
- Fill up upcoming sprint milestone with UX and Eng issues that are "ready" to be picked up. That means they need to be sized, have all the information / user stories necessary, an assignee (if possible), and the assumption that assigned UX and Eng resource will actively work on Eng tickets together (UX to provide feedback and assets where needed).
- We will pick issues from both backlogs (UX and Eng) to make sure all work is being tracked

## Backlog Grooming
- Friday at the half-way point of each sprint 
- Go through UX and Eng backlog individually, discuss completeness of issue, questions etc. before running sizing poker on issue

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
