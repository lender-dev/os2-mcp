---
name: pricing-engine-logic-sql
description: "Use when a Pricing Engine field is calculated by SQL, when explaining or debugging a SQL rule, or when proposing SQL for a deal, loan scenario or record (credit, background, appraisal) input. Covers placeholders, source tables and joins, jsonb credit data, and output shape."
---

# Reading and diagnosing Logic Builder SQL

> **Profile:** `?profile=extended` for `deal_field_sql_evaluate`; the rest of the playbook uses default-tier reads (`deal_get` with `include: ['logic']`).

Fields can be calculated by a SQL action. Use `deal_get` (include: ['logic']) to read the rule (conditions plus the full SQL text) and `deal_field_sql_evaluate` to run it for a deal and see what it returns. You cannot pass your own SQL; if a query is wrong, say what is wrong and what it should be, and the user pastes the fix into the Logic Builder.

The Logic Builder assistant uses the same notes below, so a query you propose should follow them. Everything here was verified against the live database.

## Diagnosing a field that looks wrong

1. Read the rule with `deal_get` (include: ['logic']). Check which condition picked the SQL action: a different action may have won.
2. Run `deal_field_sql_evaluate`. If the result differs from the stored value, the stored value is older, a manual override exists, or another rule won.
3. Compare the SQL with the notes: wrong root id (deal versus record versus scenario), the wrong source table, string values not cast, a dropdown answer that is not one of the allowed options, or a result with more than one row or column.

# Logic Builder SQL: core rules

## How the query runs
- The SQL is a SQL value-source action on a Logic Builder rule. It is evaluated server-side by evaluateSqlAction, which resolves placeholders and then calls the exec_sql RPC.
- exec_sql wraps your text as: SELECT jsonb_agg(row_to_json(t)) FROM (<your sql>) t. So:
  - Write exactly ONE statement that starts with SELECT or WITH.
  - NO trailing semicolon, NO markdown fences, NO comments that swallow the closing parenthesis.
  - Every output column must have a name (alias expressions: AS result).
- It runs as the service role, so row level security does NOT protect you. Always filter by the scoped id placeholder so the query only sees its own row.
- Only SELECT/WITH is allowed. The whole words INSERT, UPDATE, DELETE, DROP, ALTER, CREATE, TRUNCATE, GRANT, REVOKE, EXEC and EXECUTE are rejected anywhere in the text, even inside a string literal or an alias. Column names such as created_at or updated_at are fine (they are not whole words). Never use those words as aliases or literal values.

## Placeholders (resolved BEFORE the query runs)
- {{deal_id}} / {{record_id}} become a quoted UUID literal. Do not add your own quotes (quoted forms are tolerated but redundant). Use the one that matches the scope in the prompt. They are interchangeable at runtime, but write the scope's own name.
- {{input:input_code}} becomes a typed SQL literal of that input's CURRENT value on the scoped row:
  - text / dropdown: a quoted string, for example 'PASS'
  - number / currency / percentage: a bare number, for example 750000
  - boolean: true or false
  - date: a quoted string, for example '2026-01-31' (record dates are timestamptz text such as '2026-01-31 00:00:00+00', so cast with ::date)
  - reference: a quoted uuid
  - empty or unknown code: NULL (so a typo in the code silently becomes NULL; copy codes from the Available Input Codes list exactly)
- Never invent other placeholders. Only {{deal_id}}, {{record_id}} and {{input:code}} exist in this editor.
- A placeholder inside a SQL string literal is NOT safe: write {{input:foo}}, not '{{input:foo}}' and never concatenate it into a larger string.

## Output shape (the target input's type decides)
- text / dropdown / generic: ONE row, ONE column, a string. For several values as one string use string_agg(x, ', ').
- number / currency / percentage: ONE row, ONE column, numeric.
- boolean: ONE row, ONE column, boolean.
- date: ONE row, ONE column, date.
- table: rows whose columns match the table definition.
- dropdown targets: return EXACTLY one of the allowed option strings (same spelling and case). Anything else is dropped by the engine. Use CASE WHEN ... THEN 'PASS' ELSE 'FAIL' END style output.
- Zero rows becomes an empty value. If a rule must always answer, use an aggregate (aggregates always return one row) or COALESCE.

## jsonb, casting and date rules (the usual cause of runtime errors)
- Values inside imported JSON are mostly STRINGS ("0", "2026-01-31"). Cast before comparing or summing: (x->>'_30Days')::int. Use NULLIF(x, '')::int when a value can be an empty string.
- Use ->> for text and -> for a jsonb node. jsonb_array_elements() fails on anything that is not an array, so guard it:
    jsonb_array_elements(CASE WHEN jsonb_typeof(col->'items') = 'array' THEN col->'items' ELSE '[]'::jsonb END)
- Prefer CROSS JOIN LATERAL for unnesting. Do not put set-returning functions in the WHERE clause.
- Dates: compare dates with dates. Cast text with ::date and timestamptz with ::date. For "in the last 12 months from D" use: x >= (D::date - INTERVAL '12 months')::date AND x <= D::date.
- Many source tables store amounts and dates as TEXT (for example credit_report_tradelines). Cast them yourself and expect formatting noise.

## Workflow discipline
1. Read the scope skill that applies (it names the real tables and the verified joins).
2. Check every table you use with inspect_schema unless the scope skill already gives its columns.
3. Test the query with test_sql. It resolves your placeholders against a real sample row, so write the final form, placeholders included. Fix any error it returns.
4. Only then call emit_sql. If a sample shows the data you need does not exist, say so with ask_question instead of guessing.

# Deal scope

{{deal_id}} is deals.id. {{input:code}} reads the deal's own value from deal_inputs.

## Core tables (column lists checked against the live schema)
    deals(id uuid, organization_id, tenant_organization_id, primary_user_id text, archived_at, created_at)
    inputs(id bigint, input_code text, input_label text, input_type text, dropdown_options json, archived_at)
    deal_inputs(deal_id uuid, input_id bigint, input_type text, value_text, value_numeric numeric, value_date date, value_bool boolean, value_array json, linked_record_id text)
    deal_property(deal_id uuid, property_id bigint)
    deal_entity_owners(deal_id uuid, entity_id uuid, borrower_id uuid, entity_owner_id uuid, name, member_type, ownership_percent numeric, ...)
    deal_tasks(id, uuid, deal_id uuid, title, task_status_id, due_date_at, completed_at, archived_at, ...)
    role_assignments(resource_type text, resource_id text, role_type_id bigint, user_id text)   -- resource_id is TEXT
    deal_role_types(id, code, name)   -- NOT role_types

## Reading another input of the same deal
Prefer the placeholder: WHERE amount > {{input:loan_amount_total}}.
When you need an input that is not a simple comparison, or you need many at once, join through inputs:

    SELECT di.value_numeric
    FROM deal_inputs di
    JOIN inputs i ON i.id = di.input_id
    WHERE di.deal_id = {{deal_id}}
      AND i.input_code = 'loan_amount_total'

Pick the value_* column that matches inputs.input_type: text/dropdown -> value_text; number/currency/percentage -> value_numeric; date -> value_date; boolean -> value_bool.

## Roles on a deal
    SELECT u.user_id
    FROM role_assignments u
    JOIN deal_role_types t ON t.id = u.role_type_id
    WHERE u.resource_type = 'deal' AND u.resource_id = {{deal_id}} AND t.code = 'underwriter'

resource_type values in use: appraisal, borrower, broker_org, deal, entity, loan. deal_role_types.code values: borrower, co_borrower, guarantor, broker, loan_processor, account_executive, title_agent, escrow_agent, settlement_agent, closing_agent, insurance_agent, appraiser, appraisal_poc, loan_buyer, balance_sheet_investor, transaction_coordinator, point_of_contact, referring_party, loan_opener, lender, closer, underwriter, rate_lock_desk. Use these exact codes (there is no loan_officer).

## Gotchas
- Table names are specific: deal_property (not properties), deal_role_types (not role_types).
- Task logic conditions return rows when true and no rows when false, or a single boolean column. A value rule returns the value in the shape of its target input.
- Archived rows still exist: add archived_at IS NULL on deal_tasks and on deals-level queries unless the rule wants history.

# Loan scenario scope (pricing engine)

The scoped id is loan_scenarios.id. In this editor it is still written {{deal_id}} (that placeholder carries the scenario UUID for this scope). {{input:code}} reads the scenario's own value from loan_scenario_inputs.

## Core tables (checked against the live schema)
    loans(id uuid, organization_id, display_id text, address_display text, archived_at)
    loan_scenarios(id uuid, loan_id uuid, name text, primary boolean, selected_rate_option_id bigint, archived_at)
    pricing_engine_inputs(id bigint, input_code text, input_label text, input_type text, dropdown_options json, archived_at)
    loan_scenario_inputs(loan_scenario_id uuid, pricing_engine_input_id bigint, input_type text, value_text, value_numeric numeric, value_date date, value_bool boolean, value_array json, linked_record_id text)

Scenario inputs are NOT in deal_inputs/inputs. Their catalog is pricing_engine_inputs, and the Available Input Codes list in the prompt is from that catalog.

## Reading another scenario input
Prefer {{input:code}}. For joins:

    SELECT lsi.value_numeric
    FROM loan_scenario_inputs lsi
    JOIN pricing_engine_inputs pei ON pei.id = lsi.pricing_engine_input_id
    WHERE lsi.loan_scenario_id = {{deal_id}}
      AND pei.input_code = 'loan_amount'

Pick value_text / value_numeric / value_date / value_bool by pricing_engine_inputs.input_type.

## Siblings and the parent loan
    SELECT s.id, s.name FROM loan_scenarios s
    WHERE s.loan_id = (SELECT loan_id FROM loan_scenarios WHERE id = {{deal_id}})
      AND s.archived_at IS NULL

# Record scope

A record is one row of the generic records table. It points at the real source row, which holds the detailed data. Your SQL is evaluated once per record with {{record_id}} = records.id.

## The records table
    records(id uuid, record_type text, source_table text, source_row_id uuid, organization_id uuid,
            borrower_id uuid, entity_id uuid, deal_id uuid, integration_settings_id bigint,
            archived_at timestamptz, created_at, updated_at)

- {{record_id}} is records.id. It is NOT the id of the credit report, appraisal or background row.
- records.source_row_id is the id (uuid) of the source row. Which table depends on record_type:
    credit      -> source_table = 'credit_reports'  -> credit_reports.id = records.source_row_id
    background  -> source_table = 'plugin_data_clear' -> plugin_data_clear.id = records.source_row_id
    appraisal   -> source_table = 'appraisal'       -> appraisal.record_uuid = records.source_row_id   (appraisal.id is a bigint, never join on it)
- Always start from the record and join out:
    FROM records r JOIN credit_reports cr ON cr.id = r.source_row_id WHERE r.id = {{record_id}}
- records.borrower_id / entity_id / deal_id are the record's links to other tables (borrowers, entities, deals).

## Record inputs (the fields users see on the record)
    record_inputs(id bigint, record_type, input_code, input_label, input_type, dropdown_options jsonb, archived_at)
    record_input_values(record_id uuid, input_id bigint, input_type, value_text, value_numeric, value_date timestamptz, value_bool, value_array jsonb, value_uuid)

- Prefer {{input:code}} to read one of the record's own input values. It is resolved from record_input_values for the current record and record type.
- {{input:code}} also resolves the system columns borrower_id, entity_id, deal_id and organization_id when no input has that code.
- Codes are unique per record_type only. The Available Input Codes list in the prompt is already filtered to the right record type.
- value_date is timestamptz, so a date input arrives as text like '2026-01-31 00:00:00+00'. Cast it: {{input:report_date}}::date.
- A calculated input (one driven by this very rule) must not reference itself with {{input:...}}.
- To read another record's values, join record_input_values to record_inputs on input_id and filter by record_type and input_code (never by input id).

## Things that make record rules fail
- Using {{deal_id}} semantics (deal_inputs, deals as the root table): this scope has no deal as its root.
- Filtering on source_row_id = {{record_id}} (wrong id).
- Reading a record's data from a table that has no rows for it (see the record-type skill for which tables are populated).
- Filtering on r.archived_at: not needed, the record is already chosen by {{record_id}}.

# Credit records

record_type = 'credit'. Source row: credit_reports. Join: credit_reports.id = records.source_row_id.

## credit_reports (one row per pulled report)
    id uuid, status text, borrower_id uuid, organization_id uuid, aggregator text, pull_type text,
    report_id text, report_date timestamptz, equifax_score int, experian_score int, transunion_score int,
    mid_score int, data jsonb, archived_at, created_at, credit_integration_id uuid

- Scores and report_date are plain columns. Use them directly for score or age rules, for example mid_score >= 680, or now()::date - report_date::date.
- data (jsonb) has the keys: tradelines (array), inquiries, public_records, borrowers, raw_credit_response (full MISMO response).

## Where late payments really live (IMPORTANT)
- credit_report_tradelines (3,050 rows) has only LIFETIME counts: late_30, late_60, late_90 (integers) plus text columns. It has NO month-level history, so it cannot answer "in the last 12 months". Use it only for lifetime totals, open/closed status, derogatory flags and balances (its amounts and dates are TEXT).
- For time-windowed lates use credit_reports.data->'tradelines', an array. Each tradeline has (all values are strings):
    _CREDITOR, _AccountStatusType, _AccountType, _AccountOpenedDate, _AccountReportedDate ('YYYY-MM-DD'),
    _MonthsReviewedCount, _UnpaidBalanceAmount, _MonthlyPaymentAmount, _DerogatoryDataIndicator,
    _LATE_COUNT: { _30Days, _60Days, _90Days,
                   PERIODIC_LATE_COUNT: [ { _Type: 'FirstYear'|'SecondYear'|'ThirdYear', _30Days, _60Days, _90Days, _120Days } ] },
    _PAYMENT_PATTERN: { _Data: 'CCCC1CC...', _StartDate: 'YYYY-MM' }
- PERIODIC_LATE_COUNT FirstYear = the most recent 12 months of that tradeline, SecondYear = months 13-24, ThirdYear = months 25-36. It is the standard way to answer "lates in the last 12 months".
- _PAYMENT_PATTERN._Data has one character per month, most recent month FIRST, starting at _StartDate: C = current, 1 = 30 days late (verified against FirstYear counts), X = no data; by the MISMO convention 2 = 60, 3 = 90, 4 = 120 days late. Use it when you need a custom window or an exact month (for example "in the 12 months before report_date": substr(_Data, 1, 12)).
- Some tradelines have no _LATE_COUNT/PERIODIC_LATE_COUNT or no _PAYMENT_PATTERN, so guard with jsonb_typeof and treat missing as zero. credit_reports.data->'tradelines' is always an array in current data, but guard anyway.
- credit_report_data_xactus and credit_report_data_links are EMPTY. Never use them. "The integrations table" does not hold the extracted credit data; the full extraction is credit_reports.data.

## Verified worked example: "No more than 1 (30) day late in last 12 months (1x30x12)"
Target input is a dropdown with options PASS and FAIL. Counts 30-day lates across ALL tradelines in the most recent 12 months and fails when there are more than 1:

    SELECT CASE WHEN COALESCE(SUM(NULLIF(p->>'_30Days', '')::int), 0) > 1 THEN 'FAIL' ELSE 'PASS' END AS result
    FROM records r
    JOIN credit_reports cr ON cr.id = r.source_row_id
    CROSS JOIN LATERAL jsonb_array_elements(
      CASE WHEN jsonb_typeof(cr.data->'tradelines') = 'array' THEN cr.data->'tradelines' ELSE '[]'::jsonb END
    ) AS tl
    CROSS JOIN LATERAL jsonb_array_elements(
      CASE WHEN jsonb_typeof(tl->'_LATE_COUNT'->'PERIODIC_LATE_COUNT') = 'array'
           THEN tl->'_LATE_COUNT'->'PERIODIC_LATE_COUNT' ELSE '[]'::jsonb END
    ) AS p
    WHERE r.id = {{record_id}}
      AND p->>'_Type' = 'FirstYear'

Same answer from the payment pattern (use this when the user wants an exact window or 60/90-day codes; here '1' = 30 days late in the newest 12 characters):

    SELECT CASE WHEN COALESCE(SUM(LENGTH(REGEXP_REPLACE(SUBSTR(tl->'_PAYMENT_PATTERN'->>'_Data', 1, 12), '[^1]', '', 'g'))), 0) > 1 THEN 'FAIL' ELSE 'PASS' END AS result
    FROM records r
    JOIN credit_reports cr ON cr.id = r.source_row_id
    CROSS JOIN LATERAL jsonb_array_elements(
      CASE WHEN jsonb_typeof(cr.data->'tradelines') = 'array' THEN cr.data->'tradelines' ELSE '[]'::jsonb END
    ) AS tl
    WHERE r.id = {{record_id}}

Notes: both return exactly one row because of the aggregate. A report with no tradelines passes (zero lates). "From {{input:report_date}}" is the report's own date, which is when the report was pulled, so the 12 months are already relative to it. Only reach for {{input:report_date}} if you must anchor a window to a different month than the newest data.

## Other common credit rules
- Mid score threshold: SELECT CASE WHEN cr.mid_score >= 680 THEN 'PASS' ELSE 'FAIL' END AS result FROM records r JOIN credit_reports cr ON cr.id = r.source_row_id WHERE r.id = {{record_id}}
- Report age in days: SELECT (CURRENT_DATE - cr.report_date::date) AS days_old FROM records r JOIN credit_reports cr ON cr.id = r.source_row_id WHERE r.id = {{record_id}}
- Derogatory tradeline count (lifetime): SELECT COUNT(*) FROM credit_report_tradelines t JOIN records r ON r.source_row_id = t.credit_report_id WHERE r.id = {{record_id}} AND t.is_derogatory
- Public records: credit_report_public_records(credit_report_id, record_type, court_name, filed_date text, status, amount text, data jsonb), joined the same way through records.source_row_id.

# Background records

record_type = 'background'. Source row: plugin_data_clear (NOT background_reports). Join: plugin_data_clear.id = records.source_row_id.

## plugin_data_clear (one row per background run)
    id uuid, deal_id uuid, borrower_id uuid, entity_id uuid, organization_id uuid,
    type text ('person' | 'business' | 'background_check'), status text ('completed'),
    background_report_id text, lien_count int, ucc_count int, bankruptcy_count int,
    criminal_count int, litigation_count int, glb, dppa, voter, created_at, archived_at

- The five *_count columns are precomputed totals. Prefer them for any "any criminal / any lien / any bankruptcy" rule. They can be NULL, so COALESCE(x, 0).
- Detail rows exist only for person searches. Join path (the id types differ, so cast):
    plugin_data_clear.background_report_id = background_person_search.background_report_id::text
  Then these tables hang off background_person_search.id through background_person_search_id:
    background_person_search_criminal(cr_offense, cr_severity, cr_disposition, cr_case_status, cr_filed_date text)
    background_person_search_lien(amount text, filing_type, creditor_name, file_date text)
    background_person_search_bankruptcy and ..._litigation have their own keys; call inspect_schema before using them.
  Business runs use background_business_search; do not mix them with person tables.
- Dates and amounts in the detail tables are TEXT. Cast them before comparing.
- Only about 45 of 72 background records have person-search detail rows, so a detail join can legitimately return nothing. Prefer the counts when a rule only needs yes/no.

## Verified examples
No adverse findings (dropdown PASS/FAIL):

    SELECT CASE WHEN COALESCE(p.criminal_count, 0) + COALESCE(p.bankruptcy_count, 0) + COALESCE(p.lien_count, 0) + COALESCE(p.litigation_count, 0) + COALESCE(p.ucc_count, 0) > 0 THEN 'FAIL' ELSE 'PASS' END AS result
    FROM records r
    JOIN plugin_data_clear p ON p.id = r.source_row_id
    WHERE r.id = {{record_id}}

Felony count from detail rows:

    SELECT COUNT(*) AS felonies
    FROM records r
    JOIN plugin_data_clear p ON p.id = r.source_row_id
    JOIN background_person_search s ON s.background_report_id::text = p.background_report_id
    JOIN background_person_search_criminal c ON c.background_person_search_id = s.id
    WHERE r.id = {{record_id}}
      AND c.cr_severity ILIKE '%felony%'

# Appraisal records

record_type = 'appraisal'. Source row: appraisal. Join on the UUID column: appraisal.record_uuid = records.source_row_id. appraisal.id is a bigint and will never match records.source_row_id.

## appraisal (selected columns)
    record_uuid uuid, deal_id uuid, borrower_id uuid, organization_id uuid, property_id bigint,
    order_status text, order_type text, order_id text, file_number text, file_number_amc text, loan_number text,
    property_address, property_city, property_state, property_zip, borrower_name text,
    date_report_ordered date, date_report_received date, date_report_effective date, date_report_expiration date,
    date_inspection_scheduled date, date_inspection_completed date, date_due date,
    value_conclusion_as_is numeric, value_conclusion_as_repaired numeric, value_conclusion_fair_market_rent numeric,
    amc_id uuid, appraiser_id bigint

- order_status is free text with inconsistent casing and wording from the AMC ('COMPLETED' and 'Completed', 'CANCELLED' and 'Cancelled', 'On Hold' and 'ON HOLD', 'IN PROGRESS' ...). Always compare case-insensitively: UPPER(order_status) = 'COMPLETED' or order_status ILIKE 'complete%'. Never use = 'Completed'.
- The date_* columns are real dates; values are numeric. Any of them can be NULL (a not-yet-completed order has no effective date or value), so COALESCE or test IS NULL explicitly.
- Dropdown targets must get exactly the allowed option strings.

## Verified examples
Is the appraisal still valid (effective within 120 days):

    SELECT CASE WHEN a.date_report_effective IS NOT NULL AND (CURRENT_DATE - a.date_report_effective) <= 120 THEN 'PASS' ELSE 'FAIL' END AS result
    FROM records r
    JOIN appraisal a ON a.record_uuid = r.source_row_id
    WHERE r.id = {{record_id}}

As-is value (number target):

    SELECT a.value_conclusion_as_is
    FROM records r
    JOIN appraisal a ON a.record_uuid = r.source_row_id
    WHERE r.id = {{record_id}}
