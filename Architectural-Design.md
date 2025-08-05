## 1.1 Scope
The MVP of the project will consist of a web application that allows non-technical users to interact with a structured database (such as MySQL or Excel) through a chatbot capable of interpreting natural language questions. Its main goal is to demonstrate that it is possible to retrieve relevant information without needing to understand SQL or the internal structure of the database. To achieve this, the system will include a simple interface where users can ask questions, a backend that transforms those questions into structured queries (using basic rules or a language model like GPT), and a data connection layer that retrieves and formats the responses. The MVP will focus exclusively on data reading with simple queries (such as filters, counts, and listings), leaving out more complex features like multiple user authentication, advanced visualizations, or complex analytics. This initial version aims to validate the usefulness and technical feasibility of the approach, as well as gather real user feedback on the experience of querying data in a natural and intuitive way.

## 1.2 Dimensiones del sistema y Requisitos no funcionales
The system is designed, initially, for use in business support environments, where users without technical knowledge need to access information stored in structured databases, but in the future it could be used for educational and academical purposes due to it's simple and intuitive interface. In it's MVP version, the system is expected to be used by a small number of concurrent users (local usage in companies and business), with a moderate request volume estimated at approximately 1 to 2 queries per second during peak hours. In the future, the system could scale to support more demanding scenarios, but at this stage, simplicity and service stability are the top priorities.

In terms of performance, the system is expected to respond to each query in an average time of 1 to 3 seconds, including natural language processing, transformation into a structured query (SQL or logic over Excel), execution of that query, and presentation of the response.

These requirements define the operational scope of the system in its first version, focusing on delivering a functional, reliable, and accessible experience:

### Usability
* Intuitive interface: The interface must be clear and easy to use without prior training.
* * Acceptance criterion: A user with no prior experience can make a query without external help.
* Natural language support: The system must accept queries in natural language and return readable responses.
* * Acceptance criterion: The system successfully handles a typical natural language query.

### Accessibility
* Access through modern browsers: The system must work on modern desktop and mobile browsers.
* * Acceptance criterion: The system loads and accepts queries on Chrome, Firefox, Edge, and mobile browsers.

### Security
* Input validation: The system must validate input data to avoid errors and malicious queries.
* * Acceptance criterion: Malformed or malicious inputs (e.g., SQL injection) are rejected safely.
* Query sanitization: All queries must be sanitized before being executed on the database.
* * Acceptance criterion: Security tests show that SQL injection attempts are neutralized.
* Basic access control (if networked): If accessed over a network, the system must use HTTPS and require basic authentication.
* * Acceptance criterion: Remote access requires credentials and is secured via HTTPS.

### Maintainability and Scalability
* Modular architecture: The system must allow components (e.g., NLP engine or database) to be replaced independently.
* * Acceptance criterion: Replacing the NLP module does not require major changes to the rest of the system.
* Scalable design: The architecture should support an increase in users or request volume with minimal infrastructure changes.
* * Acceptance criterion: The system continues to perform correctly when user load doubles.

### Availability and Reliability
* 95% uptime in tests: The system should maintain over 95% uptime during tests and demonstrations.
* * Acceptance criterion: Test logs confirm system uptime ≥ 95%.
* No high availability for MVP: High-availability schemes are not implemented in this version.
* * Acceptance criterion: The system runs in a single instance environment without redundancy and remains functional.

### Performance
* 1 to 3 seconds response time: The system must process and respond to queries within 1 to 3 seconds, including NLP, query generation, and result rendering.
* * Acceptance criterion: 95% of queries return results in ≤ 3 seconds under test conditions.
* 1–2 queries per second load: The system must handle this volume during peak hours.
* * Acceptance criterion: The system processes 1–2 queries/second without failure during simulated load.


## 1.3 Modelado del dominio
Main Entities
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

## 1.4 Descripción de los componentes

### Frontend (Web Interface)
The graphical interface where users interact with the chatbot by typing their natural language questions.
#### Responsibilities:
* Display the chat interface.
* Send user questions to the backend API.
* * Display answers (tables or formatted responses).

#### Technologies:
* React.js (or Vue.js, depending on your stack)
* HTML/CSS, JavaScript
* Axios or Fetch for API requests

### Chatbot Controller (Frontend-Backend Middleware)
Handles the interaction between the user and the NLP processing backend.
#### Responsibilities:
* Receive the user’s message from the frontend.
* Send it to the NLP engine.
* Manage conversation context (if necessary).

#### Technologies:
* Node.js, FastAPI or Flask (as backend framework)
* Express.js (if Node is used)

### NLP Engine
Natural Language Processing module that interprets the user’s question and converts it into a structured query (SQL or Excel logic).
#### Responsibilities:
* Detect user intent.
* Extract keywords or semantic meaning.
* Generate a structured query.

#### Technologies:
* OpenAI GPT API (e.g., gpt-4 or gpt-3.5-turbo)
* LangChain (optional, for orchestration)
* Custom rules/templates for basic logic

### Query Translator
Converts the interpreted intent into a valid SQL query (for MySQL) or logic applicable to Excel files.
#### Responsibilities:
* Map entities and fields.
* Validate query structure.
* Handle different data source types (SQL vs Excel).

#### Technologies:
Python or Node.js logic layer
SQLAlchemy (for dynamic SQL generation)
Pandas (for Excel operations)

### Data Connector
Interfaces with external data sources (MySQL databases or Excel files).
#### Responsibilities:
* Establish database connections.
* Load Excel files into memory.
* Execute structured queries and retrieve results.

#### Technologies:
* MySQL Connector, SQLAlchemy
* Pandas (for reading .xlsx or .csv files)

### Response Formatter
Takes the raw query result and formats it for user-friendly display (e.g., tables, summaries).
#### Responsibilities:
* Transform data into HTML tables or readable text.
* Handle errors or no-result scenarios gracefully.

#### Technologies:
* Python or JavaScript module
* JSON-to-HTML converters

### Storage Layer (Optional for MVP)
Persists previous queries, chat history, or uploaded data sources.
#### Responsibilities:
Store query logs.
Save uploaded Excel files.
Maintain session context if needed.

#### Technologies:
SQLite or PostgreSQL (for chat logs or config)
local filesystem (for Excel file storage)

### Component Interaction Flow (Simplified)
* User enters question → Frontend
* Sends request → Chatbot Controller
* NLP Engine interprets → Query Translator builds query
* Query executes → Data Connector
* Result formats → Response Formatter
* Answer is displayed → Frontend

## 1.5 Diagrama de componentes del sistema
