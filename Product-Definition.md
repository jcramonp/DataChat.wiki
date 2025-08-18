# Section 1. Project Overview
## 1.1 Problem description and its software solution

The problem to be solved was proposed by the company SoftServe, which identified a common challenge within its internal operations: non-technical employees often need to retrieve information from the company’s data sources but lack the knowledge to write SQL queries or interact directly with database systems. This creates a dependency on technical staff and slows down workflows and decision-making.

To address this need, we propose the development of an AI-powered conversational interface, a chat system that allows users to ask questions in natural language and receive accurate, real-time responses based on data stored in the company’s databases or in spreadsheets uploaded by the administrator. For example, a user might ask: “How many people have both an email and a phone number associated, and are over 30 years old?” The system will interpret the intent behind the question, translate it into a valid SQL query (or process the spreadsheet accordingly), execute it, and return the results in a clear and friendly format.

This software solution makes data more accessible to all employees, regardless of their technical background, and reduces the burden on engineering teams for routine data requests. Ultimately, it empowers decision-making at all levels of the organization by simplifying how users interact with data, whether from structured databases or external files.

## 1.2 People and their roles within the project
| Name                       | Institutional Email                | Role                        |
|----------------------------|-------------------------------------|-----------------------------|
| Valentina Castro Pineda |      vcastrop1@eafit.edu.co            |Scrum Master                    |
| Juan Camilo Ramón Pérez | jcramonp@eafit.edu.co              | Developer                       |
| Esteban Jacob Romero Ríos | ejromeror@eafit.edu.co              | Developer                       |
| Nicolás Saldarriaga Valencia | nsaldarriv@eafit.edu.co              | Developer                       |
| León Jaramillo | ljaram@softserveinc.com              | Product Owner                    |

## 1.3 Target audience and context

<img width="791" height="411" alt="diagrama_de_contexto drawio" src="https://github.com/user-attachments/assets/eff493eb-7bf1-4ed2-91d8-ac0d7f9aa987" />

## 1.4 Description of the interaction process

<img width="1081" height="1011" alt="diagrama_de_flujo drawio (1)" src="https://github.com/user-attachments/assets/57570724-01cc-4333-9d3f-5ec5078096c3" />

## 1.5 Glossary of terms
| **Term**                  | **Definition** |
|---------------------------|---------------|
| **Relational Database (RDBMS)** | A database system that organizes data into tables with rows and columns, allowing relationships between them using primary and foreign keys. |
| **Query**                 | A request made to a database to retrieve or manipulate data. It can be written in SQL or expressed in natural language. |
| **Chatbot**               | A conversational interface that allows users to interact with a system using natural language, often powered by AI or predefined rules. |
| **NLP (Natural Language Processing)** | A field of artificial intelligence that enables systems to understand, interpret, and generate human language, crucial for converting natural language queries into SQL statements. |
| **API (Application Programming Interface)** | A set of functions and protocols that allow different systems or components to communicate with each other, e.g., between the chatbot and the query engine. |
| **Query Engine**          | The component that interprets and processes queries, converting natural language into SQL commands to interact with the database. |
| **SELECT**                | An SQL statement used to retrieve data from one or more tables in a database. It is the most common command for reading data. |
| **LLM (Large Language Model)** | An advanced AI model trained on vast amounts of text data that can understand and generate human-like language, useful for interpreting complex queries. |

# Section 2. Determination of Needs
## 2.1 Functional Requirements
The following functional requirements were defined by the team based on the user stories created in response to the product owner's requests. These requirements were developed between June 5th and 6th, with the participation of all team members.
* **FR01**: Administrator Registration
* **FR02**: Administrator View
* **FR03**: Database Connections
* **FR04**: User Registrarion and Login
* **FR05**: Explore Connected Datasheets
* **FR06**: Natural Language Search
* **FR07**: Natural Language to SQL Transformation
* **FR08**: Tabular Results Display
* **FR09**: Graphical Results Visualization
* **FR10**: Export Results
* **FR11**: Query History
* **FR12**: Apply Filters to Results
* **FR13**: AI Assistance Chat
* **FR14**: Error Handling and Feedback
* **FR15**: User Session Management
* **FR16**: Basic Data Security
* **FR17**: Display Customization
* **FR18**: Integration with External Sources
* **FR19**: Accesibility
* **FR20**: System Activity Logging

### Evidence of meeting
<img width="1280" height="890" alt="image" src="https://github.com/user-attachments/assets/74825a1b-b7df-42e2-b803-22d3393291ae" />


## 2.2 Background screening
### 1. Microsoft Power BI Q&A
- **URL:** [https://powerbi.microsoft.com](https://powerbi.microsoft.com)  
- **Description:** Allows users to ask questions in natural language and receive answers as data visualizations or tables, without writing SQL queries.  
- **Difference from Our App:** Focused on business intelligence and dashboards, not on direct conversational interaction with a relational database or excel.  
- **Image:**  
  <img width="1082" height="410" alt="image" src="https://github.com/user-attachments/assets/dded2de6-9c5d-4e34-b38d-f3065223fe36" />

---

### 2. ChatGPT with Database Plugins
- **URL:** [https://chat.openai.com](https://chat.openai.com)  
- **Description:** Uses a conversational interface to translate natural language questions into SQL queries and returns structured results from relational databases.  
- **Difference from Our App:** Requires plugins or custom integrations; our app is built specifically for the company’s excel sheets such as xlsx and databases with tailored permissions and context.  
- **Image:**  
   <img width="921" height="410" alt="image" src="https://github.com/user-attachments/assets/99a62bd2-b517-4403-8db8-119e53df256e" />

---

### 3. Tableau Ask Data
- **URL:** [https://www.tableau.com](https://www.tableau.com)  
- **Description:** Enables users to type questions in natural language to explore and analyze data without knowing the database schema or query syntax.  
- **Difference from Our App:** Primarily for data analytics and visualization; our app focuses on simple query responses via chat, making it more accessible to non-technical staff.  
- **Image:**  
  <img width="545" height="288" alt="image" src="https://github.com/user-attachments/assets/3ff854d8-c849-4abb-9905-2652148eb6cc" />



# Sección 3. User Story Mapping & Product Backlog
## 3.1 User Story Mapping

<img width="1000" height="333" alt="USR_DataChat drawio (1)" src="https://github.com/user-attachments/assets/07cd5f03-8abb-4ff9-8f9a-afd636261aa9" />

## 3.2 Backlog
[Project Backlog](https://github.com/users/jcramonp/projects/6/views/2?sliceBy%5BcolumnId%5D=Labels)

## 3.3 Sprint 1 Planning
# Sprint 1 – Core Functionality: Natural Language Querying

This sprint focuses on implementing the core functionality of the system: querying databases using natural language, without requiring user authentication. User stories related to other sprints have their description and acceptance criteria in the project’s backlog. 

---

## US06: Natural Language Search

**Description:**  
The user can write in natural language to search for specific information.

**Tasks:**
- Create an input box for natural language queries.
- Integrate a parser or model to interpret user intent.
- Process the query and forward it to the transformation module.

**Acceptance Criteria:**
- User can type questions like: "How many customers are in Bogotá?"
- The system interprets the intent correctly.
- The query is converted appropriately.

**Effort Estimate:** 8 points  
**Assignee:** Ramón

---

## US07: Natural Language to SQL/Excel Transformation

**Description:**  
The system shows the translation from natural language to SQL query or Excel command.

**Tasks:**
- Design or integrate a NL → SQL transformation module.
- Execute the resulting SQL query on the connected database.

**Acceptance Criteria:**
- The final user only sees the SQL query/Excel command, once the answer is been given.

**Effort Estimate:** 8 points  
**Assignee:** Esteban

---

## US08: Tabular Results Display

**Description:**  
Display the search or query results in a table format.

**Tasks:**
- Design an HTML table to display query results.
- Bind this table to the SQL query result.
- Implement pagination or scrolling if necessary.

**Acceptance Criteria:**
- Results are clearly displayed in a table.
- Pagination is available for large results.
- No SQL or technical details are shown to the user.

**Effort Estimate:** 3 points  
**Assignee:** Valentina

---

## US09: Results display

**Description:**  
The system will translante from SQL/Excel results to natural language based on the user question.

**Tasks:**
- Create a function to transform SQL/Excel query results into natural language sentences.
- Ensure the generated answer is clear and aligned with the user’s original question.
- Test with different query outputs to validate readability and correctness.

**Acceptance Criteria:**
- The answer given by the system in a way that helps the user to understand the result from the SQL query/Excel command.

**Effort Estimate:** 3 points  
**Assignee:** Nicolás

---

## US13: Random starting Prompts

**Description:**  
When the system is used, there are some prompts at the top of the chat that can guide the user with some of the options it can ask to the chatbot related to databases information.

**Tasks:**
- Create a set of predefined prompt suggestions related to database queries.
- Implement randomization logic so prompts change each time the user enters the system.
- Add functionality for prompts to be clickable and automatically sent to the main chat.

**Acceptance Criteria:**
- The prompts randomize every time the user enters the system.
- It can guide the user in navigating the system.
- When the user click them, they execute in the main chat.

**Effort Estimate:** 6 points  
**Assignee:** Nicolás

---

## US18: Delete/add chat

**Description:**  
The system will have a delete button in the top that deletes the current chat.

**Tasks:**
- Add a delete button in the top navigation bar.
- Implement functionality to remove the current chat and reset the interface.
- Test that a new chat session is created after deletion.

**Acceptance Criteria:**
- The system will allow the user to delete the current chat at any time and create a new one.

**Effort Estimate:** 4 points  
**Assignee:** Valentina

---

## Sprint 1 Summary

| User Story | Effort Estimate | Assignee |
|------------|-----------------|----------|
| US06 – Natural Language Search | 8 points | Ramón|
| US07 – Natural Language to SQL/Excel Transformation | 8 points | Esteban|
| US08 – Tabular Results Display | 3 points | Valentina|
| US09 – Results display | 3 points | Nicolás|
| US13 – Random starting Prompts | 6 points | Nicolás|
| US18 – Delete/add chat | 4 points | Valentina|
| **Total Effort** | **32 points** | — |