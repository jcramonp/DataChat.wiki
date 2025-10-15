# Frontend Tests
| Functionality                                                             | Test Type                                                        | Justification                                                                                                                                        |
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
## Result summary

* All frontend tests passed successfully.
* Unit tests (Vitest): green across 5 specs.
* End-to-end tests (Playwright): green across 3 flows.
* Test suite runs clean locally via `npm run test:all`.
* No blocking issues detected.


## Resumen de pruebas del frontend

| Tipo de prueba | Cantidad | Propósito |
|----------------|-----------|------------|
| **Unitarias (Vitest)** | 5 | Validar componentes y lógica de interfaz sin depender del backend. |
| **End-to-End (Playwright)** | 3 | Simular el flujo real del usuario y verificar que la aplicación funcione de extremo a extremo. |

---

### Por qué se escogieron así
- Las **unitarias** son rápidas y detectan errores visuales o lógicos en componentes individuales.  
- Las **E2E** aseguran que los flujos críticos (navegación, consultas, carga de datos) funcionen como el usuario final los experimenta.

---
