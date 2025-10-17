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

# 8. Riesgos y Contingencias

## 8.1 Mapa de riesgos clave

  ---------------------------------------------------------------------------------------------------------------------------------------------------------------
     Nº Tipo               Riesgo           Causa/Contexto        Prob.   Impacto   Severidad  Responsable      Indicadores de   Respuesta (Prevención +
                                                                                                                alerta           Contingencia)
  ----- ------------------ ---------------- -------------------- ------- --------- ----------- ---------------- ---------------- --------------------------------
     R1 Técnico            Errores en       Ambigüedad del        Media    Alta       Alta     Backend/IA       Aumento de       **Prev.:** validadores de
                           NL→SQL/Excel que lenguaje natural;                                                   consultas        esquema, tests unitarios de
                           generen          esquemas                                                            fallidas;        prompts, mostrar siempre la
                           resultados       heterogéneos                                                        feedback         SQL/expresión generada para
                           incorrectos                                                                          negativo         auditoría. **Cont.:** fallback
                                                                                                                                 determinístico
                                                                                                                                 (`make_plan_rule_based`),
                                                                                                                                 revisión manual rápida, hotfix
                                                                                                                                 de few-shots.

     R2 Seguridad          Accesos no       Configuración         Media    Alta       Alta     Seguridad        Alertas de auth, **Prev.:** JWT ya implementado,
                           autorizados o    inadecuada, tokens                                                  IPs anómalas,    uso de HTTPS, CORS estricto,
                           exposición de    comprometidos                                                       picos de uso     principio de privilegios mínimos
                           datos                                                                                                 (admin sube datos; usuarios solo
                                                                                                                                 lectura). **Cont.:** rotación de
                                                                                                                                 claves, revocación de tokens,
                                                                                                                                 bloqueo temporal, auditoría.

     R3 Cumplimiento       Uso de datos     Datos de RR. HH. o    Baja     Alta       Alta     PO / Legal       Solicitudes de   **Prev.:**
                           personales sin   clientes                                                            borrado,         anonimización/pseudonimización
                           salvaguardas                                                                         auditorías       en demos, acuerdos de
                                                                                                                                 procesamiento de datos, logs.
                                                                                                                                 **Cont.:** retirada inmediata de
                                                                                                                                 dataset, reporte y plan de
                                                                                                                                 remediación.

     R4 Costos de IA       Sobrecostos por  Crecimiento de        Alta     Media      Alta     Finanzas/Infra   ARPU ↓,          **Prev.:** límites por plan,
                           uso del LLM      usuarios/consultas                                                  costo/consulta ↑ cache de respuestas, batching,
                                                                                                                                 monitor de consumo. **Cont.:**
                                                                                                                                 degradación graciosa a modelos
                                                                                                                                 más baratos, cuotas diarias,
                                                                                                                                 upsell a planes superiores.

     R5 Dependencia de     Cambios/caídas   Políticas, precios o  Media    Alta       Alta     Backend          Tiempos de       **Prev.:** abstracción de
        terceros           en API (OpenAI)  downtime                                                            respuesta altos; proveedor, variables para
                                                                                                                errores 5xx      endpoint/modelo. **Cont.:**
                                                                                                                                 conmutación a alternativos,
                                                                                                                                 incremento de uso de fallback
                                                                                                                                 determinístico, cola de
                                                                                                                                 reintentos.

     R6 Desempeño/Escala   Latencia elevada Consultas complejas;  Media    Media      Media    Infra            T99\>p95         **Prev.:** perfiles de
                           con más          I/O remoto                                                          objetivo         consultas, índices DB, caching,
                           concurrencia                                                                                          autoscaling/Docker. **Cont.:**
                                                                                                                                 rate limiting temporal,
                                                                                                                                 partición de cargas,
                                                                                                                                 optimización de endpoints
                                                                                                                                 críticos.

     R7 Adopción           Baja confianza   "Caja negra" de la    Media    Media      Media    Producto         Baja retención,  **Prev.:** transparencia
                           de usuarios no   IA                                                                  tickets de dudas (mostrar SQL/Pandas), ejemplos
                           técnicos                                                                                              iniciales, mensajes de error
                                                                                                                                 claros. **Cont.:** guías in-app,
                                                                                                                                 tutoriales, mejoras de
                                                                                                                                 onboarding y FAQ (US12).

     R8 Calidad de datos   Datos            Orígenes mixtos       Media    Media      Media    Admin de datos   Aumento de       **Prev.:** validaciones al subir
                           incompletos o    (Excel/SQL)                                                         nulls/errores    Excel, perfiles de calidad.
                           inconsistentes                                                                                        **Cont.:** marcar columnas
                                                                                                                                 problemáticas, sugerir limpieza,
                                                                                                                                 bloquear cargas inválidas.

     R9 Alcance del        Expectativas de  Comparación con       Media    Media      Media    Producto         Solicitudes de   **Prev.:** posicionamiento claro
        producto           BI avanzado      Power BI/Tableau                                                    features fuera   (NL→consulta, no dashboards
                                                                                                                de alcance       complejos). **Cont.:** hoja de
                                                                                                                                 ruta de visualizaciones simples
                                                                                                                                 y export (US10), integraciones
                                                                                                                                 futuras.

    R10 Roadmap            Retrasos en      Capacidades del       Media    Media      Media    PM               Desviaciones del **Prev.:** sprints con criterios
                           épicas US/Epics  equipo/tiempos                                                      cronograma       de "done", priorización por
                                                                                                                                 valor/riesgo. **Cont.:** recorte
                                                                                                                                 de alcance, mover nice-to-have a
                                                                                                                                 backlog, enfocarse en US de
                                                                                                                                 seguridad/fiabilidad.
  ---------------------------------------------------------------------------------------------------------------------------------------------------------------

## 8.2 Plan específico por dimensión

-   **Seguridad y cumplimiento:** mantener "seguridad por diseño" (admin
    gestiona orígenes; usuarios solo lectura), rotación de JWT, métricas
    de acceso, y playbook de respuesta a incidentes (72h).
-   **Fiabilidad IA:** suite de pruebas de prompts (golden prompts),
    auditoría interna de consultas, y modo "siempre mostrar query" para
    trazabilidad.
-   **Costos:** tablero de costos por cliente y por consulta; ajuste de
    precio/plan si el margen \< 20%.
-   **Escalabilidad:** empaquetado con Docker/Docker-Compose (listo),
    plan de pasar a orquestador si concurrencia \> N usuarios
    simultáneos.
-   **Producto/Adopción:** reforzar onboarding con ejemplos de preguntas
    (ya presente), mensajes de error accionables (US14), e historial de
    consultas (US11).

## 8.3 Matriz de riesgo (resumen)

-   **Altos (acción inmediata):** R1, R2, R5, R4\
-   **Medios (monitoreo activo):** R6, R7, R8, R10\
-   **Bajos (revisión periódica):** R3, R9

------------------------------------------------------------------------

# 9. Conclusión -- Viabilidad del Proyecto

## 9.1 Viabilidad técnica

-   **Estado actual:** prototipo funcional con **FastAPI (Python)**,
    **LangChain + LLM**, **Pandas**, **SQLAlchemy**,
    **React/TypeScript** y componentes propios (Logo, NavBar,
    DataTable). Conversión **NL→SQL** (MySQL) y **NL→Pandas**
    (Excel/CSV) con **fallback determinístico** ya implementado.
-   **Seguridad por diseño:** JWT activo, CORS configurado, separación
    admin/usuario (uploads vs. solo lectura).
-   **Roadmap realista:** épicas y US priorizadas (voz, historial,
    errores, exportación) con cronograma semanal.

**Conclusión técnica:** ✔️ Viable. La arquitectura, el código y el MVP
demuestran factibilidad y escalabilidad gradual.

## 9.2 Viabilidad económica

-   **Presupuesto pre-operacional:** \~**USD 46.760** primer año (equipo
    simbólico, infraestructura, API, marketing, legal).
-   **Estructura de costos:** fijos mensuales \~**USD 3.420**; variables
    \~**USD 38**/cliente/mes (IA, soporte, infra extra, pagos).
-   **Ingresos:** plan **SaaS Pro a USD 49/mes** por cliente.
-   **Punto de equilibrio:** \~**180 clientes**; proyección de llegar
    cerca al mes 12 (\~170 clientes, pérdida marginal) y ser rentables
    en mes 13; a 24 meses (\~400 clientes) margen mensual positivo
    (\~USD 3.080).

**Conclusión económica:** ✔️ Viable con crecimiento sostenido; el plan
de marketing (SEO, demos, freemium, referrals y alianzas universitarias)
es coherente con adquisición orgánica y CAC bajo.

## 9.3 Viabilidad operativa

-   **Enfoque en no técnicos:** interfaz conversacional + ejemplos de
    preguntas; reduce dependencia del equipo técnico.
-   **Procesos:** roles claros (admin vs. usuario), exportación de
    resultados prevista, y guía/FAQ para autoservicio.
-   **Despliegue:** contenedores listos; facilidad de piloto en pymes y
    departamentos (Finanzas, RR. HH., Marketing, Operaciones).

**Conclusión operativa:** ✔️ Viable. El modelo reduce tiempos de
respuesta y cuellos de botella internos.

## 9.4 Limitaciones y cómo se gestionan

-   **Visualización avanzada:** no compite con Power BI/Tableau en
    dashboards; se gestiona con export y visualizaciones simples en
    roadmap.
-   **Dependencia de LLM:** mitigada con fallback determinístico y
    posibilidad de multi-proveedor.
-   **Calidad de datos:** se mitiga con validaciones y señalización de
    problemas al usuario.

## 9.5 Juicio final de viabilidad

El proyecto **DataChat** es **viable técnica, económica y
operativamente**. Existe un **MVP funcional**, un **nicho claro**
(autonomía de usuarios no técnicos en datos SQL/Excel), y un **camino de
crecimiento** con riesgos controlados mediante medidas concretas
(seguridad por diseño, costos monitorizados y transparencia de
consultas).
