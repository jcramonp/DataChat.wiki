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

### 1.4 Components Description (actualizado)

## **Frontend (Web Interface)**
La interfaz gráfica donde los usuarios interactúan con el chatbot escribiendo preguntas en lenguaje natural.
-   **Responsibilities**:
    -   Mostrar la landing page, conexión y chat.
    -   Enviar preguntas y parámetros de conexión al backend (`/chat`).
    -   Renderizar las respuestas en texto y tablas paginadas.

-   **Technologies**:
    -   React + TypeScript (Vite).
    -   HTML/CSS, componentes personalizados (`DataTable`, `NavBar`, etc.).
    -   `fetch` para consumir el backend (`api.ts`/`api.js`).

* * * * *

## **Chatbot Controller (Backend API)**
Capa intermedia que recibe la pregunta desde el frontend y la envía al motor NLP para generar una consulta.
-   **Responsibilities**:
    -   Exponer el endpoint `/chat` protegido con JWT.
    -   Validar y enrutar la petición al módulo correcto (MySQL o Excel).
    -   Manejar opciones (idioma, número máximo de filas).

-   **Technologies**:
    -   FastAPI (`app_min.py`).
    -   JWT con `pyjwt`.
    -   Pydantic para validación de requests/responses.

* * * * *

### **NLP Engine**
Módulo que interpreta la pregunta en lenguaje natural y la convierte en un plan estructurado (operación, columnas, filtros).
-   **Responsibilities**:
    -   Detectar la intención (conteo, promedio, suma, etc.).
    -   Identificar columnas relevantes y posibles filtros.
    -   Construir un plan JSON válido (con fallback a reglas manuales).

-   **Technologies**:
    -   LangChain + `ChatOpenAI`.
    -   Few-shot prompting + reglas deterministas.

* * * * *

### **Query Translator**
Convierte el plan estructurado en una consulta ejecutable.
-   **Responsibilities**:
    -   Para **MySQL**: generar SQL válido con `SELECT`, añadir `LIMIT`, bloquear operaciones peligrosas.
    -   Para **Excel/CSV**: generar expresiones Pandas (o fallback directo del LLM).

-   **Technologies**:
    -   LangChain (prompts SQL y Pandas).
    -   Sanitización con expresiones regulares.
    -   Funciones propias (`build_pandas_expr`, `sanitize_sql`).

* * * * *

### **Data Connector**
Ejecuta las consultas en la fuente de datos correspondiente.
-   **Responsibilities**:
    -   Conectarse a MySQL con `SQLAlchemy` y ejecutar la query.
    -   Leer archivos Excel/CSV con Pandas y aplicar expresiones.
    -   Extraer esquemas y tipos de columnas para dar contexto al LLM.

-   **Technologies**:
    -   SQLAlchemy (MySQL).
    -   Pandas (Excel/CSV).
    -   Inspección de esquemas (`inspect`, `read_excel`, `read_csv`).

* * * * *

### **Response Formatter**
Transforma los resultados en una respuesta amigable para el usuario.
-   **Responsibilities**:
    -   Empaquetar filas y columnas en objetos `ChatResponse`.
    -   Generar texto breve en español/inglés: "Mostrando X filas".
    -   Gestionar casos de error (SQL inválido, columna inexistente, etc.).

-   **Technologies**:
    -   FastAPI + Pydantic (`ChatResponse`, `TableData`).
    -   DataFrames de Pandas → JSON.

* * * * *

### **Storage Layer (futuro, no en MVP)**
Actualmente no se guarda historial ni datasets en el servidor.
-   **Responsibilities (futuras)**:
    -   Persistir queries y logs.
    -   Almacenar archivos Excel subidos.
    -   Mantener sesiones de chat.

-   **Technologies**:
    -   PostgreSQL.
    -   File system / S3 para ficheros.

* * * * *

**Component Interaction Flow (real en la app)**

1.  Usuario ingresa pregunta → **Frontend React**.
2.  Frontend envía request `POST /chat` con JWT + datasource + options → **FastAPI Controller**.
3.  Backend llama al **NLP Engine (LangChain/LLM)** para generar un plan.
4.  **Query Translator** produce SQL o Pandas code.
5.  **Data Connector** ejecuta sobre MySQL (SQLAlchemy) o Excel (Pandas).
6.  **Response Formatter** empaqueta la tabla y el código generado.
7.  Respuesta en JSON → **Frontend**, que muestra texto + tabla en **DataTable**.

## 1.5 Components of the system diagram

<img width="670" height="494" alt="image" src="https://github.com/user-attachments/assets/57d7076d-b39c-475c-9874-6437df50f70c" />
