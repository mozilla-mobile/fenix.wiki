# High-Level Steps

|Feature Request| ➡️ |Prioritization| ➡️ |Product Brief/User Story| ➡️ |UX Design| ➡️ |Backlog Grooming| ➡️ |Sprint| ➡️ |QA| ➡️ |Done|
|------|------|------|------|------|------|------|------|------|------|------|------|------|------|------|

# **Feature Request**
- A Feature request is submitted (by anyone).
- Feature request is triaged and assigned the appropriate feature label and moved to [Feature Backlog](https://github.com/mozilla-mobile/fenix/milestone/14)
- PM will regularly review feature ideas and requests, and assess feature value based on user/market need in order to prioritize and plan ahead.

### **Prioritization**
- Features being considered for the upcoming quarter will move to a Feature Backlog Project Board for the current quarter, such as [this one.](https://github.com/mozilla-mobile/fenix/projects/19) and get a priority label.
- Prioritization will be guided by by market research, user studies, user feedback/reviews, aligning user experience across platforms, our commitment to user privacy, and filling in key feature gaps. 
- Features will not have P priorities to avoid confusion - since priority for features and bugs are defined differently. Feature priority will be set through Must/Should/Could labels, and they apply to the quarter not the sprint.
**Must**: Features that the team has committed to delivering in the current quarter. 
**Should**: Features that are important to focus on next, and could address feature gaps, user feedback, new market differentiation, user research, etc.
**Could**: Nice to haves for the quarter (may be a higher priority for next quarter) based on capacity. 

**Product Brief/User Story**
- PM will create user stories and acceptance criteria for all prioritized features. For larger or completely new features, PM will also create a feature brief.
- PM will then engage the UX team for consultation, prioritization, and hand off.

**UX Design** (skipped if no UX is needed)
- UX will follow a feasibility, design, and review process that involves collaboration with UX teams across other products, as well as with Fenix Product and Engineering.
- In progress UX work will be tracked on the **Fenix Sprint Kanban**.
- Once UX mocks are ready for hand-off to engineering, they are added to the Github issue, and the issue will move to the **Prioritized Backlog** column on the **Fenix Sprint Kanban**

**Backlog Grooming**
- PM will ensure the issues on the **Prioritized Backlog** column all have designs, user stories, and acceptance criteria. 
- Request for probes/KPIs should be included, reviewed, and approved by a data reviewer.
- Copy/content strategist should provide strings.
- During Backlog Grooming, team will review all stories/bugs assigned to current sprint first to make sure there are no open questions, then issues in **Prioritized Backlog** are discussed and sized.

**Sprint**
- During Sprint Planning, Fenix team will move issues from **Prioritized Backlog** to **Sprint Backlog** based on order of priority, sizing, and focus of upcoming release. 
- When a new issue is picked up from the **Sprint Backlog**, it should get a 'in progress' label and move to the **In Progress** Column.
- Once a PR is reviewed and closed, issue will get a `needed:QA` and moved to the **Ready for QA** column.
- The next day Nightly should have the changes so PM/QA can verify.
- Strings are exported for localization.

**QA**
- QA will watch for and test issues with `needed:QA` label in the **Ready for QA** column.
- Once QA completed, QA will add a note with test results/verification. 
- If acceptance criteria was verified, QA remove the `needed:QA` label, add the 'Approved:QA' label, and close the issue.
- If there are outstanding bugs/work identified, QA remove the `needed:QA` label, and move the issue back to **Sprint Backlog**.
