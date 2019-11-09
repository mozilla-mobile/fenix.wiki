# High-Level Steps

Feature Request ➡️ Prioritization ➡️ UX ➡️ Backlog Grooming ➡️ Sprint ➡️ QA


### **Feature Request**
- A Feature request is submitted (by anyone).
- Feature request goes through triage and is assigned a `🌟 feature request` label. The triage view may exclude the Feature Backlog milestone. 
- PM will regularly review feature ideas and requests, and assess based on user/market need in order to prioritize and [plan ahead](https://github.com/orgs/mozilla-mobile/projects/28).

### **Prioritization**
- Features being considered for the upcoming quarter will move to a Feature Backlog Project Board for the current quarter, similar to [this one.](https://github.com/mozilla-mobile/fenix/projects/19) and get a priority label. Prioritization will be guided by by market research, user studies, user feedback/reviews, aligning user experience across platforms, our commitment to user privacy, and filling in key feature gaps. 
- Feature priority will be set using Must/Should/Could labels which apply to the quarter, **not** the sprint:
* `Must` Features that the team has committed to delivering in the current quarter. 
* `Should` Features that are important to focus on next, and could address feature gaps, user feedback, new market differentiation, user research, etc.
* `Could` Nice to haves for the quarter (may be a higher priority for next quarter) based on capacity. 
- PM will add user stories and acceptance criteria for all prioritized features. For larger or completely new features, PM will also create a feature brief.

### **UX**
- PM will engage the UX and Eng teams for consultation, and features requiring UX work will be added to the **Prioritized UX Backlog**.
- UX team members will provide size estimates on the issues in the **Prioritized UX Backlog**. 
  - xs = a few days, s = 1 week, m = 2 weeks, l = 3 week, xl = 4 weeks
  - sizing is inclusive of design work, collaboration, reviews, user research, strings - anything required to complete the work.
- In progress UX work will be tracked on the **In Design** column in the [**Fenix Sprint Kanban**](https://github.com/mozilla-mobile/fenix/projects/9#card-20095725).
- During the Planning meetings, UX will move issues from the **Prioritized UX Backlog** to **In Design**.
- During the course of a sprint, UX will follow a feasibility, design, and review process that involves collaboration with Fenix Product and Engineering, as well as UX teams across other products in the organization.
- Issues requiring strings should get a `needs:strings` label for copy/content strategist to provide strings.
- Once UX work is ready for hand-off to engineering, the issues are labeled `eng:ready`. This will let PM know the work is complete and can be prioritized in the Feature Backlog.


### **Backlog Grooming**
- Prior to Backlog Grooming, PM will ensure the issues on the **Prioritized Backlog** column all have designs, user stories, and acceptance criteria. 
- At Backlog Grooming, we will review issues in **Prioritized Backlog** to make sure User Stories and Acceptance Criteria are clear, all remaining dependencies are called out, any questions, concerns, or alternative solutions are addressed, and finally issues that are **ready for eng** are sized. 

### **Sprint**
- Before Sprint Planning, Scrum Master will email out the capacity of the sprint, and what percentages are allocated to Feature/Bug/Eng Health.
- We will spend up to the first 10 min of Sprint Planning going through the **In Progress** issues, and get a size estimate for what the remaining size is, if it needs to go into the next sprint.
- At Sprint Planning, Fenix team will move issues from **Prioritized Feature Backlog** and **Prioritized Eng Backlog** to the **Sprint Backlog** based on order of priority, sizing, and focus/goal of upcoming release. 
- When a new issue is picked up from the **Sprint Backlog**, it should move to the **In Progress** Column.
- Issues for adding a new telemetry probe should be reviewed and approved by a data reviewer during the code review. 
- Once a PR is reviewed and closed, issue will get a `eng:qa:needed` and moved to the **Ready for QA** column.
  - If engineering does not believe the issue can be tested (e.g., documentation or build change), they should add a comment to the issue explaining why.  **Note** that they should still add a `eng:qa:needed` label.
- The next day Nightly should have the changes so PM/QA can verify.
- Strings are exported for localization.

### **QA**
- QA will watch for and test issues with `eng:qa:needed` label in the **Ready for QA** column.
- Once QA completed, QA will add a note with test results/verification. 
- If acceptance criteria was verified, QA remove the `eng:qa:needed` label, add the 'eng:qa:verified' label, and close the issue.
- If the issue cannot be effectively tested, QA remove the `eng:qa:needed` label, add the 'eng:qa:not-needed' label, and close the issue.
- If there are major outstanding issues found, QA remove the `eng:qa:needed` label, and move the issue back to **Sprint Backlog**.
- If the issues are deemed minor then the issue can be closed and new issues will be created and tracked as follow-up work.
