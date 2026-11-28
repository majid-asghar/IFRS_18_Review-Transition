# IFRS 18 Training Guide: What Changes and How We Migrate

*Audience: all finance-related staff. Unfamiliar terms are explained in the glossary (Section 7).*

---

## 1. What is IFRS 18?

**IFRS 18 *Presentation and Disclosure in Financial Statements*** was issued in April 2024. It **replaces IAS 1** (the old rulebook for the layout of financial statements) for annual periods **beginning on or after 1 January 2027**.

IFRS 18 does **not** change how much revenue, cost or profit we record. **Net profit stays the same.** It changes **how the income statement is laid out, which subtotals we show, how we group items, and what we explain in the notes**.

**Why:** companies define "operating profit" differently; IFRS 18 makes results comparable.

### Key dates

IFRS 18 applies **retrospectively**: last year's figures (the **comparatives**, shown next to this year's) must be restated as if IFRS 18 had always applied.

| If our financial year ends... | First IFRS 18 year | Comparative year to restate |
|---|---|---|
| 30 June (typical in Pakistan) | Jul 2027 – Jun 2028 | Jul 2026 – Jun 2027 |
| 31 December | Jan 2027 – Dec 2027 | Jan 2026 – Dec 2026 |

> **Action:** Finance will confirm the local adoption date with SECP/ICAP. The comparative year is already running or about to start, so capture data in the new format now.

---

## 2. Key Changes

### 2.1 Five categories in the income statement

Every income and expense item goes into one of five categories:

| Category | What goes in it | Glass-industry examples |
|---|---|---|
| **Operating** | Default category: our main business, plus anything not placed elsewhere | Sales of bottles, float glass, vials, tableware; sand, soda ash, gas, power, furnace depreciation, salaries |
| **Investing** | Returns on assets held apart from our main business; our share of profit of **associates and joint ventures** (companies we partly own and influence) | Interest on bank deposits, dividends from shares, share of associate profit |
| **Financing** | Costs of money we borrowed | Interest on running finance, term loans and leases |
| **Income taxes** | Tax expense under **IAS 12** (the tax standard) | Current and deferred tax |
| **Discontinued operations** | Businesses sold or closed, under **IFRS 5** | Results of a plant being sold |

- **Foreign exchange (FX) differences** follow the item that caused them. FX on a USD soda ash invoice is *operating*; FX on a USD loan is *financing*.
- **Derivatives** (e.g., forward FX contracts) follow the hedged item **only when used to manage an identified risk**. Otherwise their gains and losses are usually *operating*.

### 2.2 Two new required subtotals

1. **Operating profit**: total of the operating category.
2. **Profit before financing and income taxes**: operating profit plus the investing category.

### 2.3 Worked example (PKR million, illustrative)

The same year, shown both ways:

| Line | Today (IAS 1) | IFRS 18 |
|---|---:|---:|
| Revenue | 50,000 | 50,000 |
| Cost of sales | (40,000) | (40,000) |
| **Gross profit** | **10,000** | **10,000** |
| Distribution and admin expenses | (3,500) | (3,500) |
| Other income (scrap 300, deposit interest 700, dividends 200) | 1,200 | – |
| Other operating income (scrap sales only) | – | 300 |
| Other operating expenses | (400) | (400) |
| **Operating profit** | **7,300** | **6,400** |
| Interest on deposits | – | 700 |
| Dividend income | – | 200 |
| Share of profit of associate | 500 *(below finance cost)* | 500 |
| **Profit before financing and income taxes** | – | **7,800** |
| Finance cost (loan interest 2,200 + FX loss on USD loan 300) | (2,500) | (2,500) |
| **Profit before tax** | **5,300** | **5,300** |
| Income tax | (1,600) | (1,600) |
| **Profit for the year** | **3,700** | **3,700** |

**Lesson:** operating profit falls from 7,300 to 6,400 as investment income moves to investing, but **net profit is unchanged at 3,700**.

### 2.4 Management-defined performance measures (MPMs)

An **MPM** is our own "adjusted" profit figure (not one defined by IFRS) that we use in **public communications** (Directors' Report, investor presentations, PSX announcements) to show management's view of performance. Examples: "Adjusted EBITDA", "Profit excluding one-off furnace rebuild costs".

Gross profit and operating profit are IFRS subtotals, so they are not MPMs. IFRS 18 also specifically exempts **"operating profit before depreciation, amortisation and impairments within the scope of IAS 36"** (the impairment standard) from the MPM rules. A typical EBITDA definition with extra adjustments (e.g., excluding one-off costs) **is** an MPM.

For each MPM we must disclose, in **one audited note**:
- what it is and why it is useful;
- how it is calculated;
- a **reconciliation** (step-by-step bridge) to the closest IFRS subtotal;
- the **tax effect** and **non-controlling interest effect** (the share belonging to minority shareholders of our subsidiaries) of each adjustment;
- any change in its definition, and why.

### 2.5 Grouping items: aggregation and disaggregation

- Group items with **similar characteristics**; show separately items that are **material** (large enough to matter) and different.
- Use **descriptive labels**. Large "Other" or "Miscellaneous" lines are discouraged; if used, we must explain what is inside.

**Function vs nature:** expenses can be shown **by function** (what they are for: cost of sales, distribution, admin) or **by nature** (what they are: raw materials, salaries, depreciation). Most manufacturers use function. If we do, a note must also show the amounts of **depreciation, amortisation, employee benefits, impairment losses and inventory write-downs**, and which function line contains each. Our cost-centre mapping must support this.

### 2.6 Cash flow statement

- The indirect method must **start from operating profit**.
- For non-financial companies like ours, choices are removed:

| Cash flow | Classification |
|---|---|
| Interest paid | **Financing** |
| Interest received | **Investing** |
| Dividends received | **Investing** |
| Dividends paid | **Financing** |

### 2.7 Other points

- **Interim reports** (quarterly/half-yearly, under IAS 34) in the first year must use the new structure.
- **First-year interim reports** must also include the MPM disclosures.
- **Goodwill** must be shown as a separate line on the balance sheet.
- **Transition note:** in the first year we must reconcile each comparative income-statement line from the IAS 1 layout to the IFRS 18 layout.

---

## 3. Impact on Our Company

| Area | Expected impact |
|---|---|
| **Income statement** | Reclassify interest income, dividends, FX, associate results and "other" items. Reported operating profit will change. |
| **KPIs and bonuses** | Targets based on "operating profit" may need redefining. |
| **Segments (F&B, Float, Pharma, Tableware)** | Publicly used segment measures may be MPMs. |
| **Chart of accounts / ERP** | Each general ledger (GL) account needs an IFRS 18 category tag and an expense-nature tag. |
| **Loan covenants** | Check covenants based on operating profit or EBITDA with banks. |
| **Cash flow** | If interest paid is shown in operating cash flow today, moving it to financing will increase operating cash flow. |

---

*Sections 4–6 are mainly for managers and project team members; junior staff can skip them.*

## 4. Step-by-Step Migration Plan

| Step | Timing | Key actions |
|---|---|---|
| **1. Mobilise** | Month 1 | Appoint CFO-sponsored project owner and steering group; confirm adoption date; brief Audit Committee and auditors |
| **2. Impact assessment** | Months 1–2 | Map every P&L line and GL account to the five categories; break down "other" balances; list public "adjusted" measures; review loans, bonuses and KPIs |
| **3. Design and policies** | Months 2–3 | Choose function or nature; define treatment of FX, derivatives, associates; agree MPMs; update policy manual with auditors |
| **4. Systems and data** | Months 3–5 | Add category and nature tags in ERP; build templates for P&L, cash flow, MPM note, expense note, transition note; test on old data |
| **5. Restate comparatives** | Months 4–6 | Re-map comparative year; prepare IAS 1 to IFRS 18 reconciliation; dry run for auditor review |
| **6. Parallel run and go-live** | Months 6–9 | Run old and new formats side by side for a quarter; update Board packs and dashboards; publish first IFRS 18 interim report |
| **7. Embed** | Ongoing | Update **ICFR** (internal controls over financial reporting); post-implementation review |

### Indicative timeline (June year-end)

| Period | Activity |
|---|---|
| Dec 2026 – Jan 2027 | Mobilise, impact assessment |
| Feb – May 2027 | Policies, auditor alignment, ERP changes |
| May – Aug 2027 | Restate FY2027 comparatives, dry run |
| Jul – Oct 2027 | Parallel run; first IFRS 18 quarterly report (Q1 FY2028) |
| Sep 2028 | First IFRS 18 annual financial statements (FY2028) |

*For a December year-end, compress the plan: 2026 comparatives must be ready now.*

---

## 5. Roles and Responsibilities

| Role | Responsibility |
|---|---|
| **CFO** | Sponsor; signs off policies and MPMs |
| **Head of Financial Reporting** | Project lead; mapping, restatement, templates |
| **Plant and segment accountants** | Cost coding by function and nature |
| **Treasury** | Interest, FX, derivatives; covenant review |
| **FP&A / Investor Relations** | Define MPMs; align KPIs and communications |
| **IT / ERP** | Chart of accounts tags, reports, testing |
| **Tax** | Tax effect of MPM adjustments |
| **HR** | Review profit-linked bonus schemes |
| **Internal Audit** | Test controls over new classifications |
| **External auditors** | Early review of policies and dry run |

---

## 6. Training Plan

| Audience | Format | Focus | Timing |
|---|---|---|---|
| Board and Audit Committee | 1-hour briefing | Impact on reported profit, MPMs, covenants | Month 1 |
| Senior management | Half-day workshop | New subtotals, KPIs, investor messages | Months 1–2 |
| Finance team | 2-day hands-on workshop | Mapping exercises, MPM reconciliations, notes | Month 2 |
| Plant accountants, IT/ERP | Half-day session | Cost coding, chart of accounts, reports | Month 3 |
| Treasury, Procurement | 1-hour awareness | FX, interest, derivatives | Months 3–4 |

---

## 7. Glossary

| Term | Plain meaning |
|---|---|
| **IAS 1** | The old standard on layout of financial statements, replaced by IFRS 18 |
| **IAS 12** | The standard on accounting for income taxes |
| **IFRS 5** | The standard on assets held for sale and discontinued operations |
| **Retrospective / comparatives** | Restating last year's figures under the new rules so both years are comparable |
| **MPM** | Management-defined performance measure: our own "adjusted" profit figure used publicly |
| **Non-controlling interest (NCI)** | The share of a subsidiary owned by other shareholders |
| **Associates / joint ventures** | Companies we partly own and significantly influence or jointly control |
| **Function vs nature** | Expenses grouped by purpose (cost of sales, admin) vs by type (salaries, depreciation) |
| **IAS 36** | The standard on impairment (writing down assets whose value has fallen) |
| **ICFR** | Internal controls over financial reporting |
| **Material** | Large or important enough to influence a reader's decisions |

---

## 8. Quick Quiz

1. Does IFRS 18 change our net profit?
2. Interest earned on a bank deposit goes in which category?
3. An FX loss on importing soda ash goes in which category?
4. In the cash flow statement, where does interest paid on a term loan go?
5. We show "Adjusted EBITDA excluding furnace rebuild costs" to investors. What must we do?

---

## Answer Key

1. No. Only layout and disclosure change.
2. Investing.
3. Operating.
4. Financing.
5. Treat it as an MPM: explain it and reconcile it to an IFRS subtotal, with tax and NCI effects, in one audited note.

*Questions: contact the IFRS 18 Project Team.*
