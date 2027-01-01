# LOGOS — Event Operating System
Version: v1.3

Date: 2027-01-01

---

## 1. Overview

LOGOS is the event operating system within the AIOS metasystem.

Its role is to transform unstructured inputs into structured data while maintaining:

* traceability of recorded facts
* human control
* progressive data evolution

LOGOS is not a simple tool.

It is the layer that makes data usable, comparable, and, over time, analyzable.

Architecturally, it operates as the data layer beneath AIOS:

```
AIOS (method & governance)
↓
Projects (operational execution)
↓
LOGOS (data collection & analysis)
```

---

## 2. What is LOGOS

LOGOS is an **Event Operating System**.

It is designed to:

* capture real-world events
* preserve them in raw form (raw_input)
* progressively transform them into structured data

The system is based on an:

**Event Ledger with editable drafts and protected terminal states**

### Core principles:

* users can edit NEW drafts
* WRITTEN and ERROR are terminal states
* a draft can be incomplete, but ambiguous measures can block saving
* users decide which measure to record

LOGOS does not interpret reality automatically.

It creates the conditions to analyze it reliably.

---

## 3. Role in AIOS Ecosystem

Within the AIOS metasystem:

* AIOS defines the method
* projects execute operational logic
* LOGOS manages data

LOGOS acts as:

→ the **data engine of AIOS**

### Key functions:

* collecting unstructured inputs
* progressively improving data quality
* supporting future decision-making

LOGOS does not make strategic decisions.

It enables **data-driven decisions**.

---

## 4. System Architecture

LOGOS is built on a strict separation of layers.

### Technology Stack

* Frontend: Retool
* Backend: Supabase (PostgreSQL)
* Retool JavaScript handles parsing, review and routing.
* PostgreSQL enforces references, lifecycle rules and validation when a draft becomes WRITTEN.

---

### Architectural Principle

Retool proposes structured values and asks the user to resolve ambiguity. Supabase protects persisted data. The status RPC still targets an event by ID without an atomic comparison against the reviewed version.

---

### Functional Layers

1. **Input Layer**
   → free-form data capture

2. **Parsing Layer**
   → extraction of base data (amount, unit)

3. **Match Layer**
   → suggestion of project/entity

4. **UI State Layer**
   → interface state management

5. **Processing Layer**
   → event lifecycle management

---

### Operational Flow

```
User Input  
↓  
Parsing  
↓  
Preview  
↓  
Confirmation  
↓  
Insert (status: NEW)  
↓  
User decision (WRITTEN / ERROR)
```

Users can save incomplete drafts and review them later. An unresolved conflict requires a fresh read before another decision.

---

## 5. Data Model

The data model is centered around events.

### Core tables:

* events
* projects
* entities

---

### Model characteristics

**Drafts and terminal records**

A NEW event can be corrected. Once marked WRITTEN or ERROR, it is protected against further edits.

**Raw input and structured values**

The parser keeps the source text separate from the selected measure. Project and entity links are optional and subject to reference checks. Each event can carry one measure. Record additional measures separately.

---

### Event Lifecycle

Current states:

* NEW → raw event
* WRITTEN → validated
* ERROR → rejected

Data becomes reliable only through human validation.

---

## 6. Core Concepts

### 1. Draft capture

Missing details can wait in a draft. Ambiguous quantities require clarification.

---

### 2. Suggestion ≠ decision

The system suggests.
The user decides.

---

### 3. Raw input as truth

Normalization preserves the supplied text. Users can edit the text while the event is NEW.

---

### 4. Terminal states

Closing a draft protects the record. A full correction workflow is still pending.

---

### 5. Layer separation

Each phase is isolated:

* input
* parsing
* matching
* preview
* insert

---

### 6. UI as logic engine

The UI:

* interprets
* builds previews
* supports decisions

The backend stores the record and enforces integrity checks.

---

## 7. Current Status

[M10 acceptance](00_FONDAMENTA_PROGETTO/00_PROJECT_State.md#esito-m10t2) covers draft saves, review decisions, corrections and refunds. The same request can be checked without repeating the action. A separate confirmation can record a second intentional refund. The [evidence](01_RUNTIME_LOGOS/LOGOS_SUPABASE_RUNTIME_REAL.md#prove-m10) distinguishes overlapping lock acquisition from concurrent writes by separate operators.

**Core completion is 69/100 on baseline v1.0, with 10 of 15 milestones qualified.** M10 adds nine points for traceable corrections, transaction boundaries and safe handling of repeated requests. Retool remains in Draft.

Expenses and receipts use positive euro amounts with up to four decimal places. The event type determines direction. Durations use whole positive minutes. The date describes the event itself. A new draft can suggest today in Europe/Rome. An edit preserves unchanged dates, including missing dates.

See the [acceptance record](00_FONDAMENTA_PROGETTO/00_PROJECT_State.md#accettazione-m06), [milestone matrix](00_FONDAMENTA_PROGETTO/00_PROJECT_Roadmap.md#matrice-v10-risultati-pesi-e-prove) and [database checks](01_RUNTIME_LOGOS/05_LOGOS_Database_Schema.md#guardia-m06).

---

### Completed layers

* Input reliability
* Base matching
* Label quality

---

### Initial maturity snapshot

* Data structure: ~20%
* Engine: 0%
* Analytics: 0%

---

### Current limitations

* data not fully normalized
* Project roles support the tested two-parent relationship and distinct counts per pair. Advanced genealogy and sector-specific validation on write remain outside this scope.
* no processing engine
* Synthetic aggregation checks cover selected cases. Operational reporting, obligations, due dates and full draft review remain open.

---

## 8. Vision

LOGOS evolves through a constrained sequence:

1. input stability
2. ambiguity reduction
3. label quality
4. data normalization
5. engine
6. analytics

---

### Final objective

Transform raw events into:

* comparable data
* reliable data
* a foundation for decisions

---

### Direction

LOGOS is not intended to become:

* fully automated
* interpretative

LOGOS is designed to be:

* stable
* understandable
* usable

---

## AIOS Ecosystem

LOGOS operates within the AIOS system as the data engine.

Related components:

- **AIOS_CORE** [https://github.com/moody58/aios_core] — defines the method and system structure  
- **AIOS_PROJECT_TEMPLATE** [https://github.com/moody58/aios_project_template] — used to create structured project instances  

LOGOS connects raw data with the broader decision-making system.

---

## 9. Open Collaboration

This project is part of a broader experimental system (AIOS).

It is shared openly to explore ideas, structures, and workflows.

If you find this interesting or plan to build upon it, feel free to reach out — I’d be glad to connect.

---

This project is part of a broader experimental system (AIOS).

LOGOS acts as the data and analysis engine of the system.

If you find this interesting or want to explore integrations,
feel free to reach out.

## Revision history

v1.0 — 2026-11-27 — Prima versione dichiarata del README. Aggiornato lo stato M04/M05 e rettificato il limite storico sulla gerarchia.

v1.1 — 2026-12-21 — Updated Core completion and the limits of M05 acceptance.

v1.2 — 2026-12-26 — Updated M06 acceptance, draft editing, validation and reporting limits.

v1.3 — 2027-01-01 — Updated the Core score and documented the scope of M10 verification.
