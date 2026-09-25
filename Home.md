Project: `adw_sales` (dbt) · Layer: **silver** · Domain: **Sales**
Target: `ADW_SILVER_{DEV|UAT|PRD}.SALES` (personal schema in Studio, via `generate_schema_name`)
Source: bronze views in `ADW_BRONZE_DEV.ADVENTURE_WORKS` (`BRZ_ADVENTURE_WORKS_SALES__*`)
Profiled against Snowflake on 2026-09-23 using `snowflake-cli/run_query.py`

---

## The idea

**Same table, same grain, properly formatted.** Silver does not aggregate, does not build a star
schema, does not invent business columns. One bronze table → one silver model, 1:1, with correct
types, correct names and tests. Dimensional modelling belongs to gold.

Bronze already exists, and says so in its own comment:

> `-- Bronze passthrough view. One column per source column, no transformations.`
> `-- Any renaming, casting or deduplication belongs in the silver layer.`

That's **18 models** (20 source tables minus 2 that aren't Sales data — see [T-19](#t-19--out-of-scope)).

---

## General rules (apply to EVERY table)

These go in `docs/conventions-silver.md` and are not repeated in the per-table items below.

| Rule | Detail |
|---|---|
| Model name | `slv_adventure_works_sales__<table>.sql` → `SLV_ADVENTURE_WORKS_SALES__<TABLE>` (mirrors the bronze pattern) |
| Model definition | `slv_adventure_works_sales__<table>.yml` → `SLV_ADVENTURE_WORKS_SALES__<TABLE>` (mirrors the bronze pattern) |
| Location | `models/silver/sales/` |
| Source ref | `{{ ref('adw_core', '<model_name>') }};` — **never** `ADVENTURE_WORKS` directly |
| Materialization | `table` (already inherited from `dbt_project.yml`) |
| **Dates** | All arrive as `TEXT` in `YYYY-MM-DD` format → cast to `DATE` (or `TIMESTAMP_NTZ`). Verified: `try_to_date` fails on 0 rows |
| **Money** | `FLOAT` → `NUMBER(19,4)` |
| **Percentages / rates** | `FLOAT` → `NUMBER(9,6)` |
| **Nullable FKs** | Arrive as `FLOAT` (pandas/parquet artifact) → `NUMBER(38,0)` |
| **Flags** | `0/1` → `BOOLEAN`, named `IS_*` |
| **`ROWGUID`** | Dropped in silver (source replication artifact, useful to no one) |
| **100% NULL columns** | Dropped |
| **`MODIFIED_DATE`** | Cast to `DATE`, but **do not use it as a watermark**: it's a load stamp, `'2026-09-17'` on every row |
| Audit columns | Add `_LOADED_AT`, `_SOURCE_RELATION` to every model |
| Minimum tests | `unique` + `not_null` on the key, `relationships` on every FK, `accepted_values` on categoricals |
| Documentation | Carry the bronze comment forward + add what was cast / renamed / dropped, and why |

---

## Summary: what we do to each table

| # | Table | Rows | Pts | What makes it special |
|---|---|---|---|---|
| [T-01](#t-01--sales_order_header) | `SALES_ORDER_HEADER` | 31,465 | 8 | 🔴 corrupted key · `COMMENT` 100% NULL · `STATUS`/`ONLINE_ORDER_FLAG` to decode |
| [T-02](#t-02--sales_order_detail) | `SALES_ORDER_DETAIL` | 121,317 | 5 | 🔴 corrupted key · `LINE_TOTAL` reconciles, **do not recompute** |
| [T-03](#t-03--sales_order_header_sales_reason) | `SALES_ORDER_HEADER_SALES_REASON` | 27,647 | 3 | 🔴 corrupted key · bridge, depends on T-17 |
| [T-04](#t-04--customer) | `CUSTOMER` | 19,820 | 5 | derive `CUSTOMER_TYPE` (635 rows with both IDs) · ambiguous `ACCOUNT_NUMBER` |
| [T-05](#t-05--credit_card) | `CREDIT_CARD` | 19,118 | 5 | 🔴 PII: full PAN in clear text |
| [T-06](#t-06--person_credit_card) | `PERSON_CREDIT_CARD` | 19,118 | 1 | simple bridge |
| [T-07](#t-07--currency_rate) | `CURRENCY_RATE` | 13,532 | 3 | dates 2011-2014 vs orders in 2026 (see [§Open decisions](#open-decisions)) |
| [T-08](#t-08--currency) | `CURRENCY` | 105 | 1 | trivial |
| [T-09](#t-09--country_region_currency) | `COUNTRY_REGION_CURRENCY` | 109 | 1 | trivial |
| [T-10](#t-10--store) | `STORE` | 701 | 8 | `DEMOGRAPHICS` is XML, needs parsing |
| [T-11](#t-11--special_offer) | `SPECIAL_OFFER` | 16 | 3 | validity 2011-2014 vs orders in 2026 |
| [T-12](#t-12--special_offer_product) | `SPECIAL_OFFER_PRODUCT` | 538 | 1 | simple bridge |
| [T-13](#t-13--sales_tax_rate) | `SALES_TAX_RATE` | 29 | 2 | decode `TAX_TYPE` |
| [T-14](#t-14--sales_person) | `SALES_PERSON` | 17 | 3 | 3 rows with NULL `SALES_QUOTA` (leave them NULL) |
| [T-15](#t-15--sales_territory) | `SALES_TERRITORY` | 10 | 3 | `GROUP` is a reserved word |
| [T-16](#t-16--sales_territory_history) | `SALES_TERRITORY_HISTORY` | 17 | 5 | open SCD2: 13 of 17 rows without `END_DATE` |
| [T-17](#t-17--sales_reason) | `SALES_REASON` | 10 | 3 | 🔴 **has no bronze view** · columns not in snake_case |
| [T-18](#t-18--shopping_cart_item) | `SHOPPING_CART_ITEM` | 3 | 1 | 3 rows — is it even worth it? |
| [T-19](#t-19--out-of-scope) | `COLLISION_TRACKER`, `INJURY_TRACKER` | 10 + 10 | 3 | 🔴 **not Sales data** |

Plus 7 foundation items and 7 cross-cutting items. **Total ≈ 90 points.**

---

## Foundations (before anything else)

Without these you can't write the first real model.

| ID | Item | Pts |
|---|---|---|
| **B-01** | Ratify the general rules above in `docs/conventions-silver.md` and close the [open decisions](#open-decisions). | 2 |
| **B-02** | Create `models/silver/sales/_sources.yml` for the 19 bronze views. Database `{{ env_var('DBT_DB_ADW_BRONZE') }}`, **schema `ADVENTURE_WORKS`** — careful: `dbt_project.yml` says `+schema: SOURCE` but the views actually live in `ADVENTURE_WORKS`. There is no `sources.yml` in the repo today. | 3 |
| **B-03** | `packages.yml` with `dbt_utils` + `dbt_expectations`, commit `package-lock.yml`. | 1 |
| **B-04** | **Macro `recover_sales_order_id(col)`** — the corrupted-key fix, in exactly one place (see [T-01](#t-01--sales_order_header)). | 3 |
| **B-05** | **Macro `to_silver_date(col)` / `to_silver_ts(col)`** — the `TEXT`→`DATE` cast in one place, so the format assumption isn't duplicated across 18 models. | 2 |
| **B-06** | Rename `macros/genereate_schema_name.sql` → `generate_schema_name.sql`. Filename typo only; dbt resolves by macro name so behaviour is unaffected — but it misleads every reader. | 1 |
| **B-07** | Delete `models/silver/dummy.sql`, `dummy4.sql` and drop `ADW_SILVER_DEV.DYLAN_ELIZONDO.DUMMY*`. Do this once a real model is merged. | 1 |

---

## Facts

### T-01 · `SALES_ORDER_HEADER`

`slv_sales__sales_order_header` · **31,465 rows** · grain: one order · **8 pts** · deps: B-04, B-05

🔴 **The key is corrupted.** `SALES_ORDER_ID` is `TEXT` and contains dates: `'2019-07-13'`,
`'2019-07-14'`, … Those are Excel serials (1900 epoch): serial 43659 → `2019-07-13`, and that order
is `SO43659`. Verified against `SALES_ORDER_NUMBER` on **31,465 of 31,465 rows, 0 mismatches**, so
recovery is deterministic:

```sql
datediff('day', to_date('1899-12-30'), try_to_date(sales_order_id))::number(38,0) as sales_order_id
```

| Column | What to do |
|---|---|
| `SALES_ORDER_ID` | recover with `recover_sales_order_id` → `NUMBER(38,0)`. Keep the corrupted value as `SALES_ORDER_ID_RAW` for one sprint, then drop it |
| `ORDER_DATE`, `DUE_DATE`, `SHIP_DATE`, `MODIFIED_DATE` | `TEXT` → `DATE` |
| `SUB_TOTAL`, `TAX_AMT`, `FREIGHT`, `TOTAL_DUE` | `FLOAT` → `NUMBER(19,4)` |
| `SALES_PERSON_ID`, `CREDIT_CARD_ID`, `CURRENCY_RATE_ID` | `FLOAT` → `NUMBER(38,0)` (legitimately nullable: 27,659 / 1,131 / 17,489 NULLs) |
| `ONLINE_ORDER_FLAG` | → `IS_ONLINE_ORDER BOOLEAN` |
| `STATUS` | → `ORDER_STATUS` with a label (1 in process, 2 approved, 3 backordered, 4 rejected, 5 shipped, 6 cancelled). Today **every** row is 5 |
| `ACCOUNT_NUMBER` | → `ACCOUNTING_ACCOUNT_NUMBER`. It's the accounting code (`10-4020-000676`), **not** the same as `CUSTOMER.ACCOUNT_NUMBER` (`AW00029825`). They differ on all 31,465 rows: not a defect, a naming trap |
| `COMMENT` | **drop** — it's `FLOAT` and 100% NULL, and it collides with the SQL keyword |
| `ROWGUID` | drop |
| derived | `ORDER_TO_SHIP_DAYS`, `IS_SHIPPED_LATE` (`SHIP_DATE > DUE_DATE`) |

**Acceptance criteria:** 31,465 rows; `SALES_ORDER_ID` unique and not null; `TOTAL_DUE` sum matches
bronze to the cent; a test asserting the recovered ID still matches `SALES_ORDER_NUMBER` (so a
reload that re-corrupts — or un-corrupts — the column fails loudly).

---

### T-02 · `SALES_ORDER_DETAIL`

`slv_sales__sales_order_detail` · **121,317 rows** · grain: one order line · **5 pts** · deps: B-04, B-05

| Column | What to do |
|---|---|
| `SALES_ORDER_ID` | same recovery as T-01 (the corruption is identical and consistent, which is why joins work today) |
| `SALES_ORDER_DETAIL_ID` | already `NUMBER`, leave it |
| `UNIT_PRICE`, `LINE_TOTAL` | `FLOAT` → `NUMBER(19,4)` |
| `UNIT_PRICE_DISCOUNT` | `FLOAT` → `NUMBER(9,6)` |
| `MODIFIED_DATE` | → `DATE` |
| `CARRIER_TRACKING_NUMBER` | leave as `TEXT` |
| `ROWGUID` | drop |

**Do NOT recompute `LINE_TOTAL`.** It already reconciles: `LINE_TOTAL = UNIT_PRICE *
(1 - UNIT_PRICE_DISCOUNT) * ORDER_QTY` holds on all **121,317 lines** (tolerance 0.01). Pass it
through as sourced and add a test that it keeps reconciling.

**Acceptance criteria:** 121,317 rows; `(SALES_ORDER_ID, SALES_ORDER_DETAIL_ID)` unique (0
duplicates today); 0 orphans against T-01; `LINE_TOTAL` sum matches bronze to the cent.

---

### T-03 · `SALES_ORDER_HEADER_SALES_REASON`

`slv_sales__sales_order_header_sales_reason` · **27,647 rows** · grain: order × reason · **3 pts** · deps: B-04, T-17

Bridge. `SALES_ORDER_ID` with the same recovery as T-01, `SALES_REASON_ID` → `NUMBER`,
`MODIFIED_DATE` → `DATE`. `unique` on the pair, `not_null` on both keys, `relationships` against
T-01 and T-17.

---

## Dimensions

### T-04 · `CUSTOMER`

`slv_sales__customer` · **19,820 rows** · grain: one customer · **5 pts** · deps: B-02, B-05

| Column | What to do |
|---|---|
| `CUSTOMER_ID` | leave as `NUMBER`. 0 duplicates |
| `PERSON_ID`, `STORE_ID` | `FLOAT` → `NUMBER(38,0)` |
| `ACCOUNT_NUMBER` | → `CUSTOMER_ACCOUNT_NUMBER` (disambiguate against T-01) |
| `TERRITORY_ID` | leave as `NUMBER` |
| `MODIFIED_DATE` | → `DATE` |
| `ROWGUID` | drop |
| derived | `CUSTOMER_TYPE` — **rule to be defined**: 635 customers have both `PERSON_ID` *and* `STORE_ID`; 0 have neither. The standard AdventureWorks reading is `STORE_ID IS NOT NULL` → *Reseller* (a store with a contact person), `PERSON_ID` only → *Individual*. Confirm before hardcoding it |

---

### T-05 · `CREDIT_CARD`

`slv_sales__credit_card` · **19,118 rows** · **5 pts** · deps: B-01 (access decision)

🔴 **Unprotected PII.** `CARD_NUMBER` is the full 14-digit PAN as `NUMBER`, readable in clear text
today (`33331001878249`, `55551000770218`, …).

| Column | What to do |
|---|---|
| `CARD_NUMBER` | **do not land it in clear text in silver.** Expose `CARD_LAST_FOUR` + a hash, and apply a Snowflake masking policy if some role genuinely needs the PAN. If the answer is "nobody needs it", we just hash it — simpler |
| `EXP_MONTH`, `EXP_YEAR` | derive `EXPIRY_DATE` (last day of the month) |
| `CARD_TYPE` | keep + `accepted_values`: `SuperiorCard`, `Distinguish`, `ColonialVoice`, `Vista` |
| `MODIFIED_DATE` | → `DATE` |

Also includes: tag the PII/PCI columns with Snowflake object tags so access reviews and lineage can
find them. Decide as well what to do with `CREDIT_CARD_APPROVAL_CODE` on T-01.

---

### T-06 · `PERSON_CREDIT_CARD`

`slv_sales__person_credit_card` · **19,118 rows** · **1 pt**

Bridge. `MODIFIED_DATE` → `DATE`. `unique` on `(BUSINESS_ENTITY_ID, CREDIT_CARD_ID)`.

---

### T-07 · `CURRENCY_RATE`

`slv_sales__currency_rate` · **13,532 rows** · **3 pts** · deps: B-05

`CURRENCY_RATE_DATE` and `MODIFIED_DATE` → `DATE`. `AVERAGE_RATE`, `END_OF_DAY_RATE` `FLOAT` →
`NUMBER(19,6)`.

⚠️ Rates cover **2011-05-31 → 2014-05-31** while orders sit in **2026**. None of the 31,465 orders
has a rate for its `ORDER_DATE`. Document it in the model description; see
[decision 1](#open-decisions).

---

### T-08 · `CURRENCY`

`slv_sales__currency` · **105 rows** · **1 pt** — `MODIFIED_DATE` → `DATE`. Nothing else.

---

### T-09 · `COUNTRY_REGION_CURRENCY`

`slv_sales__country_region_currency` · **109 rows** · **1 pt** — `MODIFIED_DATE` → `DATE`,
`unique` on the pair.

---

### T-10 · `STORE`

`slv_sales__store` · **701 rows** · **8 pts** · deps: B-02

The heavy part is `DEMOGRAPHICS`: it's **XML inside a `TEXT` column**
(`<StoreSurvey xmlns="http://schemas.microsoft.com/...">​<AnnualSales>800000</...`). Parse it with
`PARSE_XML` / `XMLGET` into typed columns: `ANNUAL_SALES`, `ANNUAL_REVENUE`, `BANK_NAME`,
`BUSINESS_TYPE`, `YEAR_OPENED`, `SPECIALTY`, `SQUARE_FEET`, `BRANDS`, `INTERNET`,
`NUMBER_EMPLOYEES`. Keep the raw XML in case the parsing misses something.

Rest: `MODIFIED_DATE` → `DATE`, drop `ROWGUID`. `BUSINESS_ENTITY_ID` has 0 duplicates.

---

### T-11 · `SPECIAL_OFFER`

`slv_sales__special_offer` · **16 rows** · **3 pts** · deps: B-05

`START_DATE`, `END_DATE`, `MODIFIED_DATE` → `DATE`. `DISCOUNT_PCT` → `NUMBER(9,6)`. `MAX_QTY`
`FLOAT` → `NUMBER`. Drop `ROWGUID`.

⚠️ You *can* derive `IS_ACTIVE`, but validity runs **2011-05-01 → 2014-11-30** while orders are in
2026: all **121,317** lines in T-02 point to an offer that wasn't valid on their order date. Leave
the caveat written in the model description.

---

### T-12 · `SPECIAL_OFFER_PRODUCT`

`slv_sales__special_offer_product` · **538 rows** · **1 pt** — `MODIFIED_DATE` → `DATE`, drop
`ROWGUID`, `unique` on the pair.

---

### T-13 · `SALES_TAX_RATE`

`slv_sales__sales_tax_rate` · **29 rows** · **2 pts** — `TAX_RATE` → `NUMBER(9,6)`,
`MODIFIED_DATE` → `DATE`, decode `TAX_TYPE` into a label, drop `ROWGUID`.

---

### T-14 · `SALES_PERSON`

`slv_sales__sales_person` · **17 rows** · **3 pts**

`TERRITORY_ID` `FLOAT` → `NUMBER`. `SALES_QUOTA`, `BONUS`, `SALES_YTD`, `SALES_LAST_YEAR` →
`NUMBER(19,4)`. `COMMISSION_PCT` → `NUMBER(9,6)`. `MODIFIED_DATE` → `DATE`. Drop `ROWGUID`.

3 of 17 salespeople have a NULL `SALES_QUOTA`: **leave them NULL**, don't zero-fill — it would
change any quota-attainment calculation downstream in gold.

---

### T-15 · `SALES_TERRITORY`

`slv_sales__sales_territory` · **10 rows** · **3 pts**

`GROUP` is a **reserved word** — today you have to write `"GROUP"` to query it. Rename to
`TERRITORY_GROUP` (`accepted_values`: `Europe`, `North America`, `Pacific`).

`SALES_YTD`, `SALES_LAST_YEAR`, `COST_YTD`, `COST_LAST_YEAR` → `NUMBER(19,4)`. `MODIFIED_DATE` →
`DATE`. Drop `ROWGUID`. Note: the `*_YTD` columns are pre-aggregated source snapshots; pass them
through but flag them as "not to be used as a metric in gold".

---

### T-16 · `SALES_TERRITORY_HISTORY`

`slv_sales__sales_territory_history` · **17 rows** · **5 pts** · deps: B-05

SCD2. `START_DATE`, `END_DATE`, `MODIFIED_DATE` → `DATE`. Drop `ROWGUID`.

**13 of 17 rows have a NULL `END_DATE`** → add `IS_CURRENT` with an explicit rule, plus a
non-overlapping-range test per `BUSINESS_ENTITY_ID`.

---

### T-17 · `SALES_REASON`

`slv_sales__sales_reason` · **10 rows** · **3 pts**

🔴 **It has no bronze view.** There are 19 bronze views for 20 source tables, and the missing one is
`BRZ_ADVENTURE_WORKS_SALES__SALES_REASON` — almost certainly because it's the only table whose
columns aren't in snake_case, which broke the generator. **The bronze view has to be created first**
(extend the generator, or hand-write it in `models/bronze/adventure_works/`). Blocks T-03.

Then rename to the standard: `SALESREASONID` → `SALES_REASON_ID`, `REASONTYPE` → `REASON_TYPE`,
`MODIFIEDDATE` → `MODIFIED_DATE` (→ `DATE`). `accepted_values` on `REASON_TYPE`.

---

### T-18 · `SHOPPING_CART_ITEM`

`slv_sales__shopping_cart_item` · **3 rows** · **1 pt**

`DATE_CREATED` → `TIMESTAMP_NTZ`, `MODIFIED_DATE` → `DATE`. It's 3 rows: confirm in B-01 whether
it's in scope at all.

---

### T-19 · Out of scope

`COLLISION_TRACKER` (10 rows) and `INJURY_TRACKER` (10 rows) · **3 pts** (handling only)

🔴 **This is not AdventureWorks Sales data.** They're safety records from a Florida gas utility:
`SERVICE_AREA` = `PGS - OCALA`, `TPI - JUPITER`, `PGS - ST. PETERSBURG`; `DEPARTMENT` =
`PGS Jacksonville Distribution`, `PGS Field Damage Prevention - Sarasota`. `COLLISION_TRACKER` also
carries `DRIVER_FIRST_NAME` / `DRIVER_LAST_NAME` — employee personal data.

Recommendation: **don't build them in silver Sales**, escalate to the data owner, and move them to
their own domain. Additional note: they're already exposed in bronze, so that needs reporting too.

---

## What's ALREADY fine (don't spend backlog here)

Verified by query, not sampled. Documented so nobody re-investigates it, and turned into tests
(below) so it stays true:

- **Financial integrity is perfect.** `LINE_TOTAL` reconciles on all 121,317 lines;
  `TOTAL_DUE = SUB_TOTAL + TAX_AMT + FREIGHT` on all 31,465 orders; each header's `SUB_TOTAL`
  reconciles with the sum of its detail lines.
- **Referential integrity is intact: 0 orphans everywhere.** In-schema (customer, territory,
  salesperson, credit card, currency rate, special offer, sales reason) and cross-schema
  (`PRODUCTION.PRODUCT`, `PERSON.PERSON`, `PERSON.ADDRESS`, `PURCHASING.SHIP_METHOD`,
  `HUMAN_RESOURCES.EMPLOYEE`).
- **No duplicates** in `SALES_ORDER_DETAIL`, `CUSTOMER_ID`, `STORE.BUSINESS_ENTITY_ID`.
- **No invalid quantities**: 0 lines with `ORDER_QTY <= 0`; 0 `SHIP_DATE`/`DUE_DATE` earlier than
  `ORDER_DATE`.
- `ONLINE_ORDER_FLAG` and `SALES_PERSON_ID` are perfectly complementary: 0 online orders with a
  salesperson, 0 offline orders without one.

---

## Cross-cutting (at the end, across all 18 models)

| ID | Item | Pts |
|---|---|---|
| **X-01** | **Financial reconciliation tests** — codify the 3 checks above so they can never silently break. Tolerance 0.01. | 5 |
| **X-02** | **Row-count parity tests** bronze → silver, model by model. Catches any accidental join fan-out or filter. | 3 |
| **X-03** | **Quarantine the broken temporal joins.** Tests that *document* the problem instead of breaking the build (`severity: warn`): card expired at order time (30,334 of 31,465), offer not valid (121,317), no exchange rate (31,465). That way the numbers stay visible in CI and a *change* gets noticed. | 5 |
| **X-04** | **Refresh strategy.** `MODIFIED_DATE` is useless as a watermark (it's `'2026-09-17'` on every row). Decide: full refresh — cheap at 254k rows, probably the right answer today — or ask for a real watermark upstream. Document it. | 3 |
| **X-05** | **CI job** on `dev`: `dbt build --select tag:silver`. Confirm `generate_schema_name` resolves to bare `SALES` in jobs and `DYLAN_ELIZONDO_SALES` in Studio, as its own docstring claims. | 3 |
| **X-06** | **`dbt docs`** + remove the `log('[SCHEMA] ...')` line from `generate_schema_name` once X-05 confirms the routing. | 2 |
| **X-07** | **Report the corrupted key upstream.** Write the defect up for whoever owns the `ADVENTURE_WORKS` load (prime suspect: `snowflake-cli/generate_date_updates.py` / `shift_dates_2026.sql`) so the fix eventually moves out of silver. | 2 |

---

## Suggested order

| Sprint | Contents |
|---|---|
| **1 — Unblock** | B-01 … B-06, T-17 (the missing bronze view) |
| **2 — Backbone** | T-01, T-02, T-03, X-01, B-07 — fix the key and land the 3 order tables with their tests. This is the vertical slice that proves the layer |
| **3 — Easy dimensions** | T-04, T-06, T-07, T-08, T-09, T-11, T-12, T-13, T-14, T-15, T-18, X-02 — mechanical once the conventions are settled |
| **4 — The hairy stuff** | T-05 (PII), T-10 (XML), T-16 (SCD2), T-19 (escalate), X-03 |
| **5 — Wrap up** | X-04, X-05, X-06, X-07 |

---

## Open decisions

These change the work, so they're not mine to assume:

1. **The 2026 vs 2011-2014 mismatch.** Someone ran the date shift on `SALES_ORDER_HEADER` only and
   left reference data in 2011-2014. Options: **(a)** shift the reference data too — makes currency
   conversion and offer validity work, but rewrites the source; **(b)** leave it and make
   currency/offer joins key-based only, never date-effective — cheap, but gold loses "active offer"
   and "converted revenue"; **(c)** move the facts back to 2011-2014. **My recommendation: (b)** for
   now, with X-03 as the witness, and (a) escalated as an upstream request — silver shouldn't be the
   place where source history gets rewritten. This is the biggest call in the backlog.
2. **`CUSTOMER_TYPE` rule** (T-04). Is `STORE_ID IS NOT NULL` → Reseller, `PERSON_ID` only →
   Individual? That's the standard AdventureWorks reading and my default, but confirm it given the
   635 rows that have both.
3. **PII access** (T-05). Which role may see an unmasked `CARD_NUMBER`? If the answer is "none",
   T-05 gets simpler: we hash it and the PAN never enters silver.
4. **The two tracker tables** (T-19). Confirm they're out of scope, and who escalates it.
5. **Dimensions from other schemas.** `PRODUCT`, `PERSON`, `ADDRESS`, `SHIP_METHOD`, `EMPLOYEE` live
   in other schemas and have 0 orphans. Does **this** repo build them, or do they come from a
   sibling dbt project? `dbt_project.yml` says "finance/marketing viven en sus propios proyectos
   dbt", so I assume sibling — but Sales facts need `PRODUCT` and `ADDRESS` to be useful downstream.
6. **`SHOPPING_CART_ITEM`** (T-18), 3 rows — in or out?

---

## Appendix — reproducing the profiling

```bash
cd "/Users/dylanelizondoalvarado/Documents/Adventure Works/outputs/snowflake-cli"
export SF_SKIP_TOKEN_FILE_PERMISSIONS_VERIFICATION=true
./.venv/bin/python run_query.py "<sql>"
```

```sql
-- Corrupted key: recovery matches SALES_ORDER_NUMBER (returns 0)
select count(*)
from ADVENTURE_WORKS.SALES.SALES_ORDER_HEADER
where datediff('day', to_date('1899-12-30'), try_to_date(sales_order_id))
   <> try_to_number(replace(sales_order_number, 'SO', ''));

-- Temporal mismatch: orders with no exchange rate on their date (returns 31465)
select count(*) from ADVENTURE_WORKS.SALES.SALES_ORDER_HEADER h
where not exists (
  select 1 from ADVENTURE_WORKS.SALES.CURRENCY_RATE cr
  where try_to_date(cr.currency_rate_date) = try_to_date(h.order_date));

-- Temporal mismatch: lines whose special offer wasn't valid (returns 121317)
select count(*)
from ADVENTURE_WORKS.SALES.SALES_ORDER_DETAIL d
join ADVENTURE_WORKS.SALES.SALES_ORDER_HEADER h on d.sales_order_id = h.sales_order_id
join ADVENTURE_WORKS.SALES.SPECIAL_OFFER so on d.special_offer_id = so.special_offer_id
where try_to_date(h.order_date) not between try_to_date(so.start_date) and try_to_date(so.end_date);

-- Financial integrity (both return 0 — keep it that way)
select count(*) from ADVENTURE_WORKS.SALES.SALES_ORDER_DETAIL
where abs(line_total - (unit_price * (1 - unit_price_discount) * order_qty)) > 0.01;

select count(*) from (
  select h.sales_order_id, h.sub_total, sum(d.line_total) s
  from ADVENTURE_WORKS.SALES.SALES_ORDER_HEADER h
  join ADVENTURE_WORKS.SALES.SALES_ORDER_DETAIL d on h.sales_order_id = d.sales_order_id
  group by 1, 2 having abs(h.sub_total - s) > 0.01);
```
