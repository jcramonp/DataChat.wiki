# Naming Conventions


## Backend (Python / FastAPI)  
- **Variables and functions**: `snake_case`  
  - Example: `require_jwt`, `make_plan_rule_based`, `answer_excel`.  
- **Classes (Pydantic models, FastAPI components)**: `PascalCase`  
  - Example: `ChatRequest`, `ChatResponse`, `PlanModel`.  
- **Constants**: `UPPER_SNAKE_CASE`  
  - Example: `JWT_SECRET`, `PLAN_SYSTEM`.  

📖 Reference: [PEP 8 – Python Naming Conventions](https://peps.python.org/pep-0008/#naming-conventions)  

---

## Frontend (React + TypeScript)  
- **Components**: `PascalCase`  
  - Example: `DataTable`, `NavBar`, `Logo`.  
- **Props and variables**: `camelCase`  
  - Example: `pageSizeOptions`, `setPageSize`, `withText`.  
- **File names**:  
  - Components: `PascalCase` (e.g., `MainPage.tsx`, `NotFound.tsx`).  
  - Styles: `PascalCase.css` aligned with the component name (e.g., `DataTable.css`, `NavBar.css`).  

📖 Reference: [Airbnb React/JSX Style Guide](https://airbnb.io/javascript/react/)  

---

## Styles (CSS)  
- **Class names**: `kebab-case` for readability and compatibility.  
  - Example: `.hero-card`, `.chat-card`, `.dt-wrapper`.  

📖 Reference: [CSS Naming Conventions (MDN)](https://developer.mozilla.org/en-US/docs/Learn/CSS/Building_blocks/Organizing)  

---

## Justification  
- Improves **readability** across a multi-language project.  
- Aligns with **official community standards** (PEP 8 for Python, Airbnb/React for JavaScript/TypeScript).  
- Facilitates **team collaboration**, reducing ambiguity in naming.  
- Ensures **consistency** between backend, frontend, and style definitions.  

# Static code analysis

## Backend (Python / FastAPI)  
### Tool: **Black**  
- **Black** is an opinionated automatic code formatter for Python.  
- It ensures consistent code style across the project without requiring manual adjustments.  

**Configuration:**  
- Used with default settings (`black .`) as recommended by the Python community.  
- Applies **PEP 8** guidelines automatically, including indentation, spacing, and line length.  

**Justification:**  
- Black is widely adopted in the Python ecosystem.  
- It enforces **PEP 8 naming and formatting standards** (documented in this wiki).  
- It provides automatic formatting, saving time and avoiding style debates.  

📖 Reference: [Black – The Uncompromising Code Formatter](https://black.readthedocs.io/)  

---

## Frontend (React + TypeScript)  

### Tool: **Prettier**  
- **Prettier** is an opinionated code formatter for JavaScript, TypeScript, and CSS.  
- It automatically formats code for consistent style across the frontend.  

**Configuration:**  
- Used with the recommended defaults (`prettier --write .`).  
- Handles indentation, quotes, trailing commas, and line breaks.  

**Justification:**  
- Prettier is the most widely used formatter in the React/TypeScript community.  
- Ensures consistent application of **camelCase, PascalCase, and kebab-case** naming conventions (documented in this wiki).  
- Eliminates style inconsistencies between developers by auto-formatting code.  

📖 Reference: [Prettier Documentation](https://prettier.io/)  

# Extras
## Branching Strategy
## Continuous Integration Pipeline
## Security and vulnerability analysis tools.
