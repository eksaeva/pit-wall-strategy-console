# Pit Wall Strategy Console — Architecture

**Status:** DRAFT for technical-lead review
**Derived from:** `docs/spec.md` (baseline 1.0, `calculation_contract_version` `1.0.0`)
**Scope of this document:** structure only. No formulas, validation semantics, rounding, ranking or reference results are defined or changed here; every fixed rule is owned by `docs/spec.md` and referenced by section number.

---

## 1. Architecture drivers and quality attributes

| # | Driver (from baseline) | Quality attribute | What it forces in the architecture |
|---|---|---|---|
| D1 | §11 "same input always produces the same result"; §7 one rounding step | Determinism | Calculation is a pure function of explicit inputs: no clock, randomness, I/O or "latest" lookups inside it. |
| D2 | §4 one source of truth in a pure domain layer; §7 "routes, templates and persistence must not reimplement it" | Testability, single source of truth | All calculation, validation and ranking live in `app/domain/strategy.py`; nothing else computes a total, rank, delta or reason code. |
| D3 | §5 context references, immutability, recalculation creates a new evaluation | Reproducibility, auditability | Versioned immutable inputs; evaluations pinned to five exact references; append-only evaluation history; never fall back to "latest". |
| D4 | §8 every applicable reason code, invalid candidates stay visible | Transparency, failure visibility | Validation returns data (ordered reason codes), never raises for bad input; UI shows invalid candidates with codes and no score. |
| D5 | §1, §11 decision support only | Safety | No component writes to anything outside the local database; a decision record has no calculation side effect. |
| D6 | §4 Python 3.12, FastAPI, SQLModel + SQLite, Jinja, pytest, ruff; §3 no auth, cloud, websockets | Local simplicity | One process, one SQLite file, server-rendered pages, minimal JavaScript, no external service at runtime. |
| D7 | §10, Appendix A worked fixtures | Verifiability | The fixtures are loaded verbatim by tests; a drift test compares the app's contract data file with the Appendix A contract block. |

---

## 2. Logical components

```
 Browser (Jinja pages, minimal JS)
        │ HTTP (forms, JSON)
 ┌──────▼────────────────────────────┐
 │ Web layer      app/routes/*       │  parse + shape-check input, call services, render
 └──────┬────────────────────────────┘
 ┌──────▼────────────────────────────┐
 │ Application    app/services/*     │  load exact rows, build domain input, call domain, persist
 └───┬───────────────────────┬───────┘
     │                       │
 ┌───▼──────────────┐  ┌─────▼────────────────────────┐
 │ Domain (pure)    │  │ Persistence                  │
 │ app/domain/*     │  │ app/models.py, app/db.py     │
 │ no imports of    │  │ SQLModel + SQLite            │
 │ FastAPI/SQLModel │  └──────────────────────────────┘
 └──────────────────┘
```

Dependencies point downward only. The domain imports nothing from the web, application or persistence layers.

| Component | Path | Responsibility | Must not |
|---|---|---|---|
| App factory | `app/main.py` | Create the FastAPI app, include routers, mount static files and templates, run start-up (create tables, load seed). | Contain business logic. |
| Configuration | `app/config.py` | Read environment (`PITWALL_ENV`, database path), expose typed settings. | Read settings at import time inside the domain. |
| Database | `app/db.py` | Engine creation, `PRAGMA foreign_keys=ON`, session dependency, table creation, idempotent seed loader. | Interpret domain rules. |
| Models | `app/models.py` | SQLModel table definitions and relationships (section 4). | Hold calculation methods. |
| Schemas | `app/schemas.py` | Request and response shapes (types only). | Enforce domain validation codes. |
| Domain | `app/domain/strategy.py` (+ `types.py`, `contract.py`) | The whole fixed contract: context checks, validation, projection, pit loss, rounding, ranking, brief construction. | Import FastAPI, SQLModel, Jinja or touch files, time or the network. |
| Services | `app/services/` | Orchestrate one use case: exact lookups, call the domain, persist results. | Compute any total, rank or reason code themselves. |
| Routes | `app/routes/` | HTTP boundary for Race Control and Strategy Lab. | Query across use cases or format domain results into new values. |
| Templates | `app/templates/` | Render fields exactly as supplied. | Infer missing values, repair input, compute deltas or sort results. |
| Seed data | `data/seed/race-config.json`, `data/seed/tyres.json` | Default training values from §5, as version-controlled synthetic data. | Contain secrets or real race data. |
| Contract data | `data/contract/calculation-contract.json` | The Appendix A JSON block copied verbatim; loaded once at start-up and handed to the domain as plain data (AD-5). | Be edited by hand: it changes only when a new human-approved baseline version exists (§12). |

---

## 3. FastAPI routes and request/response boundaries

Two browser views from the baseline scope (§3): **Race Control** (capture state) and **Strategy Lab** (compare strategies). Pages use post-redirect-get; JSON endpoints exist for the brief and evaluations so they can be tested without a browser.

### Race Control (`routes/snapshots.py`, `routes/inventory.py`, `routes/events.py`)

| Method and path | Purpose | Request | Response |
|---|---|---|---|
| `GET /` | Redirect to Race Control. | — | 302 |
| `GET /race-control` | Overview of config versions, inventories, event sets, snapshots. | — | HTML |
| `GET /race-control/snapshots` | List snapshots. | — | HTML |
| `POST /race-control/snapshots` | Capture a new snapshot pinned to chosen config, inventory and event-set versions. | Form: the snapshot fields from §5 | 303 to detail page; 422 re-renders form with field messages |
| `GET /race-control/snapshots/{id}` | Show one snapshot. | — | HTML or 404 |
| `POST /race-control/tyre-inventories` | Create a **new** inventory version (never edit one). | Form: version label, tyre sets | 303 / 422 |
| `POST /race-control/event-sets` | Create a **new** race-event set version with its events. | Form: version label, events | 303 / 422 |

### Strategy Lab (`routes/candidates.py`, `routes/evaluations.py`, `routes/decisions.py`)

| Method and path | Purpose | Request | Response |
|---|---|---|---|
| `GET /strategy-lab/snapshots/{id}` | Workbench: candidates, latest evaluations, brief. | — | HTML |
| `POST /strategy-lab/snapshots/{id}/candidates` | Save a candidate draft. | Form: candidate fields (see boundary note) | 303 |
| `POST /strategy-lab/snapshots/{id}/evaluate` | Evaluate the current candidate set and persist new evaluation records. | — | 303 |
| `GET /strategy-lab/snapshots/{id}/brief` | Rendered ranked strategy brief. | — | HTML |
| `POST /strategy-lab/candidates/{key}/decision` | Record selected or rejected plus rationale. | Form: `disposition`, `rationale` | 303 / 422 |
| `GET /api/v1/snapshots/{id}/brief` | Structured brief for tests and tooling. | — | JSON, shape from §9 |
| `POST /api/v1/snapshots/{id}/evaluations` | Same use case as the evaluate button. | — | JSON list of evaluations |

### Boundary rules

1. **Routes check shape, not racing rules.** A route may reject a missing field or a non-numeric lap in a form that expects a number (HTTP 422). It never returns `STOP_NOT_AFTER_SNAPSHOT` or any other §8 code, and never decides validity.
2. **Candidate fields stay as submitted.** `candidate id`, `pit_lap` and the context references are stored as typed by the user so that malformed drafts (for example a pit lap of `"abc"` or a lowercase ID) reach the domain and come back as visible reason codes (§8, last paragraph) instead of being refused at the door.
3. **Routes pass identifiers, not computed values.** The evaluate endpoint takes the snapshot from the URL; it accepts no request-supplied context references, as §5 forbids substitution.
4. **Views render, they do not derive.** Templates print `projected_total_s`, `rank`, `delta_to_top_s` and `reason_codes` exactly as received.

---

## 4. SQLModel entities, relationships and SQLite ownership

One SQLite file owned by the application process. Only `app/db.py` creates engines or sessions; only services write.

| Table | Key | Notes |
|---|---|---|
| `race_config` | (`race_id`, `version`) | Immutable once referenced. Compound profiles stored as child rows. |
| `compound_profile` | (config key, `compound`) | `compound_offset_s`, `degradation_s_per_lap`. |
| `tyre_inventory` | `version` | Header row for one immutable inventory. |
| `tyre_set` | (`tyre_inventory_version`, `id`) | IDs unique within a version only (§5). `available` stored as of that version. |
| `race_event_set` | `version` | Header row for one immutable event set. Seeded `aurora-events-v1` is empty. |
| `race_event` | (`race_event_set_version`, `id`) | Inclusive `start_lap` and `end_lap`; `type` stored for any value, only `SAFETY_CAR` is used by the domain. |
| `race_snapshot` | `id` | Foreign keys to config, inventory and event-set versions; `current_tyre_set_id` resolves inside the pinned inventory. Never updated. |
| `candidate` | surrogate `key`; `id` as typed | Five context references and `pit_lap` stored as submitted. Not unique on `id` at database level (see decision AD-3). Editable only until first evaluated. |
| `strategy_evaluation` | `id` | Copy of the candidate's five references; `status`, `reason_codes` (JSON), `projected_total_s` (decimal text), `breakdown` (JSON). Append-only. |
| `decision` | `id` | `candidate` key, `disposition` (selected or rejected), `rationale`. Later decisions append; they never touch evaluations. |

**Relationships:** snapshot → config, inventory, event set (many-to-one, pinned); candidate → snapshot; evaluation → candidate; decision → candidate.

**Immutability controls (defence in depth):**
- No route, service method or model helper updates a referenced config, inventory, event set, snapshot or evaluation. Change means a new version or record.
- `PRAGMA foreign_keys=ON` and unique constraints on the version keys above.
- An integration test asserts that every write path to these tables is insert-only.

**Decimal handling:** totals are persisted as decimal text, not floats, so the stored value is the value that was ranked (rounding itself happens only in the domain).

---

## 5. Pure strategy-domain boundary

**Module:** `app/domain/strategy.py`, with plain frozen data types in `app/domain/types.py` and the typed contract structure in `app/domain/contract.py`. The domain receives the contract as plain data; the file read happens outside it (section 7).

**Rules for the boundary**
- Input and output are plain immutable data, never ORM objects.
- No I/O, no clock, no randomness, no global state.
- Unresolved references are passed in as "absent" (not as a guess), and the domain reports the matching `*_NOT_FOUND` code. This keeps every §8 code in one place, including the context codes that depend on what a lookup found.
- `contract.py` defines the shape of the Appendix A contract and validates a parsed contract against it; it contains no hand-written copies of the fixed values. The values come from `data/contract/calculation-contract.json`, loaded outside the domain and passed in. A test parses the JSON block in `docs/spec.md` and fails if it differs from that data file in any value.

**Public functions (names and responsibilities; signatures are finalised in Module 7+)**

| Function | Responsibility |
|---|---|
| `validate_candidate(context, candidate, evaluation_set_ids)` | Return the ordered list of every applicable reason code (§8); never raises on malformed input. |
| `project_candidate(context, candidate)` | For a valid candidate, return the breakdown and rounded total (§6, §7, §9). |
| `evaluate_candidate(context, candidate, evaluation_set_ids)` | Validate, then project when valid; return a result with `status`, `reason_codes`, `projected_total_s`, `breakdown` (no rank yet). |
| `rank_evaluations(results)` | Assign ranks to valid results using §7 ordering; invalid results keep `rank = null`. |
| `evaluate_candidates(context, candidates)` | Whole-set entry point: evaluate each, apply duplicate-ID detection, copy context-level failures to every candidate, rank. |
| `build_brief(results, candidates)` | Produce the structured brief (§9): top candidate, alternatives in display order, assumptions, deterministic summary of at most 120 words, `delta_to_top_s`. |
| `round_half_up(value)` | The single rounding helper used by totals and deltas. |

Service code may call only `evaluate_candidates` and `build_brief`; the other functions exist for unit tests and internal composition.

### 5.1 Calculation ownership check

Every derived value in the baseline has exactly one owner, and no layer outside the domain computes it.

| Derived value | Owner | What other layers may do |
|---|---|---|
| Reason codes and their order (§8) | Domain: `validate_candidate`, `evaluate_candidates` | Store and display them as supplied. Routes return only shape errors (422); the snapshot service returns only a storage-integrity message (section 6.1). |
| Projected lap times, stints, pit loss, Safety Car eligibility | Domain: `project_candidate` | Persist the breakdown as JSON; render it as supplied. |
| Rounding of totals and deltas | Domain: `round_half_up` | Store the already rounded value as decimal text. |
| Rank and tie-breaking | Domain: `rank_evaluations` | Persist the rank; sort nothing themselves. |
| Brief: top candidate, display order, `delta_to_top_s`, summary | Domain: `build_brief` | Render in the order and with the values given. |
| Duplicate candidate ID detection | Domain: `evaluate_candidates` | Store candidates as submitted (AD-3). |

What the outer layers do that could look like logic, and why it is not calculation: routes check field shape, services choose which rows to load (exact keys only) and copy the five references from a candidate to its evaluation, persistence enforces foreign keys and insert-only writes, templates choose layout. None of these produces a total, rank, delta or reason code. Section 9 adds a test that enforces this boundary.

---

## 6. Data flows

### 6.1 Snapshot capture (Race Control)
1. Strategist or engineer submits the snapshot form.
2. Route checks shape and builds a request schema.
3. The snapshot service inserts the snapshot row with the chosen config, inventory and event-set versions and `current_tyre_set_id` as submitted. It does not check them itself.
4. The database foreign keys are the only gate: if a pinned version or tyre set does not exist, the insert is refused and the service turns that refusal into a plain form message ("version X does not exist"). This is a storage integrity message, not a reason code; the §8 codes for the same situations (`SNAPSHOT_NOT_FOUND`, `CURRENT_TYRE_SET_NOT_FOUND` and the others) are produced only by the domain when candidates are evaluated.
5. Redirect to the snapshot page.

### 6.2 Candidate drafting and validation (Strategy Lab)
1. Candidate form is saved as submitted (no repair).
2. On evaluate, the evaluation service loads the snapshot and then each referenced config, inventory, event set and the contract by **exact** key.
3. It assembles a context in which anything that did not resolve is absent, and passes all candidates of the snapshot to `evaluate_candidates`.
4. The domain returns an ordered list of results containing reason codes for invalid candidates.

### 6.3 Ranking and evaluation persistence
1. The same call returns ranked results (rank set only for valid candidates).
2. The service copies the five context references from each candidate into a new `strategy_evaluation` row; it never takes references from the request or the environment.
3. Every run inserts new rows; earlier evaluations remain.
4. The service calls `build_brief` and the page or JSON endpoint renders it as is.

### 6.4 Decision recording
1. Strategist submits `disposition` and `rationale` for one candidate.
2. The decision service inserts a decision row only; it reads no evaluation numbers and triggers no recalculation.
3. The workbench shows decisions next to the evaluation that was current when the decision was made.

---

## 7. Configuration and dev, test and prod separation

| Setting | dev | test | prod (local run for the strategy team) |
|---|---|---|---|
| `PITWALL_ENV` | `dev` | `test` | `prod` |
| Database | `data/dev.sqlite3` | temporary file or in-memory per test | `data/prod.sqlite3` |
| Seed loading | On start-up, idempotent | Per test, from fixtures | On start-up, idempotent |
| Debug pages | On | Off | Off |
| Reload | On | n/a | Off |

- Database files are git-ignored. Seed JSON files in `data/seed/` are version-controlled.
- Seed loading inserts the `aurora-v1`, `aurora-tyres-v1` and `aurora-events-v1` versions only if absent and never edits an existing version.
- At start-up, `app/config.py` reads `data/contract/calculation-contract.json` once, validates it against the structure in `app/domain/contract.py`, and refuses to start if the file is missing or malformed. The same file is used in dev, test and prod.
- No setting points at a network service; "prod" here means a local, non-debug run, because cloud runtime is out of scope (§3).
- Linting: ruff, run locally and in checks that need no runner-backed required status.

---

## 8. Validation, error handling and user-visible failure behaviour

| Class | Example | Where handled | What the user sees |
|---|---|---|---|
| Domain validation | Pit lap not after the snapshot; unavailable tyre set; unresolved reference | Domain, returned as data | The candidate stays listed as `INVALID` with its ordered reason codes; no score, no rank; never a fallback score or silent repair. |
| Request shape | Missing field, text where a number is required | Route and schema | Form re-rendered with a message beside the field (422); nothing saved. |
| Missing resource | Unknown snapshot ID in the URL | Route | 404 page. |
| Constraint breach | Attempt to create an already existing version label | Service | Form message explaining versions are immutable and a new label is required. |
| System failure | Database unavailable or file corrupt | Global handler | Plain 500 page with a generic message; details go to the server log only. |

Rules: validation never raises for bad input; the system never substitutes "latest" data; every failure the user can act on says what to change.

---

## 9. Test boundaries

| Layer | Scope | Needs | Examples |
|---|---|---|---|
| **Unit** (`tests/unit/`) | `app/domain/` only | No FastAPI, no database, no templates, no browser | Appendix A fixtures A, B, C (totals and order); the 21 reason codes and their precedence; duplicate IDs; tie-breaks; rounding at the half boundary; determinism (same input twice, same output); drift test: `data/contract/calculation-contract.json` equals the Appendix A block in `docs/spec.md`; a missing or malformed contract file is rejected. |
| **Integration** (`tests/integration/`) | Routes, services and SQLite together | `TestClient`, temporary database | Snapshot persists and reloads; exact-reference resolution and no fallback to latest; evaluation copies candidate references; recalculation adds a row; decision has no calculation effect; insert-only guarantee for immutable tables; templates show values without recomputing. |
| **Browser** (`tests/browser/`) | A few end-to-end journeys in a real browser | Running local app, temporary database | Capture a snapshot, add candidates, evaluate, read the brief, record a decision. |

Boundaries to protect:
- A domain test must fail if anything outside the domain would be needed to run it.
- An integration test must fail if a route or template contains calculation logic (checked by asserting displayed values equal stored domain output on the fixtures).
- A boundary test (unit layer) scans every module outside `app/domain/` and fails on any reference to the §8 reason-code names, the rounding helper or the ranking functions, other than through `evaluate_candidates` and `build_brief`. It also fails if `app/domain/` imports FastAPI, SQLModel, Jinja or anything from `app/routes`, `app/services` or `app/models`.

---

## 10. Traceability

### 10.1 Product acceptance criteria (§11)

Coverage: the baseline lists seven acceptance criteria in §11, and all seven appear below, in the baseline's order.

| Acceptance criterion | Architecture element | Verification layer |
|---|---|---|
| Same input always produces the same validation, breakdown, total and ranking | Pure domain, no I/O or clock; `round_half_up` used once | Unit (determinism, repeat-run test) |
| Reference cases reproduce prescribed totals and order | `evaluate_candidates`, `rank_evaluations`; fixtures loaded verbatim | Unit (fixtures A, B, C) |
| Invalid candidates stay visible with stable reason codes, no score or rank | `validate_candidate`; results as data; templates render invalid rows | Unit (codes), integration (page shows invalid rows) |
| Race Control persists and retrieves snapshots, tyre sets and events | `race_snapshot`, `tyre_set`, `race_event` tables; Race Control routes | Integration; browser |
| Strategy Lab persists drafts and presents evaluations without duplicating calculations | `candidate`, `strategy_evaluation`; evaluation service calls only the domain | Integration (values equal domain output); browser |
| A strategist can record a selected or rejected candidate with a rationale | `decision` table, decision service and route | Integration; browser |
| No action changes real-world race operations | No outbound integrations; local SQLite only; decisions have no side effect | Integration (decision does not alter evaluations); design review (no network code) |

### 10.2 Domain entities (§5)

Coverage: the baseline's §5 entity table has eight entities, and all eight appear below, in the baseline's order.

| Entity | Architecture element | Verification layer |
|---|---|---|
| Race configuration | `race_config`, `compound_profile`; seed `race-config.json` | Integration (seed loads once, no edit); unit (fixtures supply configs) |
| Compound profile | `compound_profile` | Unit (`UNKNOWN_COMPOUND`); integration |
| Race snapshot | `race_snapshot` pinned by foreign keys | Integration (immutability, pinned versions); unit (`SNAPSHOT_*` codes) |
| Tyre set | `tyre_set` in `tyre_inventory` versions | Integration; unit (`TYRE_SET_UNAVAILABLE`, `INCOMING_TYRE_*`) |
| Race event | `race_event` in `race_event_set` versions | Unit (Safety Car boundary, Reference A); integration |
| Candidate strategy | `candidate` (stored as submitted); candidate validation | Unit (`PIT_LAP_*`, `CANDIDATE_ID_*`, context codes); integration |
| Strategy evaluation | `strategy_evaluation`, append-only | Integration (recalculation adds a row, references copied); unit (shape) |
| Decision | `decision` table and service | Integration (no calculation side effect) |

### 10.3 Other fixed outputs (§9)

| Output | Architecture element | Verification layer |
|---|---|---|
| Strategy evaluation shape and breakdown keys | `evaluate_candidate` result type | Unit (exact key set) |
| Brief fields, ordering, `delta_to_top_s`, 120-word summary | `build_brief` | Unit (including no-valid-candidate case) |
| Required assumption codes show exact referenced versions | `project_candidate` assumptions | Unit |

---

## 11. Delivery plan hooks

### Module 7 thin slice (snapshot capture end to end)
`app/main.py`, `app/db.py`, `app/models.py`, `app/routes/snapshots.py` and `app/templates/` (base layout, snapshot form, snapshot detail), plus the seed loader and the three seed versions. Done when a snapshot can be captured, persisted, reloaded and displayed in a browser; no strategy calculation is involved yet.

### Module 12 coupled ranking integration point
The first place the domain and persistence meet: `app/services/evaluation.py` loads exact rows, calls `evaluate_candidates`, persists new evaluation rows and returns `build_brief`. Before this point the domain is exercised only by unit tests; this module adds the integration tests listed in section 9.

---

## 12. Considered alternatives and decisions

| ID | Decision | Alternatives considered | Outcome |
|---|---|---|---|
| AD-1 | Pure domain module with an application-service layer between routes and persistence | (a) Calculation as methods on SQLModel entities; (b) calculation inside route handlers; (c) calculation in templates or SQL views | Chosen: pure module. (a)–(c) rejected: they break D2, since logic would require a database or web stack to test and could drift between copies. |
| AD-2 | Persist every evaluation as an append-only record | Compute evaluations on demand from candidate and inputs, store nothing | **Rejected: compute on demand.** Trade-off: on-demand needs less storage and no write path, but it cannot satisfy "recalculation never silently overwrites the previous result" or prove what the strategist saw when deciding. Cost of the chosen option: more rows and an insert-only discipline to maintain. |
| AD-3 | Candidate drafts stored as submitted, without database uniqueness on candidate ID | Enforce unique candidate IDs and validate input at the route | Chosen so that duplicate or malformed IDs remain visible as `CANDIDATE_ID_DUPLICATE` / `CANDIDATE_ID_INVALID` rather than vanishing as form errors. Trade-off: weaker database guarantees, compensated by domain validation and integration tests. |
| AD-4 | Server-rendered Jinja pages with post-redirect-get and minimal JavaScript | Single-page front end over a JSON API | Chosen: matches §4 and the "no real-time updates" scope. Trade-off: fewer interactive niceties, but one rendering path and simpler testing. |
| AD-5 | **Overruled by the technical lead.** Copy the Appendix A JSON block verbatim into `data/contract/calculation-contract.json`, load it at start-up outside the domain, and guard it with a drift test against `docs/spec.md` | (a) Hand-written constants in `contract.py` (the original draft); (b) read `docs/spec.md` at run time | Chosen: data file. Against (a): the fixed values are data, not code, so there is no hand-typed copy to get wrong and a baseline version change replaces one file. Against (b): the app does not depend on the docs folder at run time. Trade-off: still two copies (data file and spec), kept honest by the drift test, and the app now depends on that file existing and being valid, so start-up refuses to run without it. The domain stays pure because it receives the contract as plain data and never reads the file. |

---

## 13. Open points for human review

These are recorded here rather than resolved silently.

1. **Directory name.** The README's layout lists `src/`, while the baseline and this architecture use `app/`. The README is not changed by this draft; the owner should decide whether to align it.
2. **Candidate ID and duplicates (AD-3).** The baseline defines `candidate_id` as the candidate's ID value and also requires duplicates to be reportable. This draft links evaluations to the candidate's surrogate key and stores the ID value alongside. Confirm this reading.
3. **Browser tests.** The baseline prescribes pytest only. Driving a real browser from pytest normally adds a plugin (for example pytest-playwright); confirm that is acceptable or keep browser tests manual.
4. **Candidate editability.** Drafts are editable until first evaluated, then frozen (an edit becomes a new candidate). The baseline says candidates are pinned to their context but does not say when a draft stops being editable.
5. **Untracked file.** `docs/Screenshot 2026-11-04 223113.png` is untracked and should not be part of this change.
