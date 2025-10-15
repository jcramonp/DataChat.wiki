#  Automated Testing Strategy — DataChat

The **DataChat** project implements an automated testing strategy that guarantees the quality and proper functioning of the backend and frontend applications.  
All functionalities are covered by at least one automated test, ensuring stability and maintainability.

---

## Backend Tests

| **Functionality** | **Type of Test** | **Justification** |
|--------------------|------------------|--------------------|
| **Connection URI validation (`backend/core/connections.py`)** | **Unit** | Validates internal logic for connection string validation without relying on external services. Unit tests ensure isolated detection of errors and verify the base connection layer behavior. |
| **Role-Based Access Control (RBAC)** | **Unit** | Tests role and permission logic for admin and protected routes. Unit testing ensures that access rules are enforced correctly and users can only perform allowed actions. |
| **Admin connection creation (`/admin/connections`)** | **Integration** | Verifies the interaction between the endpoint, validation, and database layers. Integration testing ensures the entire creation flow (input → validation → response) functions properly. |
| **User profile retrieval (`/auth/me`)** | **Integration** | Ensures the endpoint returns the correct authenticated user data. Integration testing validates authentication flow, middleware, and response serialization. |
| **Query history listing (`/history`)** | **Integration** | Checks correct retrieval and serialization of history data. This test guarantees the API returns a valid list or dictionary according to the expected schema. |
| **Admin ping endpoint (`/admin/ping`)** | **Integration / RBAC** | Validates security enforcement — `401/403` without token and `200/204` with token. This test confirms that RBAC is properly applied in the authentication and routing layers. |
| **General routes and documentation (`/admin/ping`, `/docs`, `/redoc`)** | **Smoke / Integration** | Performs quick health checks ensuring that critical routes respond successfully and the app initializes without configuration errors. |

---

## Backend Test Results Summary

- **Total tests executed:** 10  
- **All tests passed successfully (10/10).**  
- **Global coverage:** 47%  
- **Warnings:** One minor warning from deprecated `Pydantic Config` class (safe to update in future release).  
- **No skipped tests.**  

---

## Extras (Quality Enforcement)

| **Requirement** | **Implementation** |
|------------------|--------------------|
| **Static Code Analysis Compliance** | The testing environment mocks `langchain_openai` dependencies using `MagicMock` to prevent external API initialization, reducing static analysis issues and false positives. |
| **CI/CD Integration** | Pytest can be integrated into the CI/CD pipeline (e.g., GitHub Actions) to automatically run:  `pytest backend/tests --cov=backend --cov-report=term-missing` on each pull request. Merges should be blocked if tests fail. |
| **Code Coverage Tracking** | Coverage reports generated with `pytest-cov` show untested lines. Current coverage is **47%**; new unit tests are planned to increase coverage on business logic modules. |

---

## Backend Test Summary

| **Test Type** | **Count** | **Purpose** |
|----------------|-----------|--------------|
| **Unit (Pytest)** | 5 | Validate backend logic and access-control rules in isolation, ensuring correctness of connection validation and RBAC modules. |
| **Integration (Pytest)** | 5 | Verify full API workflows (authentication, admin endpoints, history, and health routes) and their interactions with the FastAPI application. |

---

### Why These Were Chosen

- **Unit tests** provide fast feedback and detect logical or security issues in isolated backend components (e.g., connection validation, role permissions).  
- **Integration tests** confirm that full HTTP flows and database interactions behave correctly and consistently through the FastAPI app.  
- Together, they ensure both **internal logic** and **system-level endpoints** function as intended, maintaining backend reliability and API quality.
---

**Command to run all tests:**
```bash
pytest backend/tests --cov=backend --cov-report=term-missing
```

---

## Frontend Tests

| Functionality                                                             | Type of Test                                                        | Justification                                                                                                                                        |
| ------------------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| i18n in forms/placeholders (e.g., `ConnectionCard` / `MainPage`)          | **Unit** (Vitest + React Testing Library with `I18nextProvider`) | Verifies translation keys and placeholders switch with language without relying on the backend. Fast, stable, and catches copy regressions.          |
| FAQ page structure                                                        | **Unit (Snapshot)**                                              | Ensures the visual/DOM structure remains stable; prevents unintended layout/content changes with minimal maintenance.                                |
| Data table (`DataTable`) pagination & rendering                           | **Unit**                                                         | Tests pure UI logic (pagination, counts, empty cells) in isolation—no server needed; failures are highly localized.                                  |
| Admin – Create user (`AdminUsers`)                                        | **Unit with API mocks**                                          | Validates form interaction, validation, and success/error messages without real services, making tests deterministic.                                |
| Admin – Connections: create & list (`AdminConnections`)                   | **Unit with API mocks**                                          | Exercises form behavior and listing rendering independent of database state; protects against UI/validation regressions.                             |
| Starting Prompts (click prompt → execute query → render)                  | **E2E (Playwright)**                                             | Covers the real user flow across components: interaction, request wiring, SQL/text rendering, and table display in the browser.                      |
| US05 — Excel exploration (sheet tabs + preview grid)                      | **E2E (Playwright) with mock mode**                              | Guarantees the integrated UX (tabs, grid, paging). Runs offline using mocks; also passes with real backend pointing to `./data/empleados_demo.xlsx`. |
| Admin access & navigation guards                                          | **E2E (smoke)**                                                  | Verifies route protection via `token/role` and basic navigation; prevents accidental regressions in auth gating.                                     |
| Chat panel basics (send/clear, loading, errors)                           | **Unit**                                                         | Confirms local state transitions and error handling quickly without end-to-end latency or flakiness.                                                 |
| Connection source selector (MySQL/Excel/Saved) + localStorage persistence | **Unit**                                                         | Ensures source switching/persistence logic works and UI reflects current source; isolates from network and routing.                                  |
| Excel sheet prefetch & preview (offset/limit)                             | **Unit with API mocks**                                          | Validates pagination math and preview state transitions deterministically; reduces reliance on timing/backends.                                      |
| Basic routing to `/sheets` preset (auto-select Excel view)                | **E2E (smoke)**                                                  | Confirms deep-link behavior and initial UI state for the Excel flow when landing directly on `/sheets`.                                              |
| Copy-to-clipboard of generated SQL                                        | **Unit**                                                         | Ensures clipboard interaction is wired correctly and doesn't regress; trivial to mock and fast to run.                                               |
| Error messaging (401/403/404/network)                                     | **Unit with API mocks**                                          | Forces specific failures to assert user-facing messages and resilience logic without external dependencies.                                          |

## Frontend Test Results summary

* **All frontend tests passed successfully.**
* **Unit tests (Vitest):** green across 5 specs.
* **End-to-end tests (Playwright):** green across 3 flows.
* **Test suite runs clean locally via** `npm run test:all`.
* **No blocking issues detected.**

## Frontend Test Summary

| Test Type | Count | Purpose |
|------------|--------|----------|
| **Unit (Vitest)** | 5 | Validate UI components and logic in isolation, without backend dependency. |
| **End-to-End (Playwright)** | 3 | Simulate real user flows and verify the app works correctly from end to end. |

---

### Why These Were Chosen
- **Unit tests** are fast and detect visual or logical issues in individual components.  
- **E2E tests** ensure that critical flows (navigation, queries, data loading) behave as real users experience them.

---

