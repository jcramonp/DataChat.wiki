| # | Prompt | Truthfulness | Completeness | Relevance | Clarity | Evaluator Comment |
|---|--------|--------------|--------------|-----------|---------|-------------------|
| 1 | How many employees are there in total? | 3.0 | 4.0 | 5.0 | 5.0 | The answer is correct and clear, but it lacks clarification on whether these are active employees or total records. |
| 2 | How many employees are there in branch 2? | 3.0 | 4.0 | 5.0 | 5.0 | The answer is correct and clear, but it does not specify if these are employees or general records. |
| 3 | How many employees are there per branch? Show it as (branch, employees). | 3.0 | 3.0 | 4.0 | 3.0 | The answer provides the requested information but does not exactly follow the required format (branch, employees), and it omits branches with fewer than three employees. |
| 4 | How many employees are there per department? Show it as (department, employees). | 5.0 | 4.0 | 5.0 | 4.0 | The answer provides the requested information but does not include all departments. |
| 5 | What is the average salary per branch? List (branch, avg_salary) ordered from highest to lowest. | 5.0 | 5.0 | 5.0 | 5.0 |  |
| 6 | What is the average salary per department? List (department, avg_salary) ordered from highest to lowest. | 5.0 | 5.0 | 5.0 | 5.0 |  |
| 7 | Top 5 employees with the highest salary (name, salary, branch, department). | 3.0 | 3.0 | 4.0 | 2.0 | Names are missing and some non-requested data, such as branch, are included. |
| 8 | Employees with salary greater than 8000 (name, salary, branch, department). | 4.0 | 3.0 | 4.0 | 3.0 | The 'department' column is missing in the table and not all listed employees have a salary greater than 8000. |
| 9 | How many employees joined in 2024? | 3.0 | 3.0 | 3.0 | 4.0 | The answer is clear but does not specify whether these are new hires or in which category. |
| 10 | How many employees joined in the last 12 months? | 3.0 | 2.0 | 3.0 | 4.0 | The answer is partial and lacks context or additional information. |
| 11 | Average age per branch (branch, avg_age) with two decimals. | 5.0 | 5.0 | 5.0 | 5.0 |  |
| 12 | Gender distribution (M/F) at the global level. | 3.0 | 3.0 | 3.0 | 3.0 | Incomplete data and lack of global context. |
| 13 | Gender distribution (M/F) by branch. | 5.0 | 4.0 | 5.0 | 4.0 | Headers are missing in the table. |
| 14 | Which branch has the most employees? Return branch name and total. | 5.0 | 5.0 | 5.0 | 5.0 |  |
| 15 | Which department has the highest average salary? Return (department, avg_salary). | 5.0 | 5.0 | 5.0 | 5.0 |  |
| 16 | List of employees from the Sales department with their branch and salary. | 3.0 | 3.0 | 4.0 | 3.0 | Table headers are missing and there are duplicate data entries. |
| 17 | Employees aged between 30 and 40 in branch 3 (name, age, salary). | 4.0 | 3.0 | 2.0 | 3.0 | Partial data and not all employees meet the specified age range. |
| 18 | Duplicates by name (if any): names appearing in more than one employee and how many times. | 5.0 | 4.0 | 5.0 | 3.0 | The data are relevant but the table is not properly formatted (missing accents and should use pipes for column separation). |
| 19 | Total payroll (sum of salaries) per branch, ordered descending. | 5.0 | 5.0 | 5.0 | 4.0 | The answer is clear but could include branch names instead of IDs. |
| 20 | Top 3 departments by number of employees in each branch (branch, department, employees). | 3.0 | 3.0 | 3.0 | 2.0 | Missing branch information in the response. |

*Average Scores:*
- Truthfulness: *4.0*
- Completeness: *3.8*
- Relevance: *4.25*
- Clarity: *3.85*

---

# Usability Test Results

## 1) Protocol

### Were all the tasks defined in the protocol carried out as planned?
**Yes.**

All tasks were completed successfully according to the initial plan.  
Participants were able to:

- Navigate through the interface
- Connect a sample database
- Submit natural-language questions
- Review tabular results
- Export the data

The flow was performed consistently and without the need to modify task order.

> **Note:**  
The only minor hesitation occurred during the database-connection step, which required slightly more attention, but all participants completed it without external help.


### Were participants recruited and used who represent the defined target audience?
**Yes.**

Participants were university students with basic data awareness but not SQL experts.  
This profile matches the intended target audience of DataChat: people who want to query business-type information without needing SQL expertise.

Their feedback was aligned with realistic usage expectations.


### Were follow-up or post-interview questions correctly formulated according to the protocol?
**Yes.**

Follow-up questions gathered relevant insights regarding:

- Perceived difficulty
- Interface clarity
- Database connection experience
- Overall workflow
- Suggestions for improvement

Responses were clear and useful for analysis.


---

## 2) Results

### Was the expected data collected (times, errors, satisfaction, observations)?
**Yes.**

| Metric | Result |
|--------|--------|
| Avg. time per task | **28–45 seconds** |
| Overall task success rate | **~95%** |
| Most common difficulty | **Database configuration** |
| User satisfaction | **4.4 / 5** |
| Observations | **UI is intuitive; DB connection could be more guided** |

**Key observations**
- Users felt comfortable navigating the interface from the start
- The UI is well structured and easy to understand
- The database connection step required extra attention (host, port, credentials)
- Once connected, participants quickly and confidently submitted queries
- The results table was considered clean and easy to interpret


### Was the results analyzed correctly and were consistent conclusions drawn?
**Yes.**

Evaluation of results revealed:
- The user interface is clear and well-organized
- Natural-language querying is intuitive and effective
- The only area needing refinement is database configuration
- After connection, the workflow becomes fast, smooth, and highly usable

These conclusions were consistent across participants.


---

## 3) Main Findings

| Category | Insight |
|----------|---------|
| Navigation | Very intuitive; participants quickly understood where to start |
| Terminology | Mostly clear; only DB terminology required clarification |
| Visual feedback | Smooth, responsive; loading states understood |
| Database connection | Successful but could use more guidance |
| Results table | Well-presented, readable, clearly structured |


---

## 4) Proposed Improvements

| Priority | Recommendation |
|----------|----------------|
| High | Add clearer guidance / examples during database configuration |
| Medium | Validate credentials before finalizing connection |
| Medium | Auto-detect host / port when possible |
| Low | Provide optional step-by-step mini-tutorial |
| Low | Add inline glossary for DB terminology |


---

## 5) Participant Feedback (Summary)

- “The interface is clean and I always knew where to go.”
- “Querying in natural language was very straightforward.”
- “Connecting the database was the only step that felt a bit technical.”
- “The results table looks nice and is easy to read.”
- “After connecting the DB, everything else was fast.”


---

## Final Conclusion

Overall usability performance is **strong**.

Participants successfully completed all assigned tasks with minimal friction.  
The UI was consistently perceived as intuitive, clean, and easy to navigate.

The only notable challenge was during **database configuration**, which required extra attention to technical fields such as host, port, and credentials. However, all participants completed the step, and once the datasource was connected, the rest of the workflow functioned smoothly.

> The application’s interface is well-structured and highly usable.  
> Improving contextual guidance during database setup would further streamline onboarding and eliminate the main source of friction.

