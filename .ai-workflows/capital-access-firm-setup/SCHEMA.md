# Template CRM Schema — Capital Access Holdings (v1)

The proposed schema and field-population setup, derived from the three-firm audit (see AUDIT.md). This is the **template** for non-DealCloud firms starting from scratch; Capital Access Holdings is the first instance.

Design rules applied:
1. **No custom reference fields** for sector / sub-sector / fund — all enums (per Jared).
2. **Lean by evidence:** a field earns its place only if ≥2 of the 3 audited firms carry it *and* something (a person, extraction, or the system) actually populates it. 0%-fill fields observed at the DC firms are excluded.
3. **Stage-entry dates are system timestamps**, not per-stage custom date fields. Only document-event dates are fields.
4. Native relationships (deal→company, deal→intermediary contacts, contact→company) stay native.

---

## Deal

### Stages (enum `status`, grouped; numbered for sort order)

| # | Stage | Group |
|---|---|---|
| 1 | New Deal | Early Stage |
| 2 | NDA / CA Out | Active |
| 3 | Reviewing Materials | Active |
| 4 | Management Meeting | Active |
| 5 | IOI Submitted | Active |
| 6 | LOI Submitted | Active |
| 7 | Due Diligence | Active |
| 8 | Negotiation / Closing | Active |
| — | On Hold | On Hold |
| — | Passed / Dead | Passed/Dead |
| — | Closed | Closed |
| — | Current Investment | Portfolio |
| — | Realized Investment | Portfolio |

Default: **1 - New Deal** (not mid-pipeline — HSC's "2 - Reviewing Materials" default is the anti-pattern). `status_group` is derived, never set by hand. 13 statuses vs IMB's 22 — every status must be reachable by a real process.

### Fields

| Field | Type | Populated by | Default | Notes |
|---|---|---|---|---|
| `name` | string | AI-seeded at intake (codename or company name), editable | — | No auto-rewrite convention (that was HSC-specific) |
| `status` | enum (above) | Manual / agent on document events | 1 - New Deal | |
| `description` | text | AI (resolves from company business summary), editable | — | **One** description field — avoid IMB's two-fields-one-target collision |
| `revenue` | number ($) | AI-extracted, best financial period; ND if unstated | — | Stored in dollars |
| `ebitda` | number ($) | AI-extracted; ND if unstated | — | |
| `deal_type` | enum: Buyout, Recap, Divestiture, Growth Financing, Equity Raise | Manual, AI-suggested | — | Union of HSC+IMB minus duplicates (LBO→Buyout, Growth Capital→Growth Financing) |
| `process_type` | enum: Auction, Broker, Independent Sponsor, Proprietary | Manual, AI-suggested | **none** | Deliberately no default: HSC's "Auction" default bought fill rate at the cost of a biased sourcing report |
| `platform_or_add_on` | enum: Platform, Add-On | Manual | Platform | 94% fill at HSC — the one good default observed |
| `priority` | enum: High, Medium, Low | Manual only | Medium | IronLeaf convention — the variant with a live process |
| `next_steps` | string (≤10 words) | Manual only — agents transcribe, never author | — | The IC-report field; length ceiling is a layout constraint |
| `fund` | enum: Fund I, Fund II (placeholder — set per firm) | Manual | — | Enum, not a fund object/ref, per design rule 1 |
| `intermediary_contacts` | native link → Contact | System: find-or-create **by email**, linked at intake | — | Sourcing attribution; on every verdict incl. declines |
| `deal_team` | multi-user | Manual | — | |
| `created_by` | user | System | — | Originator |
| `teaser_received_date` | date | System, **set-if-empty** | — | Stamped on every verdict incl. declines |
| `nda_date` | date | System/agent, set-if-empty | — | |
| `cim_received_date` | date | System/agent, set-if-empty | — | Present at all three audited firms |
| `memo_date` | date | System when screening memo/one-pager generated | — | The screening-coverage metric (IronLeaf's "one-pager date") |
| `ioi_due_date` / `ioi_submitted_date` / `ioi_bid` | date / date / number ($) | Manual (bid), set-if-empty (dates) | — | |
| `loi_due_date` / `loi_submitted_date` / `loi_bid` | date / date / number ($) | Manual (bid), set-if-empty (dates) | — | |
| `passed_date` | date | System when stage → Passed/Dead | — | |
| `passed_reason` | enum: Too Small, Valuation Expectations, Not Target Industry, Not Target Geography, Not Target End Customers, Margin/Capex Profile, Unstable Cash Flow, Management Not Ready, Bid Rejected, Lost to Another Buyer, No Value-Creation Angle, Other | Manual | — | IMB's enum pattern — reportable, unlike HSC's free text |
| `passed_notes` | text | Manual | — | |

Excluded (with evidence): per-stage date fields (system stage history instead), `value_high/low` and `equity_investment` (0% fill at both DC firms), watch-list/follow-up dates (stage group covers it), operating partner / reviewing / pass ownership (firm-specific; add on demand).

## Company

| Field | Type | Populated by | Notes |
|---|---|---|---|
| `legal_name` | string | AI-extracted / manual | |
| `description` | text | AI-extracted (CIM/teaser business summary), editable | |
| `company_type` | enum: Target, Intermediary, Lender, Co-Investor, Advisor, Portfolio Company, Other | System at creation (intake context), manual | Default **Target**; intermediary firms created by banker attribution get Intermediary |
| `sector` | enum (12): Business Services, Consumer Discretionary, Consumer Staples, Energy, Financials, Healthcare, Industrials, Information Technology, Materials, Real Estate, Telecommunications, Utilities | AI-extracted, manual override | **Enum, not reference.** Firm-thesis extras (HSC's "Value-Added Distribution" etc.) are per-firm options added later |
| `subsector` | enum, curated starter list (see schema.json), extendable | AI-extracted, manual override | Controlled list so extraction maps into it instead of writing prose (the IronLeaf open question, answered) |
| `end_market` | string | AI-extracted ("who they serve") | |
| `employee_count` | number | AI-extracted; ND if unstated | |
| `website` | string | AI/enrichment/manual | |
| `hq_city` / `hq_state` / `hq_country` | string | AI-extracted/manual | Company-level (contact-level address was vestigial at HSC) |

## Contact

| Field | Type | Populated by | Notes |
|---|---|---|---|
| `first_name` / `last_name` | string | AI/manual | |
| `email` | string | AI/manual | **Identity key** — all matching/dedupe by email, never by name |
| `phone` | string | Manual/enrichment | One phone field (HSC's dual-mapping was a DC artifact) |
| `role` | string | AI/manual | Job title |
| `linkedin` | string | Enrichment/manual | |
| `company` | native link → Company | System at creation | |
| `contact_type` | enum: Intermediary, Target Management, Internal, Advisor, Other | System at creation (intake context) | Every firm's process branches on this |
| `tier` | enum: 1, 2, 3 | Manual | Nurture ranking input |
| `contact_cadence_days` | enum: 30, 60, 90, 180, 365 | Manual | Drives coverage/nurture reporting |
| `covered_by` | multi-user | Manual | One coverage field, not two (HSC redundancy) |
| `last_interacted_at` | datetime | **System** — computed from meetings/emails | Never manual |

Excluded: primary-contact flag (0% fill at both DC firms; the deal's source-individual link expresses it), address block (vestigial at HSC).

---

## Field-population setup (best-practice, pending reconciliation with PATTERNS.md)

> ⚠️ Jared's local `PATTERNS.md` was not reachable from this session. The rules below are reconstructed from the population modes that demonstrably worked at HSC/IMB/IronLeaf (see AUDIT.md §5). Reconcile against PATTERNS.md before treating this section as final.

1. **Extraction owns the taxonomy.** AI auto-populate ON for: company `legal_name`, `description`, `sector`, `subsector`, `end_market`, `employee_count`; deal `revenue`, `ebitda`, `description`, `name` seed. OFF everywhere else. Humans can always override; overrides win.
2. **ND discipline.** Anything a document doesn't state is ND — never estimated, never inferred from an adjacent number. NDs surface as "confirm in CIM" items, not silent gaps.
3. **Set-if-empty date stamps.** Milestone dates are written only when blank, on every verdict including declines, before any downstream sync/report. Re-runs never clobber arrival history.
4. **System fields are system-only:** `created_by`, `status_group`, `last_interacted_at`, `passed_date`, `memo_date`, stage history.
5. **Judgment fields are manual-only:** `next_steps` (≤10 words, enforced), `priority`, bids, `passed_reason`. Agents transcribe human instructions; they never author these.
6. **Attribution at first touch.** Intermediary firm + contact are found-or-created **by email** and linked on every intake, including declines — this is what makes deal-flow-by-source a report instead of a backfill project.
7. **Defaults only where the base rate is honest:** stage → New Deal, priority → Medium, platform/add-on → Platform, company_type → Target. **No default** on process_type or any field that feeds a sourcing/mix report.
8. **One field, one meaning.** No two fields writing one target (IMB's description collision), no one field feeding two targets (HSC's phone/greeting duplicates) — those were DC-mapping artifacts, not design.

## Open items before/at creation

1. **Prod verification** — re-check HSC/IMB current config against live prod (this audit is from the 2026-07-30 documented pull; IronLeaf hydration may also have landed since Aug 14).
2. **PATTERNS.md reconciliation** — see warning above.
3. **CAH-specific pass** — Sheffield's shop is ETA + government contracting: fund enum options, whether "ETA Buyer" belongs in `contact_type`, and whether gov-contract vehicle/set-aside status warrants company fields. Template ships generic; per-firm layer adds these.
4. **Fund enum options** — placeholder until CAH names theirs.
