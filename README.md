# LOGOS — Event Operating System
Versione: v1.1

Date: 2026-12-21

---

## 1. Overview

LOGOS is the event operating system within the AIOS metasystem.

Its role is to transform unstructured inputs into structured data while maintaining:

* full traceability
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

**Event Ledger (append-only, user-driven)**

### Core principles:

* events are immutable
* data evolves through state, not modification
* input is never blocked
* the user remains in control of decisions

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
* Logic: client-side (JavaScript)
* Server: passive

---

### Architectural Principle

**Passive database**

The database:

* does not enforce business logic
* does not interpret data
* does not control flows

Logic is handled at the application layer.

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

The system is:

* deterministic
* non-blocking
* user-driven

---

## 5. Data Model

The data model is centered around events.

### Core tables:

* events
* projects
* entities

---

### Model characteristics

**Append-only**

* events are immutable
* no destructive updates

**Raw-first**

* raw_input is always stored
* it represents the source of truth

**Loose relationships**

* project/entity are optional
* minimal constraints

**Non-intelligent database**

* no embedded business logic
* no automatic interpretation

---

### Event Lifecycle

Current states:

* NEW → raw event
* WRITTEN → validated
* ERROR → rejected

Data becomes reliable only through human validation.

---

## 6. Core Concepts

### 1. Non-blocking input

Saving data is prioritized over correcting it.

---

### 2. Suggestion ≠ decision

The system suggests.
The user decides.

---

### 3. Raw input as truth

Original data is never altered.

---

### 4. Append-only

No retroactive changes.
Only state evolution.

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

The backend stores data.

---

## 7. Current Status

Core completion reached **52%** on baseline v1.0 (8 of 15 milestones passed). M04 documentation is published. M05 passed technical and functional acceptance for stable hierarchies, explicit operation links and role assignments. Retool remains in Draft. See the [current project state](00_FONDAMENTA_PROGETTO/00_PROJECT_State.md#accettazione-m05).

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
* no analytics layer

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
