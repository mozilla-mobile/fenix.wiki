# High-Level Steps

Feature Request ➡️ Prioritization ➡️ UX ➡️ Backlog Grooming ➡️ Sprint ➡️ QA


### **Feature Request**
- A Feature request is submitted (by anyone).
- Feature request goes through triage and is assigned a `Feature:` label and moved to [Feature Backlog](https://github.com/mozilla-mobile/fenix/milestone/14). The triage view may exclude the Feature Backlog milestone. 
- PM will regularly review feature ideas and requests, and assess feature value based on user/market need in order to prioritize and [plan ahead.](https://github.com/orgs/mozilla-mobile/projects/28).

### **Prioritization**
- Features being considered for the upcoming quarter will move to a Feature Backlog Project Board for the current quarter, similar to [this one.](https://github.com/mozilla-mobile/fenix/projects/19) and get a priority label.
- Prioritization will be guided by by market research, user studies, user feedback/reviews, aligning user experience across platforms, our commitment to user privacy, and filling in key feature gaps. 
- Feature priority will be set through Must/Should/Could labels which apply to the quarter, **not** the sprint:
* `Must` Features that the team has committed to delivering in the current quarter. 
* `Should` Features that are important to focus on next, and could address feature gaps, user feedback, new market differentiation, user research, etc.
* `Could` Nice to haves for the quarter (may be a higher priority for next quarter) based on capacity. 
- PM will create user stories and acceptance criteria for all prioritized features. For larger or completely new features, PM will also create a feature brief.

### **UX**
- PM will engage the UX team for consultation, prioritization, and hand off. Feature that require UX work will have a `needs:ux` label.
- UX will follow a feasibility, design, and review process that involves collaboration with Fenix Product and Engineering, as well as UX teams across other products in the organization.
- In progress UX work will be tracked on the **In Design** column in the [**Fenix Sprint Kanban**](https://github.com/mozilla-mobile/fenix/projects/9#card-20095725).
- Once UX mocks are ready for hand-off to engineering, they are added to the Github issue, 'needs:ux` label is removed, and the issue will move to the **Prioritized Backlog** column in the **Fenix Sprint Kanban**.
-Issues requiring strings should have a `needs:strings` label. Copy/content strategist should provide strings.

### **Backlog Grooming**
- Prior to Backlog Grooming, PM will ensure the issues on the **Prioritized Backlog** column all have designs, user stories, and acceptance criteria. Request for probes/KPIs should be reviewed and approved by a data reviewer. 
- During Backlog Grooming, we will review issues in **Prioritized Backlog** to make sure (1) User Stories and Acceptance Criteria are clear, (2) all remaining dependencies are called out, (3) any questions, concerns, or alternative solutions are addressed, and (4) issues that are **ready for eng** are sized. 

### **Sprint**
- During Sprint Planning, Fenix team will move issues from **Prioritized Backlog** to **Sprint Backlog** based on order of priority, sizing, and focus/goal of upcoming release. 
- When a new issue is picked up from the **Sprint Backlog**, it should have a 'in progress' label and move to the **In Progress** Column.
- Once a PR is reviewed and closed, issue will get a `needed:QA` and moved to the **Ready for QA** column.
- The next day Nightly should have the changes so PM/QA can verify.
- Strings are exported for localization.

### **QA**
- QA will watch for and test issues with `needs:QA` label in the **Ready for QA** column.
- Once QA completed, QA will add a note with test results/verification. 
- If acceptance criteria was verified, QA remove the `needed:QA` label, add the 'Approved:QA' label, and close the issue.
- If there are outstanding bugs/work identified, QA remove the `needs:QA` label, and move the issue back to **Sprint Backlog**.
