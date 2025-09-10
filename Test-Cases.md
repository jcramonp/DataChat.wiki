# Test Cases
## US06 — Natural language interpretation

**Description:** The user can write in natural language to search for specific information.  

### Acceptance Criteria (Established)
1. **Semantic understanding**  
   *Given* a dataset schema, *when* the user asks a valid question in natural language, *then* the system identifies the intent and maps it to the dataset fields.  

2. **Disambiguation**  
   *Given* an ambiguous question, *when* multiple fields could match, *then* the system prompts the user to clarify before executing.  

3. **Tolerance to variations**  
   *Given* synonyms or minor spelling errors, *when* the query is processed, *then* the system interprets the intent correctly with high accuracy.  

---

### Test Cases

### CP-06-01 — Semantic understanding (hire year)
- **Objective:** Map NL question to correct fields/filters.  
- **Preconditions:** Schema loaded.  
- **Test data:** `Show employees hired in 2025`  
- **Expected:** Intent “filter employees by year of hire”; mapping → table `empleados`, fields `nombre`, `fecha_ingreso`; filter `YEAR(fecha_ingreso)=2025` (no join required).

---

### CP-06-02 — Disambiguation (ambiguous “location”)
- **Objective:** Prompt for clarification when a term maps to multiple fields.  
- **Preconditions:** Schema loaded.  
- **Test data:** `Show employees by location`  
- **Expected:** System prompts to choose between **`sedes.nombre`** and **`departamentos.nombre`** before executing any query.

---

### CP-06-03 — Synonyms/typos normalization
- **Objective:** Interpret intent despite variations.  
- **Preconditions:** Schema loaded.  
- **Test data:** `List staff in IT`, `emplados en Ventas`  
- **Expected:** Normalize “staff/emplados” → `empleados`, map “IT/Ventas” → `departamentos.nombre`; produce mapping consistent with:
  - `... JOIN departamentos d ON d.id = e.departamento_id WHERE d.nombre='IT'` (or `'Ventas'`).

---

### CP-06-04 — Out-of-scope question (negative)
- **Objective:** Graceful handling of unmappable intent.  
- **Test data:** `Compute graph centrality of employees`  
- **Expected:** No 5xx/crash; friendly guidance message suggesting valid fields (e.g., `nombre`, `salario`, `fecha_ingreso`, `sedes`, `departamentos`).

---

## US07 — Natural Language to SQL/Excel Transformation

**Description:** The system shows the translation from natural language to SQL query or Excel command.  

---

### Acceptance Criteria (Established)
1. **Query/command shown**  
   *Given* a valid natural language request, *when* the system processes it, *then* the user only sees the generated SQL query or Excel command.  

2. **No raw intermediate output**  
   *Given* the translation process, *when* the result is returned, *then* the user does not see raw logs, prompts, or intermediate model steps.  

---

### Test Cases

### CP-07-01 — Show SQL query after NL request
- **Objective:** Verify SQL is shown correctly.  
- **Preconditions:** Schema loaded.  
- **Test data:** `Show names and salaries of employees in Sales at Sede 1`  
- **Expected (SQL displayed to user):**
  ```sql
  SELECT e.nombre, e.salario
  FROM empleados e
  JOIN departamentos d ON d.id = e.departamento_id
  JOIN sedes s ON s.id = e.sede_id
  WHERE d.nombre = 'Ventas' AND s.nombre = 'Sede 1';

---

#### CP-07-02 — Show Excel command after NL request

**Objective**: Verify Excel command is displayed.

**Preconditions**: Export maps DB columns to Excel headers: Empleado, Genero, Edad, Salario, Sede, Departamento, FechaIngreso.

**Test data**: Sum salaries by department = Ventas

**Expected (Excel shown to user)**:
  ```sql
=SUMIFS(Salario, Departamento, "Ventas");
```

---

#### CP-07-03 — No raw intermediate results shown

- **Objective:** Ensure user only sees the final query/command.  
- **Preconditions:** System running normally.  
- **Test data:** `Show employees by department`  
- **Expected (AC: No raw intermediate output):** On UI, only the SQL/Excel command is visible. No debug logs, tokens, or backend steps are shown.

---

## US08 — Tabular Results Display

**Description:** Show the search or query results in table format.  

---

### Acceptance Criteria (Established)
1. **Clear and organized display**  
   *Given* a valid query result, *when* data is shown, *then* the system presents it in a table with proper headers, rows, and columns.  

2. **Pagination available**  
   *Given* a query with many rows, *when* results are shown, *then* the system provides pagination controls to navigate through the data.  

---

### Test Cases

#### CP-08-01 — Display results in table format
- **Objective:** Verify results are shown as a table.  
- **Preconditions:** Dataset schema loaded with table `employees`.  
- **Test data:** `List all employees with their department`  
- **Expected (AC: Clear and organized display):** A table is shown with headers (`name`, `department`) and rows with the corresponding values.  

---

#### CP-08-02 — Pagination with many results
- **Objective:** Verify pagination is enabled when results exceed page limit.  
- **Preconditions:** More than 50 records in dataset.  
- **Test data:** `List all employees`  
- **Expected (AC: Pagination available):** Results are shown in pages (e.g., 50 per page) with navigation controls (Next, Previous, Page numbers).  

---

#### CP-08-03 — Readability/formatting
- **Objective**: Ensure numeric/date formatting and no overflow.
- **Test data**: Show all employees with salary and hire date
- **Expected**: salaryright-aligned with two decimals; fecha_ingreso YYYY-MM-DD; responsive table without horizontal overflow.

---

## US09 — Results Display

**Description:** The system will translate from SQL/Excel results to natural language based on the user question.  

---

### Acceptance Criteria (Established)
1. **Readable answer**  
   *Given* the result of a SQL/Excel query, *when* the system presents the answer, *then* it is written in natural language that is easy to understand.  

2. **Consistency with user question**  
   *Given* a user’s natural language question, *when* results are returned, *then* the natural language answer directly corresponds to the original question’s intent.  

---

### Test Cases

#### CP-09-01 — Translate SQL result into natural language
- **Objective:** Verify results are shown in plain language.  
- **Preconditions:** Dataset `employees` with data available.  
- **Test data:** `How many employees joined in 2025?`  
- **Expected (AC: Readable answer):** System responds with: *query and total amount*  

---

#### CP-09-02 — NL aggregation by department (IT)
Objective: Provide NL summary for aggregation.
Test data: What is the average salary in the IT department?
Expected: Runs:
``` sql
SELECT AVG(e.salario) AS avg_salary
FROM empleados e
JOIN departamentos d ON d.id = e.departamento_id
WHERE d.nombre = 'IT';
```
NL answer shown: The average salary in the IT department is 7,456.50.

---

#### CP-09-03 — Handle empty results
- **Objective:** Ensure natural language output is clear when there are no matching rows.  
- **Preconditions:** Query expected to return zero records.  
- **Test data:** `Show employees hired in 1990`  
- **Expected (AC: Readable answer):** System responds with: *“No employees were hired in 1990.”*  

---

## US13 — Random Starting Prompts

**Description:** When the system is used, there are some prompts at the top of the chat that can guide the user with options related to database information.  

---

### Acceptance Criteria (Established)
1. **Randomization**  
   *Given* a user enters the system, *when* the chat loads, *then* the prompts shown are randomized each time.  

2. **Guidance**  
   *Given* prompts are visible, *when* the user reads them, *then* they help guide the user on what can be asked to the chatbot.  

3. **Execution on click**  
   *Given* a user clicks on a prompt, *when* the action is triggered, *then* the prompt is executed in the main chat as if the user had typed it.  

---

### Test Cases

#### CP-13-01 — Prompts guide the user
- **Objective:** Verify prompts provide relevant guidance.  
- **Preconditions:** Prompts visible at the top of chat.  
- **Test data:** Review prompt text such as *“Show me all employees hired this year”*.  
- **Expected (AC: Guidance):** Prompts are clear, relevant, and aligned with possible queries the system can handle.  

---

#### CP-13-02 — Prompt execution on click
- **Objective:** Verify that clicking a prompt executes it in chat.  
- **Preconditions:** Prompts displayed.  
- **Test data:** Click a prompt *“List total sales by region”*.  
- **Expected (AC: Execution on click):** The system sends the prompt text to the main chat input, executes the query, and displays results as if the user typed it.  

---

## US18 — Delete/Add Chat

**Description:** The system will have a delete button in the top that deletes the current chat.  

---

### Acceptance Criteria (Established)
1. **Delete current chat**  
   *Given* a user is in a chat session, *when* they click the delete button, *then* the current chat history is removed.  

2. **Start new chat**  
   *Given* the current chat is deleted, *when* the system refreshes, *then* a new empty chat session is started automatically.  

3. **Accessible anytime**  
   *Given* a user is in any state of the chat, *when* they click delete, *then* the action is always available without restrictions.  

---

### Test Cases

#### CP-18-01 — Delete chat history
- **Objective:** Verify delete button clears current chat.  
- **Preconditions:** Active chat with at least 3 messages.  
- **Test data:** Click the delete button.  
- **Expected (AC: Delete current chat):** All messages disappear, leaving an empty chat window.  

---

#### CP-18-02 — Start new chat after deletion
- **Objective:** Verify a new chat is created after deletion.  
- **Preconditions:** Chat deleted.  
- **Test data:** After deleting, type a new query.  
- **Expected (AC: Start new chat):** New conversation starts from scratch, without references to previous messages.  

---

#### CP-18-03 — Delete available anytime
- **Objective:** Verify delete button works in different states.  
- **Preconditions:** User may be mid-conversation or idle.  
- **Test data:** Press delete during a conversation.  
- **Expected (AC: Accessible anytime):** Current chat is removed and a new session starts immediately.  

---

# Testing and troubleshooting
### Test Cases

---

### CP-06-01 — Semantic understanding (hire year)
- **Objective:** Map NL question to correct fields/filters.  
- **Preconditions:** Schema loaded.  
- **Test data:** `Show employees hired in 2025`  
- **Expected:** Intent “filter employees by year of hire”; mapping → table `empleados`, fields `nombre`, `fecha_ingreso`; filter `YEAR(fecha_ingreso)=2025` (no join required).
- **Prueba:**
<img width="1919" height="600" alt="image" src="https://github.com/user-attachments/assets/dd797855-b960-46b2-8ed6-37610c0dbc5f" />

- **Resultado:** 
<img width="1919" height="600" alt="image" src="https://github.com/user-attachments/assets/3976a810-5ea5-4a85-b8d5-22a06b3b439a" />

---

### CP-06-02 — Disambiguation (ambiguous “location”)
- **Objective:** Prompt for clarification when a term maps to multiple fields.  
- **Preconditions:** Schema loaded.  
- **Test data:** `Show employees by location`  
- **Expected:** System prompts to choose between **`sedes.nombre`** and **`departamentos.nombre`** before executing any query.
- **Prueba:**
<img width="1919" height="600" alt="image" src="https://github.com/user-attachments/assets/e4575860-9e9c-4c58-ae20-5c7d4f78f83d" />

- **Resultado:** 
<img width="1919" height="600" alt="image" src="https://github.com/user-attachments/assets/468a7d2e-c744-4aba-8d50-1f079ef7c20d" />

---

### CP-06-03 — Synonyms/typos normalization
- **Objective:** Interpret intent despite variations.  
- **Preconditions:** Schema loaded.  
- **Test data:** `List staff in IT`, `emplados en Ventas`  
- **Expected:** Normalize “staff/emplados” → `empleados`, map “IT/Ventas” → `departamentos.nombre`; produce mapping consistent with:
  - `... JOIN departamentos d ON d.id = e.departamento_id WHERE d.nombre='IT'` (or `'Ventas'`).
- **Prueba:**
<img width="1919" height="600" alt="image" src="https://github.com/user-attachments/assets/39dd71cd-0998-4309-931b-8bf38d90fb04" />

- **Resultado:** 
<img width="1919" height="600" alt="image" src="https://github.com/user-attachments/assets/fbcd2740-d51e-4fe9-82e2-4b1b17f9f1a9" />

---

### CP-06-04 — Out-of-scope question (negative)
- **Objective:** Graceful handling of unmappable intent.  
- **Test data:** `Compute graph centrality of employees`  
- **Expected:** No 5xx/crash; friendly guidance message suggesting valid fields (e.g., `nombre`, `salario`, `fecha_ingreso`, `sedes`, `departamentos`).
- **Prueba:**
<img width="1919" height="600" alt="image" src="https://github.com/user-attachments/assets/15861737-41e0-4947-9cfc-1a74733906ef" />

- **Resultado:** 
<img width="1919" height="600" alt="image" src="https://github.com/user-attachments/assets/6931fb95-d551-4176-b3d1-ddaa157ea0f7" />

---

### CP-07-01 — Show SQL query after NL request
- **Objective:** Verify SQL is shown correctly.  
- **Preconditions:** Schema loaded.  
- **Test data:** `Show names and salaries of employees in Sales at Sede 1`  
- **Expected (SQL displayed to user):**
  ```sql
  SELECT e.nombre, e.salario
  FROM empleados e
  JOIN departamentos d ON d.id = e.departamento_id
  JOIN sedes s ON s.id = e.sede_id
  WHERE d.nombre = 'Ventas' AND s.nombre = 'Sede 1';
- **Prueba:**
<img width="1919" height="600" alt="image" src="https://github.com/user-attachments/assets/2b94555a-2951-42d0-b09e-6c3b9bbd4611" />

- **Resultado:** 
<img width="1919" height="600" alt="image" src="https://github.com/user-attachments/assets/9cf3c02d-b25a-4419-8859-90b871796042" />

---

#### CP-07-02 — Show Excel command after NL request

**Objective**: Verify Excel command is displayed.

**Preconditions**: Export maps DB columns to Excel headers: Empleado, Genero, Edad, Salario, Sede, Departamento, FechaIngreso.

**Test data**: show sum of all salaries by departments

**Expected (Excel shown to user)**:
  ```sql
=SUMIFS(Salario, Departamento, "Ventas");
```
- **Prueba:**
<img width="1919" height="600" alt="image" src="https://github.com/user-attachments/assets/b75d0c36-f977-48d8-ad72-68db70f9f985" />

- **Resultado:** 
<img width="1919" height="600" alt="image" src="https://github.com/user-attachments/assets/78a43695-bc6a-4c0b-99f6-24287c7b2da0" />

---

#### CP-07-03 — No raw intermediate results shown

- **Objective:** Ensure user only sees the final query/command.  
- **Preconditions:** System running normally.  
- **Test data:** `Show employees by department`  
- **Expected (AC: No raw intermediate output):** On UI, only the SQL/Excel command is visible. No debug logs, tokens, or backend steps are shown.
- **Prueba:**
<img width="1919" height="600" alt="image" src="https://github.com/user-attachments/assets/a4fe9adb-203e-4834-8034-6a445433b771" />

- **Resultado:** 
<img width="1919" height="600" alt="image" src="https://github.com/user-attachments/assets/845bda9a-fb33-482e-891a-75ea6aeb4a06" />

---
#### CP-08-01 — Display results in table format
- **Objective:** Verify results are shown as a table.  
- **Preconditions:** Dataset schema loaded with table `employees`.  
- **Test data:** `List all employees with their department`  
- **Expected (AC: Clear and organized display):** A table is shown with headers (`name`, `department`) and rows with the corresponding values. 
- **Prueba:**
<img width="1919" height="600" alt="image" src="https://github.com/user-attachments/assets/8c18bf4c-3ba4-42e1-8011-7400838ee540" />

- **Resultado:** 
<img width="1919" height="600" alt="image" src="https://github.com/user-attachments/assets/edae9dd1-4741-44e0-b747-6077277fcf4f" />

---
#### CP-08-02 — Pagination with many results
- **Objective:** Verify pagination is enabled when results exceed page limit.  
- **Preconditions:** More than 50 records in dataset.  
- **Test data:** `List all employees`  
- **Expected (AC: Pagination available):** Results are shown in pages (e.g., 50 per page) with navigation controls (Next, Previous, Page numbers).  
- **Prueba:**
<img width="1919" height="600" alt="image" src="https://github.com/user-attachments/assets/772892af-8c38-4f1d-a5f5-b9ae235b7a1f" />

- **Resultado:** 
<img width="1919" height="600" alt="image" src="https://github.com/user-attachments/assets/0ee2c523-798e-407b-8071-29e22058a27d" />

---
#### CP-08-03 — Readability/formatting
- **Objective**: Ensure numeric/date formatting and no overflow.
- **Test data**: Show all employees with salary and hire date
- **Expected**: salaryright-aligned with two decimals; fecha_ingreso YYYY-MM-DD; responsive table without horizontal overflow.
- **Prueba:**
<img width="1919" height="600" alt="image" src="https://github.com/user-attachments/assets/24cf6d3a-6aad-45a6-8205-d0a6f6c80586" />

- **Resultado:** 
<img width="1919" height="600" alt="image" src="https://github.com/user-attachments/assets/189c0946-67aa-4a74-acae-097b159efa37" />

---
#### CP-09-01 — Translate SQL result into natural language
- **Objective:** Verify results are shown in plain language.  
- **Preconditions:** Dataset `employees` with data available.  
- **Test data:** `How many employees joined in 2025?`  
- **Expected (AC: Readable answer):** System responds with: *query and total amount*  
- **Prueba:**
<img width="1919" height="600" alt="image" src="https://github.com/user-attachments/assets/cc0176ef-eb96-40cd-b40b-7c04223e3cf3" />

- **Resultado:** 
<img width="1919" height="600" alt="image" src="https://github.com/user-attachments/assets/a688f629-bd2c-4a76-b5c2-086e29b3d160" />

---
#### CP-09-02 — NL aggregation by department (IT)
Objective: Provide NL summary for aggregation.
Test data: What is the average salary in the IT department?
Expected: Runs:
``` sql
SELECT AVG(e.salario) AS avg_salary
FROM empleados e
JOIN departamentos d ON d.id = e.departamento_id
WHERE d.nombre = 'IT';
```
NL answer shown: The average salary in the IT department is 7,456.50.
- **Prueba:**
<img width="1919" height="600" alt="image" src="https://github.com/user-attachments/assets/eb83af5b-d617-45a0-97d4-ac7e7a991aa7" />

- **Resultado:** 
<img width="1919" height="600" alt="image" src="https://github.com/user-attachments/assets/8b03675e-1069-48b2-9990-caaaf8ce3828" />

---
#### CP-09-03 — Handle empty results
- **Objective:** Ensure natural language output is clear when there are no matching rows.  
- **Preconditions:** Query expected to return zero records.  
- **Test data:** `Show employees hired in 1990`  
- **Expected (AC: Readable answer):** System responds with: *“No employees were hired in 1990.”*  
- **Prueba:**
<img width="1919" height="600" alt="image" src="https://github.com/user-attachments/assets/13b996b5-0758-450a-99e6-1ddc553b6f90" />

- **Resultado:** 
<img width="1919" height="600" alt="image" src="https://github.com/user-attachments/assets/e33f3999-8cd4-484e-b1ed-736fd1fc5fec" />

---
#### CP-13-01 — Prompts guide the user
- **Objective:** Verify prompts provide relevant guidance.  
- **Preconditions:** Prompts visible at the top of chat.  
- **Test data:** Review prompt text such as *“Show me all employees hired this year”*.  
- **Expected (AC: Guidance):** Prompts are clear, relevant, and aligned with possible queries the system can handle. 
- **Resultado:** 
<img width="1919" height="600" alt="image" src="https://github.com/user-attachments/assets/a1966077-05e0-47fc-9093-51c342946a01" />

---
#### CP-13-02 — Prompt execution on click
- **Objective:** Verify that clicking a prompt executes it in chat.  
- **Preconditions:** Prompts displayed.  
- **Test data:** Click a prompt *“List total sales by region”*.  
- **Expected (AC: Execution on click):** The system sends the prompt text to the main chat input, executes the query, and displays results as if the user typed it. 
- **Resultado:** 
<img width="1919" height="600" alt="image" src="https://github.com/user-attachments/assets/fdef6f88-a5ac-41d4-ae9c-91fe83ace486" />

---
#### CP-18-01 — Delete chat history
- **Objective:** Verify delete button clears current chat.  
- **Preconditions:** Active chat with at least 3 messages.  
- **Test data:** Click the delete button.  
- **Expected (AC: Delete current chat):** All messages disappear, leaving an empty chat window.  
- **Prueba:**
<img width="1919" height="600" alt="image" src="https://github.com/user-attachments/assets/6fcbc480-0047-4fb6-86aa-dd7fc5156af5" />

- **Resultado:** 
<img width="1919" height="600" alt="image" src="https://github.com/user-attachments/assets/7a7d5ad7-79ac-46bb-bd84-cdbcd3b70ed0" />

---
#### CP-18-02 — Start new chat after deletion
- **Objective:** Verify a new chat is created after deletion.  
- **Preconditions:** Chat deleted.  
- **Test data:** After deleting, type a new query.  
- **Expected (AC: Start new chat):** New conversation starts from scratch, without references to previous messages.  
- **Prueba:**
<img width="1919" height="600" alt="image" src="https://github.com/user-attachments/assets/7a7d5ad7-79ac-46bb-bd84-cdbcd3b70ed0" />

- **Resultado:** 
<img width="1919" height="600" alt="image" src="https://github.com/user-attachments/assets/452caff4-f98d-41c5-988b-4ff1f1984f5e" />

---
#### CP-18-03 — Delete available anytime
- **Objective:** Verify delete button works in different states.  
- **Preconditions:** User may be mid-conversation or idle.  
- **Test data:** Press delete during a conversation.  
- **Expected (AC: Accessible anytime):** Current chat is removed and a new session starts immediately.  
- **Prueba:**
<img width="1919" height="600" alt="image" src="https://github.com/user-attachments/assets/3607818c-c9f8-4bd5-bc2b-671b853840dd" />

- **Resultado:** 
<img width="1919" height="600" alt="image" src="https://github.com/user-attachments/assets/445e233a-f34a-413e-96c8-3f90f010e78f" />

---

# HU-CP Connection Errors

| HU   | Acceptance Criteria              | CP        | Result | Bug ID |
|------|----------------------------------|-----------|--------|--------|
| US06 | Semantic understanding           | CP-06-01  | PASS      | —      |
| US06 | Disambiguation                   | CP-06-02  | PASS      | —      |
| US06 | Tolerance to variations          | CP-06-03  | PASS      | —      |
| US06 | Error handling (invalid)         | CP-06-04  | PASS      | —      |
| US07 | Query/command shown (SQL)        | CP-07-01  | FAIL    | #26    |
| US07 | Query/command shown (Excel)      | CP-07-02  | PASS      | —      |
| US07 | No raw intermediate output       | CP-07-03  | PASS      | —      |
| US08 | Clear and organized display      | CP-08-01  | PASS      | —      |
| US08 | Pagination available             | CP-08-02  | PASS      | —      |
| US08 | Table readability                | CP-08-03  | PASS      | —      |
| US09 | Readable answer                  | CP-09-01  | PASS      | —      |
| US09 | Consistency with user question   | CP-09-02  | PASS      | —      |
| US09 | Handle empty results             | CP-09-03  | PASS      | —      |
| US13 | Prompts randomized on load       | CP-13-01  | PASS      | —      |
| US13 | Prompts guide the user           | CP-13-02  | PASS      | —      |
| US13 | Prompt execution on click        | CP-13-03  | PASS      | —      |
| US18 | Delete current chat              | CP-18-01  | PASS      | —      |
| US18 | Start new chat after deletion    | CP-18-02  | PASS      | —      |
| US18 | Delete available anytime         | CP-18-03  | PASS      | —      |
