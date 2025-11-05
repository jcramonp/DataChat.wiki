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
