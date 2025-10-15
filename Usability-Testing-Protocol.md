# Usability Testing Protocol

## Objective of the Usability Test
Evaluate the usability of DataChat to ensure an effective, efficient, and satisfying experience for end users, and separately run a lightweight, repeatable evaluation of the LLM component to measure its accuracy, consistency, latency, and hallucination rate.

---
## A. Usability Study

### 1. Test Logistics

**Place:** Quiet room or remote video call (screen sharing).  
**Date:** ____ / ____ / ______  
**Duration:** 25–30 minutes per participant (moderated).

**People:**
- **Moderator (2):** guides the session, controls timing, administers SEQ/SUS.
- **Note-taker (2):** records success/time/errors/quotes.
- **Participants:** 6–8 non-technical users (optionally 1–2 technical users for contrast).

**Equipment:**
- Laptop/desktop with DataChat running.
- Demo source: **MySQL, Postgre, SQLite (provided SQLAlchemy URL)** and/or **Excel (file path + sheet)**.
- Screen recorder + stopwatch.
- Recording sheets (success/time/errors/SEQ) and **SUS** form.

---

### 2. Session Activity Flow

**Once the evaluation team is assembled, the following activities will be conducted:**

1. **Set up the test environment.**  
   - Verify access to DataChat, have demo credentials/paths ready, confirm recording works, open observation sheets and surveys.

2. **Contextualize the participant.**  
   - Explain purpose, think-aloud protocol, confidentiality; collect recording consent (≈2 min).

3. **Run the session (tasks and questions).**  
   - Follow tasks T1–T5 with minimal assistance. For each task record **Success (Y/N)**, **Time (s)**, **Errors**, **Observer notes**. Apply **SEQ (1–7)** on T2 and T4.

4. **Thank the participant for their participation.**  
   - Administer **SUS** (10 items), brief debrief (“What was easiest/hardest?”), thank and close.
---

### 3. Hypotheses, Tasks, and Questions

#### Hypothesis 1 — Initial connection is understandable
- **Task (T1):** In the **Connection** panel, connect **one** source (MySQL, Postgre or SQLite with the given URL **or** Excel with file path and `sheet_name`).  
- **Post-question:** “What helped you and what confused you while connecting?”  
- **Expected outcome:** Connects without help and can send a query; target time ≤ **4:00** min.

#### Hypothesis 2 — Asking a question is straightforward
- **Task (T2):** In chat, type: *“How many employees joined this year?”* (or Spanish version).  
- **Post-question:** “Was it clear where to type and how to send the question?”  
- **Expected outcome:** Table + summary appear.

#### Hypothesis 3 — Result interpretation is clear
- **Task (T3):** State **the answer number** and **where you see it** in the table (column/row).  
- **Post-question:** “Did you have any doubts understanding the table or the text?”  
- **Expected outcome:** Identifies the correct value and its location.

#### Hypothesis 4 — Transparency (View Query) is discoverable and useful
- **Task (T4):** Open **View Query** and **copy** the generated SQL/Pandas.  
- **Post-question:** “Did seeing the query increase your confidence in the result?”  
- **Expected outcome:** Finds the option and copies the code; apply **SEQ** on this task.

#### Hypothesis 5 — Language switch and new chat are intuitive
- **Task (T5):** Start a **new chat**, switch **language (ES/EN)**, and send one short query.  
- **Post-question:** “How easy was it to find the language switch and start a new chat?”  
- **Expected outcome:** Sends and receives a response in the new language within **≤ 1:30** min.

#### (Optional) Hypothesis 6 — Error messages guide recovery
- **Task (T6, optional):** Intentionally enter a wrong detail (e.g., malformed SQL URL), then fix it.  
- **Post-question:** “Did the error message help you understand what to correct?”  
- **Expected outcome:** Participant recovers after reading the message, without direct help.

#### Recording & Success Criteria (for the note-taker)

- For **each task**: **Success (Y/N)**, **Time (s)**, **Errors**, **Notes/quotes**.  
- **SEQ (1–7)** on T2 and T4; **SUS** after the session.  
- **Pass thresholds:** Overall task success ≥ **80%** (without help); median times: T1 ≤ **4:00**, T2/T4/T5 ≤ **1:30**; **SUS ≥ 68**, **SEQ ≥ 5/7** on T2 and T4; no recurring confusion on Connection, View Query, or Language Switch.

---
## B. LLM Evaluation

### 1. Test Logistics

**Place:** Quiet workspace (local machine) with DataChat access.  
**Date:** ____ / ____ / ______  
**Duration:** 30–45 minutes per batch of ~5 base questions.

**People:**
- **Evaluator (4):** runs queries, records results, and computes metrics.

**Equipment:**
- DataChat running with a **demo dataset** (CSV, MySQL, SQLite, PostgreSQL) containing **ground-truth** values (counts/means).
- A **results sheet** (Google Sheets/Excel) with columns:  
  `test_id, question, language, expected_value, tolerance, consistency_group, run_number, result_value, match, latency_ms, hallucination_flag, notes`
- Stopwatch (or timer), and optional access to logs for plan/method if available.

---

### 2. Session Activity Flow

1. **Set up the test environment.**  
   - Load DataChat with the demo dataset; open the results sheet. Prepare 5 **base questions** (EN/ES) with known **expected_value** and optional **tolerance**.

2. **Define variants and repeats.**  
   - For each base question, prepare (a) **one paraphrase** that preserves intent and (b) plan to run the **same wording twice**.

3. **Run the batch of tests.**  
   - For each base question:  
     a) Run **Run #1** (same wording) → record `result_value` and `latency_ms`.  
     b) Run **Run #2** (same wording) → record values again.  
     c) Run **Paraphrase** → record values.  
     d) (Optional) Add a **filtered metric** version (e.g., “Average salary in IT this year”).  
   - For each run, set `match = TRUE/FALSE` vs. `expected_value` (within `tolerance`) and mark `hallucination_flag = TRUE` if the result references non-existent columns/data or contradicts the displayed table/code.

4. **Compute metrics and summarize.**  
   - Accuracy@Task = (# `match` TRUE) / (total).  
   - Consistency = % of pairs (repeat + paraphrase within the same `consistency_group`) that return the **same or equivalent** result.  
   - Latency: report p50 and p95 from `latency_ms`.  
   - Hallucinations: % of rows with `hallucination_flag = TRUE`.

---

### 3. Hypotheses, Tasks, and Questions

*(At least 5 LLM hypotheses. For each hypothesis: define one task you will perform and a verification question/check before or after.)*

#### Hypothesis 1 — The LLM returns correct answers for base facts (Accuracy)
- **Task:** For each **base question**, run two times and compare `result_value` to `expected_value`.  
- **Check (post):** “Does the returned value match the known ground truth (within tolerance)?”  
- **Expected outcome:** **Accuracy@Task ≥ 90%** on the demo dataset.

#### Hypothesis 2 — The LLM is stable on repeated runs (Consistency - repeats)
- **Task:** For each base question, compare **Run #1** vs. **Run #2** (same wording).  
- **Check (post):** “Are both runs returning the same or equivalent result?”  
- **Expected outcome:** **Repeat consistency ≥ 90%**.

#### Hypothesis 3 — The LLM is robust to paraphrasing (Consistency - paraphrases)
- **Task:** For each base question, run a **paraphrase** of the same intent.  
- **Check (post):** “Does the paraphrase return the same or equivalent result as the base question?”  
- **Expected outcome:** **Paraphrase consistency ≥ 90%**.

#### Hypothesis 4 — Latency remains acceptable for simple queries
- **Task:** Measure **end-to-end latency** (`latency_ms`) for each run (Send → table visible).  
- **Check (post):** “Is latency within our target for local CSV/simple queries?”  
- **Expected outcome:** **p95 latency ≤ 6 seconds** (local CSV; remote DB may be higher).

#### Hypothesis 5 — The LLM avoids simple hallucinations
- **Task:** Monitor each response for mentions of **non-existent columns/data** or **contradictions** with the table/code.  
- **Check (post):** “Did the answer reference data that does not exist or contradict the displayed output?”  
- **Expected outcome:** **Hallucination rate ≤ 5%**.

#### (Optional) Hypothesis 6 — Filtered metrics are handled correctly
- **Task:** Ask a filtered metric (e.g., “Average salary in IT this year”) where ground truth is known.  
- **Check (post):** “Does the filtered result match the ground truth within tolerance?”  
- **Expected outcome:** Matches expected value; no hallucinations.

#### Recording & Success Criteria (for the evaluator)

- For **each run** record: `result_value, latency_ms, match (TRUE/FALSE), hallucination_flag (TRUE/FALSE), notes`.  
- **Pass thresholds:** Accuracy ≥ **90%**, Repeat & Paraphrase Consistency ≥ **90%**, p95 Latency ≤ **6s** (local CSV), Hallucinations ≤ **5%**.  
- Deliver a one-page summary with the four KPIs and 3–5 concrete fixes (prompting/fallbacks, guardrails, UI copy).


---

## Next Steps
The findings from these planned tests will be analyzed and documented during Sprint 3.  
Results will inform interface improvements, adjustments to language prompts, and refinement of connection workflows.
