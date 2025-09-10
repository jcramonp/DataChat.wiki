## 1.1 Scope
DataChat will consist of a web application that allows non-technical users to interact with a structured database (such as MySQL or Excel) through a chatbot capable of interpreting natural language questions. It's main goal is to demonstrate that it is possible to retrieve relevant information without needing to understand SQL or the internal structure of the database. To achieve this, the system will include a simple interface where users can ask questions, a backend that transforms those questions into structured queries (using basic rules or a language model like GPT), and a data connection layer that retrieves and formats the responses. DataChat will focus exclusively on data reading with queries such as filters, counts, and listings. This initial version aims to validate the usefulness and technical feasibility of the approach, as well as gather real user feedback on the experience of querying data in a natural and intuitive way.

## 1.2 System definition and Non-functional requirements
DataChat is designed, initially, for use in business support environments, where users without technical knowledge need to access information stored in structured databases, due to its simple and intuitive interface. In it's MVP version, DataChat is expected to be used by a small number of concurrent users (local usage in companies and business), with a moderate request volume estimated at approximately 1 to 2 queries per second during peak hours. In the future, the system could scale to support more demanding scenarios, but at this stage, simplicity and service stability are the top priorities.

In terms of performance, the system is expected to respond to each query in an average time of 1 to 3 seconds, including natural language processing, transformation into a structured query (SQL or logic over Excel), execution of that query, and presentation of the response.

These requirements define the operational scope of the system in its first version, focusing on delivering a functional, reliable, and accessible experience:

### Usability
* Intuitive interface: The interface must be clear and easy to use without prior training.
* * Acceptance criterion: A user with no prior experience can make a query without external help.
* Natural language support: The system must accept queries in natural language and return readable responses.
* * Acceptance criterion: The system does the queries asked with no mistakes in 99% of the messages.

### Accessibility
* Access through modern browsers: The system must work on modern desktop and mobile browsers.
* * Acceptance criterion: The system loads and accepts queries on Chrome, Firefox, Edge, and mobile browsers.

### Security
* Input validation: The system must validate input data to avoid errors and modification queries.
* * Acceptance criterion: Malformed or modification queries inputs (e.g., SQL injection) are rejected 99% of the times.
* Basic access control: The system must use HTTPS and require basic authentication.
* * Acceptance criterion: Remote access requires credentials and is secured via HTTPS.

### Availability and Reliability
* 95% uptime in tests: The system should maintain over 95% uptime during tests and demonstrations.
* * Acceptance criterion: Test logs confirm system uptime ≥ 95%.

### Performance
* 1 to 3 seconds response time: The system must process and respond to queries within 1 to 3 seconds, including NLP, query generation, and result rendering.
* * Acceptance criterion: 95% of queries return results in ≤ 3 seconds under test conditions.
* 1–2 queries per second load: The system must handle this volume during peak hours.
* * Acceptance criterion: The system processes 1–2 queries/second without failure during simulated load.


## 1.3 Domain Modeling

### User
A person who interacts with the chatbot through the interface. No technical knowledge is required.
#### Attributes:
* ID
* Name 
* Query history 

### Natural Language Query (Question)
A question asked by the user in natural language.
#### Attributes:
* Query text
* Timestamp
* Associated user (if applicable)

### Interpretation Engine (NLP Engine)
Component that converts the user's question into a structured query.
#### Attributes:
* Takes a Question as input and generates a Structured Query.

### Structured Query
SQL query or Excel logic automatically generated from the user's question.
#### Attributes:
* Query text (SQL or Excel)
* Associated data source

### Data Source
Excel file or MySQL database uploaded by the user or administrator.
#### Attributes:
* Source type (Excel, MySQL)
* Name
* Location or connection string
* Schema (tables, fields, etc.)

### Response
The result delivered to the user after executing the query.
#### Attributes:
* Text/table result
* Timestamp
* Associated structured query

### Entity Relationships
* A User submits many Questions.
* A Question is transformed into a single Structured Query.
* A Structured Query is executed on a Data Source.
* A Structured Query produces a Response.
* A Data Source can be associated with multiple Structured Queries.

### Classes diagram
<img width="697" height="449" alt="diagramaClasesDataChat drawio (1)" src="https://github.com/user-attachments/assets/0b556a40-a83d-4ce8-866a-9a8d2cd067a1" />

## 1.4 Components Description
* * * * *

### **Frontend (Web Interface)**
The graphical interface where users interact with the chatbot by typing natural language questions.
-   **Responsibilities**:
    -   Display the landing page, connection panel, and chat.
    -   Send questions and connection parameters to the backend (`/chat`).
    -   Render answers in text and paginated tables.

-   **Technologies**:
    -   React + TypeScript (Vite).
    -   HTML/CSS, custom components (`DataTable`, `NavBar`, etc.).
    -   `fetch` for backend consumption (`api.ts`/`api.js`).

* * * * *

### **Chatbot Controller (Backend API)**
Intermediate layer that receives the question from the frontend and sends it to the NLP engine to generate a query.
-   **Responsibilities**:
    -   Expose the `/chat` endpoint secured with JWT.
    -   Validate and route the request to the correct module (MySQL or Excel).
    -   Handle options (language, maximum number of rows).

-   **Technologies**:
    -   FastAPI (`app_min.py`).
    -   JWT with `pyjwt`.
    -   Pydantic for request/response validation.

* * * * *

### **NLP Engine**
Module that interprets the natural language question and converts it into a structured plan (operation, columns, filters).
-   **Responsibilities**:
    -   Detect intent (count, average, sum, etc.).
    -   Identify relevant columns and possible filters.
    -   Build a valid JSON plan (with fallback to rule-based logic).

-   **Technologies**:
    -   LangChain + `ChatOpenAI`.
    -   Few-shot prompting + deterministic rules.

* * * * *

### **Query Translator**
Converts the structured plan into an executable query.
-   **Responsibilities**:
    -   For **MySQL**: generate valid SQL with `SELECT`, add `LIMIT`, block dangerous operations.
    -   For **Excel/CSV**: generate Pandas expressions (or fallback directly from the LLM).

-   **Technologies**:
    -   LangChain (SQL and Pandas prompts).
    -   Regex-based sanitization.
    -   Custom functions (`build_pandas_expr`, `sanitize_sql`).

* * * * *

### **Data Connector**
Executes queries against the corresponding data source.
-   **Responsibilities**:
    -   Connect to MySQL with `SQLAlchemy` and run queries.
    -   Read Excel/CSV files with Pandas and apply expressions.
    -   Extract schemas and column types to provide context to the LLM.

-   **Technologies**:
    -   SQLAlchemy (MySQL).
    -   Pandas (Excel/CSV).
    -   Schema inspection (`inspect`, `read_excel`, `read_csv`).

* * * * *

### **Response Formatter**
Transforms raw results into user-friendly responses.
-   **Responsibilities**:
    -   Package rows and columns into `ChatResponse` objects.
    -   Generate short text in Spanish/English: *"Showing X rows"*.
    -   Handle errors gracefully (invalid SQL, missing columns, etc.).

-   **Technologies**:
    -   FastAPI + Pydantic (`ChatResponse`, `TableData`).
    -   Pandas DataFrames → JSON.

* * * * *

### **Storage Layer (future, not in MVP)**
Currently, no history or datasets are stored on the server.
-   **Future Responsibilities**:
    -   Persist queries and logs.
    -   Store uploaded Excel files.
    -   Maintain chat session context.

-   **Technologies**:
    -   Docker Desktop
    -   File system for Excel files.

* * * * *

### **Component Interaction Flow**

1.  User enters a question → **Frontend React**.
2.  Frontend sends a `POST /chat` request with JWT + datasource + options → **FastAPI Controller**.
3.  Backend calls the **NLP Engine (LangChain/LLM)** to generate a plan.
4.  **Query Translator** produces SQL or Pandas code.
5.  **Data Connector** executes against MySQL (SQLAlchemy) or Excel (Pandas).
6.  **Response Formatter** packages the table and the generated code.
7.  JSON response → **Frontend**, which displays text + table in **DataTable**.

## 1.5 Components of the system diagram

<img width="670" height="494" alt="image" src="https://github.com/user-attachments/assets/57d7076d-b39c-475c-9874-6437df50f70c" />
<img width="3840" height="1898" alt="Untitled diagram _ Mermaid Chart-2025-09-10-191940" src="https://github.com/user-attachments/assets/9fbf71bb-1353-48f1-baf6-7099dc985074" />

