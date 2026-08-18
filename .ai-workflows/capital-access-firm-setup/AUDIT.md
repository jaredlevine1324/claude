# Three-Firm Schema Audit — Deal / Company / Contact

**Purpose:** find the overlap across IMB Partners (new firm), High Street Capital, and IronLeaf Capital to derive the template CRM schema for Capital Access Holdings (and future non-DealCloud firms).

**Sources & caveats:**
- **High Street / IMB:** documented pulls of prod `firm_dealcloud_config` + `dealcloud_field_mapping` (2026-07-30). Field lists, enum options, defaults, fill rates, and population modes are from that snapshot. *Not re-verified against live prod from this session (no prod credentials here).*
- **IronLeaf:** never hydrated into Rubi — its Rubi tenant still has stock default stages. Fields below come from the agent working-session docs; each is call-confirmed or inferred, not system-verified.
- Fill rates shown as HSC / IMB where both have the field.

---

## 1. Deal object

### Overlap — in all three firms (the template core)

| Field | Type | HSC | IMB | IronLeaf | Notes |
|---|---|---|---|---|---|
| `name` | string | ✓ 100% | ✓ 100% | ✓ | HSC code-generates `<Company> – YY Mon` on DC push (firm-specific, not template); IMB seeds from codename/company |
| `status` (Stage) | enum | ✓ 100% (16 stages / 5 groups) | ✓ 100% (22 stages / 4+ groups) | ✓ (5 active stages) | Stage lists differ; backbone is shared (see §4) |
| `status_group` | derived | ✓ | ✓ | implied | System-derived from stage's group; never manually set |
| `revenue` | number ($) | ✓ 87% | ✓ 52% | ✓ | AI-extracted from CIM best financial period; ND if not stated |
| `ebitda` | number ($) | ✓ 87% | ✓ 50% | ✓ | Same as revenue. DC firms scale ×1M on sync — irrelevant without DC |
| `description` (deal) | text | ✓ (via company) | ✓ 51% | ✓ confirmed | One line: what the company does, what sector. IMB has a write collision (2 Rubi fields → 1 DC field) — template keeps **one** deal description resolving from company summary |
| `intermediary_contacts` | native link | ✓ 78% | ✓ 27% | ✓ | Deal source individual/banker. **Native relationship, not a custom ref field** — matched by email, find-or-create |
| `created_by` (Originator) | user, system | ✓ 99% | ✓ 95% | implied | Auto-set to deal creator |
| `cim_received_date` | date | ✓ 16% | ✓ 5% | ✓ confirmed | The one milestone date literally present at all three |
| `new_deal_date` | date | ✓ 31% | ✓ 8% | ✓ (teaser-received, proposed) | Arrival stamp; set-if-empty convention (HSC pattern) |
| IOI milestone | date | ✓ submitted + due + bid | ✓ submitted + bid | ✓ | |
| LOI milestone | date | ✓ submitted + due + bid + execution | ✓ submitted + due + bid | ✓ | |
| Next steps / commentary | text | ✓ `custom_deal_lead_notes` 45% | ✓ passed/dead commentary only | ✓ `next_steps` confirmed, ≤10 words | IronLeaf treats next steps as "the most important field"; HSC's commentary is its analog |

### In two of three (include in template)

| Field | Who has it | Verdict |
|---|---|---|
| `priority` | IMB (`A/B/C`, 0% filled) + IronLeaf (`Low/Med/High`, default Medium, actively used) | **Include.** Use High/Medium/Low, default Medium (the variant with a live process behind it) |
| `deal_type` (Transaction Type) | HSC (7 options) + IMB (4 options) | **Include** as enum; union minus near-duplicates |
| `process_type` (Source Type) | HSC (Auction/Bank/Broker/Proprietary, default Auction, 74%) + IMB (Auction/Broker/Independent Sponsor/Proprietary, no default, 9%) | **Include** as enum. Note: HSC's default inflates fill but biases data — see SCHEMA.md |
| `deal_team` | HSC + IMB (multi-user) | **Include** |
| NDA date | IMB (`nda_submission_date` 6%) + IronLeaf (`nda_received_date`, Agent 5's field) | **Include** as `nda_date` |
| Passed/dead block | IMB (reason enum 11 values + commentary + date + ownership) + HSC (free-text reason, 8%) | **Include**: `passed_date`, `passed_reason` enum, notes. IMB's enum is the better pattern — reportable |
| `platform_or_add_on` | HSC only, but **94% filled** with default | **Include** — highest-filled custom field observed anywhere; near-zero cost |
| Sector / Sub-sector on deal | IMB (deal-level, resolves from company) | **Resolve from company** — don't duplicate storage at deal level |
| One-pager / memo date | IronLeaf only (Kelly's tracking field) | **Include** as `memo_date` — it's the metric that proves screening coverage, and Rubi generates the memos |

### One-firm-only fields — deliberately excluded from the template

- **Per-stage date fields** (HSC: company call, reviewing materials, CA sent, 6-month follow-up, watchlist, due diligence, requested CA; IMB: active pursuit, live diligence, mgmt presentation): these mirror each firm's stage list 1:1. Template principle: **stage transitions are timestamped by the system, not by one hand-maintained date field per stage.** Only document-event dates (teaser/NDA/CIM/IOI/LOI/memo/passed) are real fields.
- **`value_high/low`, `equity_investment`**: 0% filled at both firms that have them. Mapped-but-empty at IMB. Dead weight.
- **`watchlist_date`, `due_diligence_date`, `submitted_loi_date`** (HSC): 0% filled.
- **`operating_partner`, `reviewing`, `pass_ownership`**: firm-specific role fields; add per-firm when a process actually consumes them.
- **Superseded "(old)" fields** (IMB): explicitly flagged in migration notes as legacy.

## 2. Company object

| Field | HSC | IMB | IronLeaf | Template verdict |
|---|---|---|---|---|
| `legal_name` | ✓ 100% | ✓ 100% | ✓ | Core |
| `description` (business summary) | ✓ 69%, AI | ✓ 90%, AI | ✓ | Core, AI-extracted, editable |
| `primary_industry` (Sector) | ✓ 66%, **Reference** in DC, 14 values | deal-level | ✓ | **Enum in template** (per Jared: no custom ref fields for sector) |
| `primary_subsector` | ✓ 61%, **Reference**, ~68 values | deal-level, ~71 values | ✓ | **Enum in template**, curated starter list |
| `website` | ✓ 13% | — | — | Include — cheap, enrichable |
| `phone` | ✓ 2% | — | — | Exclude (near-zero fill; lives on contact) |
| Company type | filter-only (Target vs Banker) | default "Target" | intermediary-vs-target rule | **Include** as enum — every firm distinguishes target vs intermediary orgs |
| HQ location | — (contact-level was vestigial 0%) | — | implied ("outside target geography" is a pass reason) | **Include** city/state/country at **company** level |
| End market / who they serve | — | — | ✓ (teaser extraction payload) | Include `end_market` text — extraction already produces it |
| Employee count | — | — | ✓ ("company size") | Include number |

## 3. Contact object

| Field | HSC | IMB | IronLeaf | Template verdict |
|---|---|---|---|---|
| `first_name` / `last_name` | ✓ 99/89% | ✓ 98/82% | ✓ | Core |
| `email` | ✓ 33% | ✓ 66% | ✓ (match key!) | Core — **identity key**: all matching by email, never name |
| `phone` | ✓ 24% | ✓ 26% | — | Core |
| `role` (Job Title) | — | ✓ 65% | implied | Include |
| `linkedin` | — | ✓ 5% | — | Include — enrichable |
| Company link | implied | ✓ 39%, native ref | ✓ | Core native relationship |
| Contact type (intermediary / target / internal) | sync-scoped | sync-scoped | ✓ convention | **Include** as enum — every firm's process branches on it |
| `tier` | — | ✓ (1–5, ~0%) | ✓ (major / boutique / broker, nurture ranking) | Include enum 1–3 |
| Contact cadence | — | ✓ (60/90/180/365, ~0%) | ✓ (90/180/360 tracked in DC, drives nurture) | Include enum 30/60/90/180/365 |
| `covered_by` / owner | ✓ both (~3%) | ✓ owners | ✓ (per-partner coverage) | Include **one** multi-user `covered_by` (HSC's two overlapping fields are redundant) |
| `last_interacted_at` | ✓ system-derived | ✓ read-only from DC | ✓ | System-computed from meetings/emails; never manual |
| Primary contact flag | ✓ (0%) | ✓ (~0%) | — | Exclude — 0% fill at both firms; primary-ness is expressed by the deal's source-individual link |
| Address fields | ✓ 0% (vestigial, no backing column) | — | — | Exclude — documented as vestigial |

## 4. Stage backbone (union of the three pipelines)

- **HSC:** CA Sent/Waiting → Reviewing Materials → Company Call → Submitted IOI → Company Visit → Submitted LOI → Due Diligence → (Watch List, 6-Mo Follow-Up, Negotiation, Closed) + Passed/Dead + Portfolio (Current/Realized)
- **IMB:** New Deal → CIM Received → Actively Pursuing → IOI Submitted → Mgmt Presentation → LOI Submitted → Live Diligence → Negotiation + On Hold (×7) + Passed/Dead (×6) + Portfolio
- **IronLeaf:** New Deal → CIM & NDA → Pre-IOI Diligence → IOI → LOI Diligence

Shared backbone: **arrival → NDA/materials → review → management meeting → IOI → LOI → diligence → close**, with On Hold / Passed / Portfolio as off-ramps. IMB's 22-status list caused a real sync gap (7 statuses silently unmapped) — the lesson for the template is **fewer, numbered stages with explicit groups**.

## 5. Population-mode patterns observed (input to the field-population setup)

- **AI-extracted at document intake** (teaser/CIM): company name, description, sector, subsector, revenue, EBITDA. Universal at both DC firms wherever extraction exists; fill rates are 2–5× manual-only fields. **ND discipline** (IronLeaf): a figure the document doesn't state is "ND" — never estimated.
- **System-populated:** `created_by`, `status_group` (derived), `last_interacted_at` (from activity), intermediary find-or-create + link **by email**.
- **Set-if-empty date stamps** (HSC pattern, adopted for IronLeaf): arrival/milestone dates are written only when blank, on every verdict including declines, so re-runs never clobber history.
- **Manual-only:** next steps (≤10-word ceiling — pipeline PDF layout constraint), priority, bids, passed reason. Every write originates from a human instruction; agents transcribe, they don't author.
- **Defaults observed:** HSC stage default "2 - Reviewing Materials" (mid-pipeline — a bad default), source type default "Auction" (74% fill but biases the report), platform/add-on default "platform" (94% fill — a good default because it's the honest base rate). IMB: no defaults on mapped fields; near-zero fill on manual enums.
- **AI auto-populate flags:** IMB had `autopopulate_mode=auto` on exactly 3 legacy fields + company founder/CEO; HSC had none. Template: turn it on deliberately for the extraction-owned fields, off everywhere else.
