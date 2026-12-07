# Healthcare Operations SQL Lab: Validating and Refining an AI-Assisted SQL Workflow

## Files
| File | What it is |
|---|---|
| `healthcare_operations.db` | SQLite database: `patients` (50), `providers` (10), `clinics` (3), `appointments` (120), `reporting_context` (1); views `dataset_date_range`, `status_value_counts` |
| `healthcare_operations_validation.ipynb` | Notebook with the original validation cells (sections 1–9) and the full lab work (sections 10–17), including live checks and asserts |
| `README.md` | This write-up: every lab step output |

**To run it:** open the notebook and choose **Run All**. Every claim below is re-checked by a code cell in the notebook.

---

## 1. Scenario and goal

I am continuing as a data analyst for a regional healthcare network. My manager asks: *"Before we use this data to make decisions, can you confirm that the queries are actually correct and reliable?"*

The team is concerned that the AI-generated SQL may:
- include incorrect joins or filters
- miss important conditions, such as the no_show definition or time ranges
- use assumptions that don't match how the business defines patient risk
- produce results that look correct but are misleading

**Lab goal:** don't write a new query from scratch. Decide whether the existing workflow is reliable, find its issues, and improve it with validation and prompt chaining. The question may be narrowed, but must stay on the same healthcare topic.

**Query under review:** the repeat no-show patients query (notebook section 9).
**Business question:** Which patients had repeated no-shows in the recent period?
**Original prompt:** a general request asking the AI to solve each notebook cell. It gave no business definitions.

---

## 2. Evaluation plan

### 2.1 Schema accuracy (tables, columns, joins)
| Check | How I test it | Pass if | Result |
|---|---|---|---|
| Every table in the query exists | Compare to `sqlite_master` (section 1) | `patients`, `appointments` and `reporting_context` are listed | ✅ Pass |
| Every column exists in its table | Compare to `PRAGMA table_info` (section 2) | Every referenced column is found | ✅ Pass |
| Join keys are correct | `appointments.patient_id` → `patients.patient_id` (the primary key) | Join is on the key, not on a name | ✅ Pass |
| Join doesn't lose rows | LEFT JOIN coverage (section 6) | 120 matching patients out of 120 appointments | ✅ Pass |
| Join doesn't duplicate rows | Row counts before and after (section 7) | Count unchanged | ✅ Pass |

### 2.2 Logical correctness (filters, grouping, calculations)
| Check | How I test it | Pass if |
|---|---|---|
| Filters narrow results as expected | Add one filter at a time (section 8) | 120 → 58 in the window → 15 no-shows |
| Grouping is at the patient level | Group by `patient_id` | Patients who share a name stay separate |
| Count is correct | Independent recount in Python | Same IDs and counts |
| HAVING threshold works | Every `no_show_count >= 2` | Assert passes |
| Date comparison is valid | All dates are ISO `YYYY-MM-DD` | 0 dates in another format ✅ |
| Order is the same every run | `ORDER BY` has a unique tie-breaker | Same order on every run |

### 2.3 Business alignment (matches intended definitions)
| Check | Question | Original query |
|---|---|---|
| "No-show" | `no_show` only, or canceled too? | `no_show` only |
| "Recent" | 30 days, 3 months or 6 months? | 3 months (from 2025-03-29) |
| "Repeated" | Is 2 or more the right threshold? | 2 or more |
| Count or rate | Is 2 of 2 the same risk as 2 of 6? | Count only |
| "Today" | Live clock or reporting date? | Reporting date 2025-06-29 ✅ |

### 2.4 Completeness (no missing constraints)
| Check | Finding |
|---|---|
| Upper date bound | ❌ Missing: `>= start` only |
| Denominator | ❌ No total appointments per patient |
| Status values | ✅ Exactly 3: `completed`, `no_show`, `canceled` |
| Nulls | ✅ None in the key columns |
| Duplicate appointments | ✅ None |

### 2.5 Risk factors (hallucinations, assumptions, edge cases)
| Risk | Test | Result |
|---|---|---|
| Live date logic | `DATE('now', '-3 months')` | 0 rows, which silently reads as "no problem patients" |
| Wrong status spelling | `'No-Show'`, `'no-show'`, `'No_Show'` | 0 rows each |
| Made-up tables or columns | Compare to the schema | None found |
| Missing time window | No date filter | 6 patients instead of 4 (adds IDs 3 and 8) |
| Canceled counted as no-show | `IN ('no_show', 'canceled')` | Same 4 patients; patient 28 goes from 2 to 3 |
| Edge-of-window dates | Appointments on 2025-03-29 and 2025-06-29 | Both included |
| Small sample | 58 appointments, 15 no-shows in the window | A signal to follow up, not proof of risk |

---

## 3. Initial SQL review notes

**Original SQL (section 9):**
```sql
SELECT p.patient_id, p.patient_name, COUNT(a.appointment_id) AS no_show_count
FROM patients AS p
JOIN appointments AS a ON p.patient_id = a.patient_id
WHERE a.appointment_date >= (SELECT recent_3_month_start FROM reporting_context)
  AND a.appointment_status = 'no_show'
GROUP BY p.patient_id, p.patient_name
HAVING COUNT(a.appointment_id) >= 2
ORDER BY no_show_count DESC, p.patient_name;
```

**Original output:**
| patient_id | patient_name | no_show_count |
|---|---|---|
| 28 | Brandon Carter | 2 |
| 39 | Maya Stewart | 2 |
| 17 | Quinn Lewis | 2 |
| 46 | Thomas Bell | 2 |

### What works correctly
| Area | Finding | Evidence |
|---|---|---|
| Tables and joins | Right tables, joined on the key `patient_id` | 120 of 120 appointments match a patient; no duplicated rows |
| Valid columns | Every column exists; no made-up names | Checked against `PRAGMA table_info` |
| Status filter | Uses the exact stored value `'no_show'` | Spelling variants return 0 rows |
| Date anchor | Uses `reporting_context`, not the live clock | `DATE('now', '-3 months')` returns 0 rows |
| Window boundaries | Includes the start date | The 2025-03-29 appointment is counted |
| Grouping | By `patient_id` | No duplicate names |
| Counting and threshold | `HAVING >= 2` counts correctly | An independent recount matches; 7 patients with exactly 1 no-show are correctly left out |
| Matches expected output | Expected columns | The column-name assert passes |

**Verdict:** the query is technically correct.

### What is unclear or incorrect
| # | Issue | Type | Why it matters |
|---|---|---|---|
| 1 | "Repeated no-show" was never defined; the AI chose the threshold and window | Assumption | With no window, 6 patients qualify instead of 4 |
| 2 | No denominator | Incomplete | Rates range from 50% to 100%, but every patient looks equally risky |
| 3 | No upper date bound | Missing constraint | Future data would be counted without warning |
| 4 | Excluding canceled appointments isn't documented | Assumption | Including them changes the ranking |
| 5 | Ties sorted alphabetically | Unclear | The order looks like a risk ranking but is just alphabetical |
| 6 | Small sample | Risk | 2 events per patient is a weak signal |

**Summary:** the query is technically correct but under-specified.

---

## 4. Diagnosis of issues

### Issue 1: Weak or undefined business logic
- **What's wrong:** the prompt never defined "repeated no-show." The AI chose 2 or more no-shows, a 3-month window, and `no_show` only.
- **Evidence:** the 3-month window gives 4 patients; no window gives 6 (adds IDs 3 and 8).
- **Why it matters:** the query is correct only for a definition nobody agreed on.
- **Effect on decisions:** who gets outreach depends on an AI guess. Patients 3 and 8 would be left out without anyone deciding that.

### Issue 2: Missing calculation (no denominator)
| Patient | No-shows | Appointments in window | Rate |
|---|---|---|---|
| Quinn Lewis (17) | 2 | 2 | **100%** |
| Maya Stewart (39) | 2 | 3 | 67% |
| Thomas Bell (46) | 2 | 3 | 67% |
| Brandon Carter (28) | 2 | 4 | 50% |
- **Why it matters:** all four patients show the same count, so they look equally risky.
- **Effect on decisions:** staff could rank them alphabetically and contact the lowest-risk patient first.

### Issue 3: Missing filter (no upper date bound)
- **What's wrong:** the filter is `>= recent_3_month_start` with no `<= reporting_date`.
- **Why it matters:** the result is correct only because the data currently ends on the reporting date.
- **Effect on decisions:** a refreshed report could flag patients for appointments that haven't happened yet. This was proven by the stress test in the validation report.

### Issue 4: Undocumented assumption (canceled vs. no-show)
- **Evidence:** including canceled keeps the same 4 patients, but Brandon Carter moves to 3 misses and to the top.
- **Why it matters:** a cancellation and a no-show cost the clinic differently, so this is a business decision.

### Issue 5: Workflow risk (the prompt invited guessing; validation was minimal)
- The prompt gave no schema, no valid status values and no reporting date. The only check was on column names.
- `DATE('now')` or a misspelled status returns 0 rows with **no error**, which reads as "no high-risk patients."
- The AI happened to choose correctly, but that was luck, not a reliable process.

**Checked and found sound:** joins (120 → 120, no duplicates) and no made-up columns.

| Priority | Issue | Fix |
|---|---|---|
| High | 1. Undefined business logic | State the definitions in the prompt |
| High | 2. No denominator | Add `total_appointments` and `no_show_rate` |
| Medium | 5. Weak prompt and validation | Prompt chain plus an independent recount |
| Medium | 3. No upper bound | Add `<= reporting_date` |
| Low | 4. Canceled rule not documented | State the rule explicitly |

---

## 5. Prompt chain design

| Step | Purpose | Fixes |
|---|---|---|
| 1 | Clarify and restate the task | Issues 1, 4, 5 |
| 2 | Generate the revised SQL | Issues 2, 3 |
| 3 | AI reviews and validates the SQL | Issue 5 |
| 4 | Refine based on the review | Leftover issues and documentation |

### Prompt 1: Clarify and restate (no SQL yet)
> You are helping a healthcare operations analyst. **Do not write SQL yet.**
>
> **Database (SQLite):**
> - `patients(patient_id PK, patient_name, date_of_birth, city, insurance_type)`
> - `appointments(appointment_id PK, patient_id FK, provider_id FK, clinic_id FK, appointment_date TEXT 'YYYY-MM-DD', appointment_status, appointment_type)`
> - `reporting_context(reporting_date, recent_30_day_start, recent_60_day_start, recent_3_month_start, recent_6_month_start, ...)`, which has one row
>
> **Exact values:** `appointment_status` is one of `'completed'`, `'no_show'`, `'canceled'`. This is a fixed historical dataset. Do **not** use `DATE('now')`; use `reporting_context` for all dates.
>
> **Business question:** Which patients had repeated no-shows in the recent period, so the clinic can target reminder outreach?
>
> 1. Restate the question in your own words.
> 2. List every ambiguous term (e.g. "repeated," "recent," "no-show") and the options for defining each.
> 3. Recommend a definition for each and explain why.

**Check before Step 2:** I confirm the definitions myself: no-show means `no_show` only; the window is 2025-03-29 to 2025-06-29, inclusive; repeated means 2 or more; and the output shows total appointments and the rate.

### Prompt 2: Generate the revised SQL
> Using the schema and rules from before, write one SQLite query with these **confirmed definitions**:
> - No-show = `appointment_status = 'no_show'` (canceled is **not** a no-show)
> - Window = `appointment_date` between `reporting_context.recent_3_month_start` and `reporting_context.reporting_date`, inclusive. Read both dates from the table; don't hard-code them.
> - Include patients with **2 or more** no-shows in the window
>
> Return: `patient_id, patient_name, total_appointments, no_show_count, no_show_rate`. `total_appointments` counts every appointment in the window, of any status. `no_show_rate` = `no_show_count / total_appointments`, rounded to 2 decimals.
>
> Sort by `no_show_rate` descending, then `no_show_count` descending, then `patient_id`. Use only the listed tables and columns. Add a short comment explaining each filter.

**Check before Step 3:** It runs. Every table and column is in the schema. There's no `DATE('now')`, and the status is spelled exactly `'no_show'`.

### Prompt 3: Review and validate
> Act as a SQL reviewer. **Don't rewrite the query yet.** Audit the query above and report on:
> 1. **Schema:** are all tables, columns and join keys valid? Could the join duplicate or drop rows?
> 2. **Logic:** are the filters, grouping, `HAVING` and rate correct? Any risk of integer division?
> 3. **Business alignment:** does it match each confirmed definition exactly?
> 4. **Completeness:** are any constraints missing (date bounds, nulls, duplicates)?
> 5. **Risks:** list every assumption and edge case (boundary dates, ties, small samples).
>
> Then write validation queries I can run: row counts before and after the join; all appointments → in the window → no-shows; an independent recount per patient; and a check that the boundary dates 2025-03-29 and 2025-06-29 are included.

**Check before Step 4:** I run the validation queries in the notebook and compare them with the expected values.

### Prompt 4: Refine
> Here are the review findings and my validation results: *[paste]*.
> 1. Fix any issue that failed or that I flagged. If nothing failed, say so and don't change the logic.
> 2. Return the final query with comments that state each business definition.
> 3. Write a 3–4 sentence summary for a clinic manager: what the query measures, its definitions, what it doesn't cover, and how to read the results.

---

## 6. Prompt chain run and revised SQL

### Prompt 1 response
**Restated question:** Which patients missed 2 or more appointments, without cancelling, in the recent reporting period, so the clinic can prioritize them for reminder outreach?

| Ambiguous term | Options | Recommendation |
|---|---|---|
| "No-show" | `no_show` only, or plus `canceled` | `no_show` only; a cancelled slot can usually be refilled |
| "Recent" | 30 days, 60 days, 3 months or 6 months | 3 months: 2025-03-29 to 2025-06-29 |
| "Repeated" | 2 or more, 3 or more, or a rate | 2 or more, with the rate shown alongside |
| End of window | Open-ended or `reporting_date` | `reporting_date` |
| Count vs. rate | Count, or count plus rate | Both |

**Confirmed:** I accepted all five recommendations.

### Prompt 3 response (review)
| Area | Result |
|---|---|
| Schema | ✅ Valid; the join can't duplicate rows |
| Logic | ✅ `1.0 *` prevents integer division; `BETWEEN` is inclusive. ⚠️ Using an alias in `HAVING` works only in SQLite and a few other databases |
| Business alignment | ✅ Matches all three definitions |
| Completeness | ✅ Both ends of the window bounded |
| Style | ⚠️ A hidden comma cross join; `SELECT a.*` pulls in unused columns |
| Edge cases | Ties broken by `patient_id`; small sample |

### Prompt 4 response: revised SQL
Changes: the full expression replaces the alias in `HAVING`, an explicit `CROSS JOIN` replaces the comma join, only the needed columns are selected, and comments state the definitions.

```sql
-- Repeat no-show patients (refined)
-- Definitions:
--   No-show  = appointment_status = 'no_show' (canceled is NOT counted as a no-show)
--   Window   = recent_3_month_start to reporting_date, inclusive (from reporting_context, not DATE('now'))
--   Repeated = 2 or more no-shows in the window
WITH ctx AS (
    SELECT recent_3_month_start AS start_date,
           reporting_date       AS end_date
    FROM reporting_context
),
window_appointments AS (
    -- every appointment in the window, any status (denominator for the rate)
    SELECT a.patient_id,
           a.appointment_status
    FROM appointments AS a
    CROSS JOIN ctx
    WHERE a.appointment_date BETWEEN ctx.start_date AND ctx.end_date
)
SELECT
    p.patient_id,
    p.patient_name,
    COUNT(*) AS total_appointments,
    SUM(CASE WHEN w.appointment_status = 'no_show' THEN 1 ELSE 0 END) AS no_show_count,
    ROUND(1.0 * SUM(CASE WHEN w.appointment_status = 'no_show' THEN 1 ELSE 0 END) / COUNT(*), 2) AS no_show_rate
FROM window_appointments AS w
JOIN patients AS p
    ON p.patient_id = w.patient_id
GROUP BY p.patient_id, p.patient_name
HAVING SUM(CASE WHEN w.appointment_status = 'no_show' THEN 1 ELSE 0 END) >= 2
ORDER BY no_show_rate DESC, no_show_count DESC, p.patient_id;
```

**Output:**
| patient_id | patient_name | total_appointments | no_show_count | no_show_rate |
|---|---|---|---|---|
| 17 | Quinn Lewis | 2 | 2 | 1.00 |
| 39 | Maya Stewart | 3 | 2 | 0.67 |
| 46 | Thomas Bell | 3 | 2 | 0.67 |
| 28 | Brandon Carter | 4 | 2 | 0.50 |

---

## 7. Validation report

### 7.1 Checklist reapplied
| Category | Check | Original | Revised |
|---|---|---|---|
| Schema | Tables and columns exist | ✅ | ✅ |
| | Join on the key `patient_id` | ✅ | ✅ |
| | No dropped or duplicated rows | ✅ | ✅ |
| Logic | Exact status value | ✅ | ✅ |
| | Grouped by `patient_id` | ✅ | ✅ |
| | No integer division | n/a | ✅ |
| | Same order every run | ⚠️ Tie-break by name | ✅ Rate, count, ID |
| | Works in databases other than SQLite | ✅ | ✅ |
| Business | "No-show" defined | ⚠️ Guessed | ✅ Documented |
| | "Recent" defined | ⚠️ Guessed | ✅ Documented |
| | "Repeated" defined | ⚠️ Guessed | ✅ Documented |
| | Risk relative to visit volume | ❌ | ✅ Rate |
| Completeness | Lower date bound | ✅ | ✅ |
| | Upper date bound | ❌ | ✅ |
| | Anchored dates | ✅ | ✅ |
| Risk | Assumptions documented | ❌ | ✅ |
| | Independent recount | ❌ | ✅ |
| | Safe when future data is loaded | ❌ | ✅ |

**Score:** the original passed **10 of 17**; the revised query passes **17 of 17**.

### 7.2 Before vs. after
| | Original | Revised |
|---|---|---|
| Prompt | "Solve each cell," no context | 4-step chain |
| Columns | ID, name, count | ID, name, total, count, rate |
| Window | `>= 2025-03-29` (open-ended) | 2025-03-29 to 2025-06-29 |
| Ranking | Alphabetical tie-break; Brandon Carter first | By rate; Quinn Lewis (100%) first, Brandon Carter (50%) last |
| Definitions | Implicit | Documented in the SQL |

Both queries flag the same 4 patients (17, 28, 39, 46), which is expected because the core definition didn't change. The ranking changed: it now reflects actual risk.

### 7.3 Evidence of improvement
- **Independent recount:** counting in plain Python gives the same totals, counts and rates for all 4 patients. The filter steps match: 120 → 58 → 15.
- **Stress test:** on an in-memory copy of the database, I added two `no_show` appointments for patient 8, dated after the reporting date (2025-07-10 and 2025-07-20).

| Query | Patients flagged |
|---|---|
| Original | 28, **8**, 39, 17, 46 (**wrong**: patient 8 has 0 no-shows in the window) |
| Revised | 17, 39, 46, 28 (**correct**) |

- **All 5 diagnosed issues** are addressed.

### 7.4 Remaining limitations
| Limitation | Why it matters | Next step |
|---|---|---|
| 2–4 appointments per patient | One more visit can drop a rate from 100% to 67% | Show counts beside rates (done); consider a minimum number of visits |
| 58 appointments and 15 no-shows overall | A signal, not proof | Re-run as more data arrives; compare with the 6-month window |
| The 2+ threshold is a business choice | 7 patients with 1 no-show are excluded | Confirm with clinic leadership |
| Excluding canceled is an assumption | Late cancellations may be costly too | Confirm with operations |
| No breakdown by clinic, provider or appointment type | Shows who, not where or why | Follow-up query |
| Fixed, fictional dataset | Dates come from `reporting_context` | Point at the live reporting date in production |

### 7.5 Does it meet the business goal?
**Yes, with caveats.** The revised query returns correct numbers (confirmed by an independent recount), uses definitions the business stated, ranks patients by actual no-show rate, and won't change silently when new data is loaded (confirmed by the stress test). It is reliable for **prioritizing reminder outreach**. It is not a predictive risk model, because the data is too small and the threshold still needs business sign-off.

---

## 8. Reflection

**The most important issue I found.** The original prompt never defined "repeated no-show," and the query never measured no-shows against how many appointments each patient had. Together, these made the output look complete when it wasn't. The original query ran without errors and its numbers were accurate. It still treated a patient who missed 2 of 2 appointments the same as one who missed 2 of 4, and it sorted them alphabetically. The time window was the AI's own choice, and dropping it would have flagged 6 patients instead of 4. Nothing was technically wrong, yet the result could have sent outreach to the wrong people first.

**How the prompt chain improved the SQL.** Splitting one vague prompt into four steps made the AI's assumptions visible before they became SQL. In Prompt 1, the AI listed the ambiguous terms, and I set the definitions myself instead of letting the AI guess. Prompt 2 turned those definitions into SQL with a denominator and a window bounded on both ends. In Prompt 3, the AI acted as a reviewer and suggested checks I could run. Prompt 4 fixed what the review found. The result has written-down definitions, ranks patients by actual no-show rate, and doesn't change when new data is loaded.

**How validation changed my thinking.** At first I assumed that "it runs and returns plausible rows" meant correct. Validation showed that a query can be correct in every technical sense and still be under-specified. The stress test was the turning point. After I loaded two future-dated appointments, the original query flagged a patient with zero no-shows in the window. I also saw how easily a wrong answer can look like a calm one: `DATE('now')` and a misspelled status both return empty tables with no error, which reads as "no problem patients." I now treat an empty or tidy result as something to check, not as an answer.

**How this applies to real-world data workflows.** In real healthcare operations, query output drives decisions about staffing, overbooking and which patients get calls. An AI assistant is fast at writing SQL, but it can't know the business definitions, and it doesn't flag what it assumed. A reliable workflow keeps the analyst responsible for three things: giving the AI the schema, the exact stored values and the reporting dates up front; deciding the business definitions, rather than letting the AI choose them; and validating the output independently with a recount, row counts at each step, and tests with edge cases and unusual data. AI speeds up writing the SQL. Validation is what makes the output safe to act on.
