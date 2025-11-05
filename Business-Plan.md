# Section 1. Executive Summary
## 1.1 Business Description

Many organizations face a common challenge: non-technical employees often need to access and analyze information stored in company databases or spreadsheets but lack the knowledge of SQL or the ability to manipulate data directly. This creates dependency on technical staff and slows down workflows and decision-making.

Our proposed solution is an AI-powered conversational platform that allows employees to query data in natural language and receive accurate, real-time responses. The system automatically translates natural language into SQL queries for databases and into corresponding operations for Excel spreadsheets uploaded by an administrator.

The value proposition lies in democratizing data access, improving efficiency, and reducing the operational load on technical teams. By making data interaction intuitive and accessible, the solution empowers employees at all levels to make data-driven decisions independently.

## 1.2 Founders / Management Team

The founding team combines diverse and complementary experience in software development, security, and system design.

**Estaban Romero** – Specialist in frontend development, focused on building intuitive and functional user interfaces. He also contributes with skills in UI/UX design, enhancing usability and user-centered solutions.

**Nicolas Saldarriaga** - Fullstack developer, experienced in integrating frontend and backend technologies for complete solutions. He also brings knowledge in software testing, ensuring functionality and reliability.

**Juan Camilo Ramón** - Skilled in databases, software architecture, integration with AI APIs, and backend development, providing technical robustness and scalability.

**Valentina Castro** - Specialist in web security and fullstack development, strengthening application protection and versatility. She also contributes with project documentation skills, ensuring clarity and traceability throughout the development process.

## 1.3 Products / Services

Our main product is an AI-driven conversational platform for data access and analysis, designed to eliminate technical barriers when interacting with organizational data.

Key differentiators include:

* **Natural Language to SQL & Excel translation:** users can ask questions in plain English, and the system converts them into SQL queries for databases or structured operations for Excel spreadsheets.

* **User-friendly conversational interface:** no coding or technical expertise required.

* **Example questions to guide users:** at the start of each chat session, the system suggests sample queries, helping users understand what kinds of questions they can ask.

* **Secure by design:** only administrators can upload or connect databases/spreadsheets, and standard users are restricted to read-only queries. This ensures that data remains intact and protected against unauthorized changes.

* **Clear, real-time responses:** results are delivered in a concise and understandable format, optimized for decision-making.

* **Scalable and adaptable:** designed to integrate with multiple data sources and evolve with organizational needs.

## 1.4 Target Market

Our platform is designed for organizations of all sizes that handle structured data but struggle to make it easily accessible to non-technical employees.

**The primary target groups are:**

* Small businesses that rely heavily on spreadsheets (Excel) for daily operations and reporting, but lack the resources for dedicated technical teams.

* Medium and large enterprises, particularly in non-technical departments such as finance, marketing, human resources, and operations, that need quick access to information without SQL or advanced Excel knowledge.

* Data-driven organizations of any size that want to foster autonomy and efficiency by enabling employees to securely explore and use data.

**Comparative strengths and limitations in the market include:**

* Accessibility across business sizes: suitable for both small businesses (Excel-based) and large enterprises (SQL-based).

* Lower learning curve: natural language queries and built-in example questions guide users intuitively.

* Flexibility: integrates SQL databases and Excel spreadsheets in one platform, while many competitors specialize in only one.

* Enhanced security: unlike some BI tools where permissions can be complex, this system has a clear separation — administrators manage uploads, and users are limited to read-only queries.

* Visualization limitations: BI platforms like Power BI or Tableau offer advanced dashboards and visual reports, while our solution initially focuses on text-based answers.

* Brand recognition and ecosystem: established BI tools have strong reputations and integrations with other enterprise systems, while our product is emerging and will need time to build trust and partnerships.

* Customization depth: some enterprise-grade platforms allow highly tailored analytics pipelines, whereas our system prioritizes simplicity and may not cover very advanced analytical use cases in the early stages.

## 1.5 Competition

The data access and analytics market already offers several alternatives, mainly in the form of Business Intelligence (BI) tools and query assistants. However, each of these comes with trade-offs compared to our solution.

Main competitor categories:

Business Intelligence Tools (Power BI, Tableau, Qlik)

Strengths: powerful data visualization, integration with multiple enterprise systems, strong market presence.

Weaknesses vs. our platform: steep learning curve for non-technical users, high implementation and licensing costs, require specialized staff for setup and maintenance.

SQL Query Assistants and Low-Code Tools

Strengths: help technical staff generate queries faster, integrate directly with SQL environments.

Weaknesses vs. our platform: still require a technical baseline; not accessible to employees with no SQL knowledge; limited or no support for Excel data.

Spreadsheet Tools with Built-in Query Features (Excel Power Query, Google Sheets)

Strengths: widely available, familiar to many users, simple for small datasets.

Weaknesses vs. our platform: limited scalability, no natural language interface, less secure data governance, and often require manual configurations.

**Our Differentiation**
Compared to these alternatives, our platform offers a unique value proposition:

* Natural language interface that lowers the entry barrier for all employees.

* Dual compatibility with both SQL databases and Excel spreadsheets, bridging the gap between enterprise-scale systems and small-business workflows.

* Security by design, with administrators controlling data uploads and users restricted to read-only queries.

* Guided onboarding through suggested example questions, which helps users explore data confidently without prior training.

In summary, while BI tools and query assistants dominate the market, they either exclude non-technical users or lack flexibility with Excel. Our solution positions itself in a strategic niche: simple, secure, and accessible to organizations of any size.

## 1.6 Short-Term and Long-Term Objectives

**Short-Term Goals**
* Develop a functional prototype that translates natural language into SQL queries and Excel operations.

* Implement the conversational interface with suggested example questions at the start of the chat.

* Ensure basic security by limiting data uploads to administrators and restricting users to read-only queries.

* Test the system with small datasets and gather feedback from non-technical users to validate usability.

* Deliver full documentation (system architecture, design decisions, and test results) as part of the academic project.

**Long-Term Goals**
* Optimize performance to reduce response time for database and Excel queries.

* Improve error handling so the system provides clear feedback when a query cannot be processed.

* Simplify onboarding by improving example questions and user guidance at the start of the chat.

# Section 2. Business Description
## 2.1 History and Background

This project originated from discussions with our product owner, an employee at SoftServe, who highlighted a persistent challenge faced by organizations: despite the increasing adoption of large language models (LLMs) as productivity tools, non-technical employees still struggle to access and analyze organizational data effectively.

From this conversation, it became evident that time is the most critical metric impacted by this challenge. Non-technical staff frequently depend on technical teams to generate reports or execute queries, creating bottlenecks that slow down workflows and decision-making.

Although tools such as Power BI and other Business Intelligence platforms attempt to address these needs, they often require specialized skills to configure, manage, and interpret. As a result, their full potential is not always accessible to employees without technical expertise.

This context revealed a clear opportunity: to design a solution that combines the power of conversational AI with a user-friendly interface, reducing technical barriers and enabling employees to interact with data more independently and efficiently.


## 2.2.1 Mission
To empower non-technical users to access and analyze data effortlessly by providing a secure, intuitive AI-driven conversational platform that translates natural language into SQL queries and Excel operations.
## 2.2.2 Vision
To become a widely used tool for democratized data access in organizations of all sizes, enabling employees to make faster, informed decisions and fostering a culture of data-driven autonomy.
## 2.3 Values
* **Accessibility:** Make data understandable and usable for all employees, regardless of technical background.

* **Security:** Ensure that data integrity is protected by restricting uploads to administrators and enforcing read-only access for users.

* **Usability:** Provide a simple, intuitive interface guided by example questions and clear feedback.

* **Innovation:** Continuously improve natural language processing, query accuracy, and system functionality.

* **Reliability:** Deliver accurate, real-time responses that users can trust for decision-making.

# Section 3. Market Analysis
## 3.1 Market Research
Research shows that despite the growing reliance on data, most organizations still face a gap between data availability and usability. For example, 57% of employees report having only basic or no Excel skills ([Acuity Training, 2025](https://www.acuitytraining.co.uk/news-tips/new-excel-facts-statistics)
), meaning they struggle with even simple data tasks, while nearly 40% of data professionals spend over half their time just preparing data instead of analyzing it ([TMMData & DAA study](https://www.agilitypr.com/pr-news/marketing-news/data-overload-isnt-just-volume-also-disorganization)
). At the same time, only 45% of business data is actually used in decision-making and 34% of leaders say they don’t have time to analyze data effectively ([TheyDo report, 2024](https://digitalisationworld.com/news/69088/half-of-executives-feel-overwhelmed-by-the-sheer-volume-of-data-and-dashboards-they-receive-daily). Security and governance restrictions also play a role, as 67% of data leaders cannot access over 40% of their data ([Bloor Research via PKWare](https://www.pkware.com/blog/data-access-challenges-when-the-right-people-cant-access-the-right-data)
), while up to 90% of generated data goes completely unused as “dark data” ([IBM via Wikipedia](https://en.wikipedia.org/wiki/Dark_data)
). To make matters worse, 85% of analytics projects fail to deliver outcomes ([Gartner / VentureBeat via DataScience-PM](https://www.datascience-pm.com/project-failures)
), showing how complexity often becomes a barrier. From our perspective as students, all these insights reinforce the need for a simpler, conversational solution: one that reduces dependency on technical staff, ensures secure but accessible data interaction, and helps organizations unlock more of their data in an intuitive way.

## 3.2 Market Segmentation

The potential market can be segmented as follows:

**Small businesses:**

* Primarily use Excel and small databases.

* Need cost-effective solutions to allow employees to query data without technical staff.

**Medium-sized enterprises:**

* Have a mix of SQL databases and spreadsheets.

* Require tools that integrate multiple data sources and simplify reporting.

**Large enterprises:**

* Operate complex data systems and BI tools.

* Need to reduce dependency on technical teams and speed up internal reporting.

**Segmentation criteria:**

1. Organization size (small, medium, large)
2. Type of data management system (Excel, SQL, mixed)
3. Employee technical skills (non-technical users, technical support dependency)

## 3.3 Target Customers

Our primary clients are **employees who need access to data but lack technical skills**. Insights about this group include:

* Behavior: They rely on technical teams for reports and queries; often wait hours or days for responses.

* Preferences: Prefer intuitive tools that allow natural language queries, clear outputs, and guidance such as example questions.

* Pain points: Difficulty accessing timely data, complexity of SQL/BI tools, and fear of making mistakes when manipulating spreadsheets.

* Needs: Secure, fast, and easy access to information without compromising data integrity.

**Secondary clients:**

IT administrators or technical staff who benefit indirectly by reducing routine query requests.

## 3.4 Competitor Analysis

| Competitor | Strengths | Weaknesses | Comparison / Differentiation |
|------------|-----------|------------|-----------------------------|
| **Tableau** | - Powerful data visualization and dashboards<br>- Handles large datasets<br>- Integrates with multiple databases | - Steep learning curve for non-technical users<br>- High licensing costs<br>- Limited natural language querying; mostly requires technical knowledge | Our platform offers **intuitive natural language queries**, supports both SQL and Excel, and provides example questions to guide non-technical users. It’s more accessible and faster for everyday queries. |
| **ChatGPT with Database Plugins** | - Natural language interface<br>- Flexible queries across databases<br>- Can provide explanations for results | - Requires technical setup for database plugins<br>- Limited security controls for organizational data<br>- Not tailored for Excel integration or enterprise workflows | Our solution is **secure by design**, allows administrators to control uploads, supports Excel natively, and is packaged for enterprise use without complex setup. |
| **Microsoft Power BI Q&A** | - Natural language querying within Power BI dashboards<br>- Integrates with Microsoft ecosystem<br>- Supports basic AI-assisted insights | - Limited to Power BI environment<br>- Users need knowledge of Power BI reports<br>- Less flexible with Excel-only datasets outside Power BI | Our platform works **independently of BI tools**, can query both SQL and Excel directly, and provides a **guided chat experience** with example questions for non-technical users. |

# Section 4. Product or service
## 4.1 Product/Service Description

Our product is an AI-powered conversational platform designed to simplify data access for non-technical users. Key features include:

* Natural Language to SQL & Excel translation: Users can type questions in plain English, and the system converts them into SQL queries or Excel operations.

* User-friendly conversational interface: No technical knowledge is required; example questions are provided at the start of each chat to guide users.

* Multi-source support: Queries can access both internal SQL databases and externally uploaded Excel spreadsheets.

* Secure access controls: Only administrators can upload data, and standard users are restricted to read-only queries, ensuring data integrity.

* Clear, real-time responses: Results are presented in a digestible format, optimized for decision-making.

* Scalable and adaptable: The platform can integrate with multiple datasets and adapt to growing organizational needs.

Customer benefits:

* Reduced dependency on technical teams for routine queries.

* Faster access to information, improving decision-making speed.

* Increased confidence for non-technical users, as they can explore data safely.

* Streamlined workflows for small, medium, and large organizations.

## 4.2 Value Proposition

* Democratize data access: Empower employees to retrieve and analyze data independently.

* Bridge systems: Seamlessly work with both SQL databases and Excel spreadsheets.

* Enhance usability and security: Intuitive chat interface with guided example questions, while maintaining read-only access for standard users.

* Save time and resources: Reduce the operational burden on technical teams and accelerate business processes.

## 4.3 Product Lifecycle

#### 1. Introduction Phase (Current – Academic Project)  
**Objective:** Demonstrate feasibility and validate concept within the academic framework.  

**Strategies:**  
- Build a **functional prototype** that translates natural language into SQL/Excel operations.  
- Test with small datasets provided by product owner, professors or classmates.  
- Document system architecture, design, and test results thoroughly.  
- Focus on **usability testing** with non-technical users to prove accessibility.  

---

#### 2. Growth Phase (Extended University / Post-Project)  
**Objective:** Expand functionality and collect real-world feedback.  

**Strategies:**  
- Add improvements: better error handling, more example questions, and small visualization features.  
- Pilot with small organizations.  
- Collect feedback from users outside the team to refine features.

---

#### 3. Maturity Phase (Potential Future if Continued Beyond University)  
**Objective:** Transition from academic prototype to pre-commercial tool.  

**Strategies:**  
- Strengthen security and scalability for larger datasets.  
- Explore integrations with collaboration tools if relevant.  



# Section 5. Implementation
## 5.1 Schedule
| Week | Focus / Milestones |
|------|------------------|
| Week 1 | Built the DataChat project team |
| Week 2 | Stablished the project objectives/goals  |
| Week 3 | First meeting with client and Stablished product Definition |
| Week 4 | Presented the project |
| Week 5 | Building arquitechture definiton |
| Week 6 | First week of develop |
| Week 7 | Started **Epic 4**:   |
| Week 8 | Designed Business Plan |
| Week 9 | Continue **Epic 4**: US18 (Delete/Add Chat), US13 (Random Starting Prompts), basic UI fixes for chat. |
| Week 10 | Finish **Epic 4**: US19 (Voice Integration), US9 (Results Display). Initial testing of chat. |
| Week 11 | Start **Epic 5**: US11 (Query History). Begin **Epic 6**: US14 (Error Handling & Feedback). |
| Week 12 | Continue **Epic 6**: US17 (Display Customization), US12 (FAQ Page). Iterative testing of UX improvements. |
| Week 13 | Start **Epic 1**: US1 (Admin Registration), US4 (User Registration/Login), US15 (User Session Management). |
| Week 14 | Continue **Epic 1 & 2**: US16 (Basic Data Security), US2 (Admin View), US3 (Database Connections). |
| Week 15 | Finish **Epic 2**: US20 (System Activity Logging). Begin **Epic 3**: US5 (Explore Connected Data Sheets). |
| Week 16 | Continue **Epic 3**: US10 (Export Results). Full system integration and testing. |
| Week 17 | Final testing, bug fixing, documentation, and deployment/demo preparation. |


## 5.2 Key Milestones
| Milestone | User Story(s) | Epic | Description |
|-----------|---------------|------|-------------|
| Core Chat Features | US18, US19, US13, US9 | Epic 4 | Delete/Add chat, voice integration, random starting prompts, results display. |
| Query History | US11 | Epic 5 | Log and retrieve user queries for reference. |
| UI/UX & Error Handling | US14, US17, US12 | Epic 6 | Error handling, display customization, FAQ page. |
| Admin/User & Security | US1, US4, US15, US16, US2, US3, US20 | Epics 1 & 2 | Admin/user registration, session management, basic security, admin view, database connections, system activity logging. |
| Data Exploration & Export | US5, US10 | Epic 3 | Explore connected data sheets and export results. |

## 5.3 Required Resources

### 1. Development Infrastructure
- **Frontend**: React + Vite environment (requires Node.js and a package manager such as npm or yarn).  
  *Justification*: Provides a fast and responsive interface for users to interact with the data assistant.  
- **Backend**: FastAPI in Python with dependencies (SQLAlchemy, Pandas, LangChain, JWT, etc.).  
  *Justification*: Handles the translation of natural language queries into SQL/Pandas and executes them against data sources.

### 2. Data
- **MySQL/PostgreSQL/SQLite Database** (test or production).  
  *Justification*: Needed to execute SQL queries and validate the "Ask Your Data" feature on relational sources.  
- **Excel/CSV Files** (e.g., `employees.xlsx` / `employees.csv`).  
  *Justification*: Enables testing of file-based connections and replicates real user scenarios.

### 3. AI Services
- **OpenAI API**.  
  *Justification*: Essential for converting natural language questions into SQL or Pandas expressions automatically.

### 4. Security and Authentication
- **JWT (JSON Web Tokens)** for user authentication.  
  *Justification*: Protects the backend and prevents unauthorized access.  
- **CORS configuration in FastAPI**.  
  *Justification*: Ensures that frontend and backend can communicate across environments.

### 5. User Interface and Experience
- **Custom UI components (Logo, NavBar, Cards, DataTable)**.  
  *Justification*: Improves clarity, aesthetics, and usability (e.g., tables with clear headers, gradient-styled connection cards).  
- **Custom CSS styles and design libraries**.  
  *Justification*: Provides an intuitive and attractive look without adding complexity to the logic.

### 6. Deployment Environment
- **Server or containerization (Docker)**.  
  *Justification*: Simplifies packaging backend and frontend for testing or production.  
- **Basic hosting**.  
  *Justification*: Required to make the system accessible to end users.

# Section 6. Marketing 

## 6.1 Target Audience Definition and Justification

DataChat’s target audience has been clearly defined and is supported by concrete market research data.

**Primary segments:**

**Small Businesses:**

* Depend mainly on Excel for daily operations.

* Lack dedicated technical staff but need to access data for quick decisions.

* Research shows that 57% of employees have only basic or no Excel skills (Acuity Training, 2025), highlighting the need for simpler data tools.

**Medium-Sized Enterprises:**

* Use both SQL databases and Excel spreadsheets.

* Require faster data reporting and reduced dependency on IT teams.

* Studies indicate that 40% of data professionals spend half their time preparing data rather than analyzing it, which slows down business decisions.

## **6.2 Promotion Strategy**

DataChat’s promotional strategy focuses on low-cost digital channels and community engagement, consistent with the target audience’s habits and the product’s digital nature.

| Strategy | Description | Consistency with Consumer Habits |
|-----------|--------------|----------------------------------|
| **Website & SEO** | Use the landing page to explain the product with visuals, example questions, and demo videos. Optimize for keywords like *AI data assistant* and *no-code SQL*. | Audiences usually search online for productivity tools; SEO helps capture this intent. |
| **Social Media Marketing** | Share educational posts and demos on LinkedIn, Instagram, and YouTube. | Professionals and students actively use these networks to discover tools and learning resources. |
| **Workshops & University Partnerships** | Host free sessions or webinars to demonstrate how to “Ask your data with AI.” | Students and professors engage through academic events and free trials. |
| **Freemium Model** | Offer a free plan (limited queries) to attract users, with upgrades to paid plans. | Reflects modern SaaS user behavior — try before subscribing. |
| **Referral Program** | Reward users who invite others (e.g., “Invite 3 friends, get 1 month free”). | Encourages word-of-mouth growth, especially in small teams. |

**Justification:**  
These promotional activities are aligned with consumer behavior in digital SaaS markets, where users prefer learning through online content, free trials, and community recommendations. They also reflect DataChat’s mission of accessibility and simplicity.

## **6.3 Sales Channels**

DataChat’s sales approach focuses on direct online sales through its web platform, supported by self-service subscriptions and in-app guidance.

| Channel | Description | Alignment with Value Proposition |
|----------|--------------|----------------------------------|
| **Direct Web Sales** | Customers sign up and pay through the app interface. | Supports accessibility — no complex installations or sales calls. |
| **Online Demos & Tutorials** | Simple videos showing how to query data in natural language. | Reinforces simplicity and ease of use. |
| **University and SME Partnerships** | Offer pilot programs for academic and business users. | Builds trust and demonstrates value in real environments. |


This model fits current consumer habits: users expect to discover, test, and purchase SaaS tools entirely online.

# Section 7. Finances

## **7.1 Pre-Operational Budget**

| Category | Own (Founding Team) | Other Sources (specify) | **TOTAL (USD)** |
|-----------|--------------------|--------------------------|----------------|
| **PERSONNEL** | – | 4 founders with symbolic salaries $800/month × 12 months = **$38,400** | **$38,400** |
| **EQUIPMENT** | Laptops from founders (no additional cost) | Renewal of one device: **$1,200** | **$1,200** |
| **SOFTWARE** | - Cloud (VPS + DB): $50/month × 12 = **$600**<br>- OpenAI API (GPT-4.1-mini, average usage 1M queries/month): $200/month × 12 = **$2,400**<br>- Collaboration tools (GitHub, Notion, Zoom): $30/month × 12 = **$360** | – | **$3,360** |
| **MATERIALS** | – | – | $0 |
| **FIELD EXPENSES** | – | – | $0 |
| **BIBLIOGRAPHIC MATERIALS** | – | – | $0 |
| **PUBLICATIONS / PATENTS / REGISTRATION** | – | Brand and software registration: **$500** | **$500** |
| **TECHNICAL SERVICES** | – | UI/Security audit and testing: **$1,000** | **$1,000** |
| **MARKETING PREPARATION** | Website design, promotional materials, and ads setup | **$800** | **$800** |
| **TRAVEL** | – | Networking events, university outreach: **$1,500** | **$1,500** |
| **TOTAL (First Year)** | – | – | **≈ $46,760** |


## **7.2 Operational Budget**

### **Fixed Costs**  
*(Costs that remain constant regardless of the number of clients)*  

| Item | Monthly Value (USD) |
|------|----------------------|
| Founders’ salaries (4 × $800) | $3,200 |
| Cloud hosting (servers + DB) | $50 |
| Collaboration tools (GitHub, Notion, Zoom, etc.) | $30 |
| Legal/accounting (amortized) | $40 |
| Marketing and Advertising (digital + social) | $100 |
| **Total Fixed Monthly Costs** | **$3,420** |

### **Variable Costs**  
*(Depend on number of clients or usage volume)*  

| Item | Cost per Unit or Client |
|------|--------------------------|
| OpenAI API (GPT-4.1-mini) | $0.002 – $0.01 per query (≈ $20 per average client/month) |
| Customer support (extra hours) | $10 per client/month |
| Extra cloud infrastructure (scaling) | $5 per active client/month |
| Payment processing & transaction fees | $3 per client/month |
| **Estimated Variable Cost per Client** | **≈ $38/month** |

## **7.3 First-Year of Operation Projection**

### **Product or Service Offered and Unit Price**

| Product / Service | Price per Unit or Client |
|--------------------|--------------------------|
| **DataChat SaaS Subscription (Pro Plan)** | $49 per client/month |

### **First-Year Monthly Projection (12 Months)**  

| Month | Estimated Clients | Revenues (USD) | Expenses (USD) | Net (USD) |
|-------|------------------|----------------|----------------|-----------|
| 1 | 5 | $245 | $2,830 | -$2,585 |
| 2 | 10 | $490 | $3,000 | -$2,510 |
| 3 | 20 | $980 | $3,380 | -$2,400 |
| 4 | 30 | $1,470 | $3,760 | -$2,290 |
| 5 | 40 | $1,960 | $4,140 | -$2,180 |
| 6 | 55 | $2,695 | $4,630 | -$1,935 |
| 7 | 70 | $3,430 | $5,160 | -$1,730 |
| 8 | 90 | $4,410 | $5,760 | -$1,350 |
| 9 | 110 | $5,390 | $6,460 | -$1,070 |
| 10 | 130 | $6,370 | $7,160 | -$790 |
| 11 | 150 | $7,350 | $7,860 | -$510 |
| 12 | 170 | $8,330 | $8,560 | -$230 |

## **7.4 Balance and Break-Even Analysis**

Based on the updated 24-month financial projection and marketing-driven growth, **DataChat reaches its break-even point at approximately 180 clients**, where monthly revenues of **$8,820** cover both fixed and variable costs.  

By the end of the first year (month 12), the company approaches this threshold with **170 clients** and a minor net loss of **$230**, showing strong progress toward operational sustainability.  

In **month 13**, break-even is achieved, and from that point forward, every new client contributes approximately **$11 in net profit per month** (after variable costs).  

By **month 24**, with around **400 clients**, DataChat would generate:  
- **Revenue:** ~$19,600/month  
- **Expenses:** ~$16,520/month  
- **Net Profit:** ≈ **$3,080/month**

This projection confirms that the company becomes profitable early in its **second year of operations**, aligning with the marketing plan’s strategy of steady, organic customer acquisition through digital outreach, university partnerships, and free-to-paid conversions.

<img width="1978" height="980" alt="image" src="https://github.com/user-attachments/assets/063ef0a0-ceea-44bd-be08-7751241c50a0" />

# 8. Risks and Contingencies

## 8.1 Key Risk Map

| No. | Type | Risk | Cause / Context | Prob. | Impact | Severity | Responsible | Warning Indicators | Response (Prevention + Contingency) |
|----:|------|-------|-----------------|:----:|:------:|:--------:|--------------|-------------------|------------------------------------|
| R1 | Technical | Errors in NL→SQL/Excel generating incorrect results | Natural language ambiguity; heterogeneous schemas | Medium | High | High | Backend/AI | Increase in failed queries; user feedback | **Prev.:** schema validators, unit tests for prompts, always display generated SQL/expression for audit. **Cont.:** deterministic fallback (`make_plan_rule_based`), quick manual review, few-shot hotfix. |
| R2 | Security | Unauthorized access or data exposure | Misconfiguration, compromised tokens | Medium | High | High | Security | Auth alerts, unusual IPs, usage spikes | **Prev.:** implemented JWT, HTTPS, strict CORS, least-privilege principle (admin uploads data; users read-only). **Cont.:** key rotation, token revocation, temporary blocking, audits. |
| R3 | Compliance | Use of personal data without safeguards | HR or client data | Low | High | High | PO / Legal | Data deletion requests, audits | **Prev.:** anonymization in demos, data processing agreements, logging. **Cont.:** immediate dataset removal, incident report and remediation plan. |
| R4 | AI Costs | Overruns due to heavy LLM usage | Growing users/queries | High | Medium | High | Finance/Infra | ARPU ↓, cost/query ↑ | **Prev.:** plan limits, response caching, batching, usage monitor. **Cont.:** graceful degradation to cheaper models, daily quotas, upsell to higher plans. |
| R5 | Third-party Dependency | API (OpenAI) changes or downtime | Policy or pricing changes | Medium | High | High | Backend | Long response times; 5xx errors | **Prev.:** provider abstraction, configurable endpoints/models. **Cont.:** switch to alternative models, increase deterministic fallback, retry queue. |
| R6 | Performance/Scalability | High latency with concurrent users | Complex queries, remote I/O | Medium | Medium | Medium | Infra | p95 latency > target | **Prev.:** query profiling, DB indexes, caching, autoscaling/Docker. **Cont.:** temporary rate limiting, load partitioning, optimize critical endpoints. |
| R7 | Adoption | Low trust from non-technical users | “Black box” perception of AI | Medium | Medium | Medium | Product | Low retention, support tickets | **Prev.:** transparency (show SQL/Pandas), initial examples, clear error messages. **Cont.:** in-app guides, tutorials, improved onboarding & FAQ. |
| R8 | Data Quality | Incomplete or inconsistent data | Mixed origins (Excel/SQL) | Medium | Medium | Medium | Data Admin | Rising nulls/errors | **Prev.:** validation on Excel upload, data profiling. **Cont.:** flag problematic columns, suggest cleaning, block invalid uploads. |
| R9 | Product Scope | Unrealistic expectations (advanced BI) | Comparisons with Power BI/Tableau | Medium | Medium | Medium | Product | Feature requests outside scope | **Prev.:** clear positioning (NL→query, not full dashboards). **Cont.:** roadmap with simple visualizations and export (US10), future integrations. |
| R10 | Roadmap | Delays in user stories/epics | Team capacity or time constraints | Medium | Medium | Medium | PM | Missed sprint deadlines | **Prev.:** “done” criteria per sprint, risk/value-based prioritization. **Cont.:** trim scope, move nice-to-have to backlog, focus on reliability/security. |


**Severity legend:** calculated as Probability × Impact.

## 8.2 Risk Management by Dimension

- **Security & Compliance:** Maintain “security by design” (admins manage data sources; users read-only), rotate JWTs, monitor access metrics, and maintain a 72h incident response plan.  
- **AI Reliability:** Prompt test suite (golden prompts), internal query audit, and “always show query” mode for traceability.  
- **Costs:** Dashboard tracking cost per client/query; adjust pricing if margin < 20%.  
- **Scalability:** Docker/Docker-Compose packaging ready; plan to move to orchestrator once concurrent users exceed target N.  
- **Product/Adoption:** Reinforce onboarding with example questions (done), actionable error messages (US14), and query history (US11).

## 8.3 Risk Summary Matrix

- **High (immediate action):** R1, R2, R4, R5  
- **Medium (active monitoring):** R6, R7, R8, R10  
- **Low (periodic review):** R3, R9

# 9. Conclusion – Project Feasibility

## 9.1 Technical Feasibility

- **Current status:** Functional prototype built with **FastAPI (Python)**, **LangChain + LLM**, **Pandas**, **SQLAlchemy**, and **React/TypeScript** using custom components (Logo, NavBar, DataTable). Supports **NL→SQL** (MySQL) and **NL→Pandas** (Excel/CSV) conversion, with a **deterministic fallback** already implemented.  
- **Security by design:** Active JWT authentication, configured CORS, and clear admin/user separation (uploads vs. read-only).  
- **Realistic roadmap:** Prioritized epics and user stories (voice integration, query history, error handling, export) with a weekly sprint schedule.

**Technical conclusion:** ✔️ *Feasible.* The architecture, codebase, and MVP demonstrate technical soundness and gradual scalability.

---

## 9.2 Economic Feasibility

- **Pre-operational budget:** ~**USD 46,760** for the first year (symbolic team compensation, infrastructure, API costs, marketing, legal).  
- **Cost structure:** Monthly fixed costs around **USD 3,420**; variable costs ~**USD 38** per client/month (AI usage, support, extra infrastructure, payment processing).  
- **Revenue model:** **SaaS Pro plan at USD 49/month per client.**  
- **Break-even point:** ~**180 clients**. The projection reaches near break-even by month 12 (~170 clients, marginal loss) and achieves profitability by month 13. By month 24 (~400 clients), monthly net profit is positive (~**USD 3,080**).

**Economic conclusion:** ✔️ *Feasible with sustained growth.* The marketing strategy (SEO, demos, freemium, referrals, and university partnerships) aligns with organic acquisition and low CAC.

---

## 9.3 Operational Feasibility

- **Non-technical focus:** Conversational interface with example questions reduces dependency on technical staff.  
- **Processes:** Clear role separation (admin vs. user), built-in export feature, and FAQ/self-service guide.  
- **Deployment:** Containerized setup (Docker) ready for deployment; easy to pilot within SMEs or specific departments (Finance, HR, Marketing, Operations).

**Operational conclusion:** ✔️ *Feasible.* The model shortens response times and minimizes internal bottlenecks.

---

## 9.4 Limitations and Mitigation Strategies

- **Advanced visualization:** Not designed to compete with Power BI/Tableau in dashboards; mitigated through export functions and simple visualizations in the roadmap.  
- **LLM dependency:** Mitigated by deterministic fallback and potential for multi-provider support.  
- **Data quality:** Addressed through validation routines and clear user feedback on detected issues.

---

## 9.5 Overall Feasibility Judgment

The **DataChat** project is **technically, economically, and operationally viable**.  
It presents a **working MVP**, a **clear market niche** (empowering non-technical users to access SQL/Excel data), and a **scalable growth path** with controlled risks through concrete measures — including *security by design*, *cost monitoring*, and *transparent query generation*.

