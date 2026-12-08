# VAP JourneyGuard: Technical Implementation Blueprint

Dec 7, 2026 · @boss

**Intelligent Patient Journey Recovery and Coordination Engine** | Team VAP | CODERED’26 | Cassette Labs, Idea 1

> **How to read this document.** Every capability is tagged **\[WORKING\]** (real code, real database writes in the prototype), **\[MOCKED\]** (simulated hospital, lab or SMS behaviour behind a real interface) or **\[FUTURE\]** (production work, not built for the hackathon). No test result, latency or accuracy figure appears here. Numbers such as the 1.5 s first-audio target and the 100 planned tests are the team’s targets, not results.

**Sources read:** the master prompt, the Survey of Current Solutions PDF, the Loom script PDF and the 6-slide CODERED26 deck. The Loom page itself is access-controlled, so only its public summary was readable; it matches the script, which I treated as the source of truth.

**Assumptions to confirm in Phase 1 (I cannot see the team repository):**

1. The main project already has `patients` and probably `appointments`, doctors and slots tables. JourneyGuard reads them through an adapter and does not recreate them.
2. Patient IDs are text such as `PAT-1001`.
3. The main project owns login and identity verification, LiveKit room creation and the voice-agent tool layer.
4. The voice agent’s tools (book, check report, and so on) can be re-pointed at JourneyGuard endpoints instead of calling the hospital API directly. This is the single most important integration point (section 16).
5. Team: Vishal M (leader), Aarushi Gupta, Prem Gopal Soni, Saugat Rauniyar. The deck and script say Vishal presents the patient-facing story and Prem the technical approach; other module owners are not named anywhere, so section 16 lists them as to-be-confirmed.

---

## 1. Executive Summary

JourneyGuard is the reliability layer of the AI Hospital Receptionist. It tracks every important patient action as a **journey** (not a chat history), proves each action against an authoritative system before announcing it, and recovers when something breaks.

Four guarantees define the module. Each one is testable and each one has a demo moment:

| # | Guarantee | How it is enforced |
| --- | --- | --- |
| G1 | **No false confirmation.** The assistant never says an appointment is booked until the hospital system has confirmed it. | Only the backend can set `CONFIRMED`, and only after a gateway response or a reconciliation lookup. The LLM has no such tool. |
| G2 | **No duplicates.** The same booking request produces one appointment. | Server-derived idempotency key, unique indexes, hospital-side idempotency, transactional state changes. |
| G3 | **No silent loss.** An interrupted or failed action is saved, retried safely or handed to a human, and always visible. | Checkpoints, pending tasks, retry worker, recovery log, staff queue. |
| G4 | **Emergency interrupts routine work.** Once a risk signal arrives, booking stops and a human is notified with context. | Deterministic escalation override that no routine transition can bypass. |

The **Failure Simulation Lab** lets a judge break the system on purpose (drop the call, take the hospital API down, send a duplicate, delay a lab report, trigger an escalation), then inspect the database and audit log to see what the engine did.

**Core message:** *Do not build another AI receptionist. Build the hospital receptionist that knows how to recover when everything goes wrong.*

## 2. Problem Statement

The pitch script opens with the problem: a call drops just as the patient confirms a slot, the patient calls back and does not know whether the booking happened, later calls again about reports and follow-up, and meanwhile someone urgent waits on the same line. Four concrete failure classes follow:

1. **Ambiguous outcome.** The call or API fails after the request was sent. Nobody knows whether the appointment exists. A naive retry may double-book; a naive “sorry, try again” may lose the patient.
2. **Repeated action.** The patient, the network or the voice agent repeats the request. Without idempotency, two slots are consumed.
3. **Hidden dependency.** A follow-up is meaningless until a report exists. Bots that treat every call independently either book too early or forget the follow-up.
4. **Safety interruption.** A serious symptom mentioned during routine work must stop the routine work.

> **Evidence caution.** The team survey cites industry sources for dropped-call and abandonment figures (for example an average 7% call abandonment). I have not verified those sources. Check each citation before quoting any number on stage; the demo does not depend on them.

## 3. Why JourneyGuard Is Different

The survey (whose competitor claims are explicitly “not independently verified”) concludes that booking, reminders and multilingual conversation are commodity features. JourneyGuard therefore competes on **demonstrable behaviour under failure**, not on a claim about any named product.

| Typical voice receptionist demo | JourneyGuard demo |
| --- | --- |
| Shows the happy path. | Lets the judge break the happy path. |
| State lives in the chat transcript. | State lives in a database journey with verified checkpoints. |
| “Booked!” is generated by the LLM. | “Booked” is a template released only by backend verification. |
| A dropped call restarts the conversation. | A dropped call is detected, saved, reconciled against the hospital record on reconnect. |
| Failures are invisible. | Every failure, retry and decision is in an append-only audit trail on the staff dashboard. |

## 4. Feature Scope and Requirements

| Feature | Prototype status | Notes |
| --- | --- | --- |
| Journey state machine, checkpoints, events | **\[WORKING\]** | Core of the module. |
| Idempotent booking and reconciliation | **\[WORKING\]** | Real Postgres transactions and constraints. |
| Retry worker with backoff | **\[WORKING\]** | Redis-backed queue. |
| Report dependency and follow-up trigger | **\[WORKING\]** logic, **\[MOCKED\]** lab system | Lab status comes from the mock API. |
| Escalation workflow and staff alert | **\[WORKING\]** workflow, **\[MOCKED\]** nurse transfer | Staff acknowledgement is a dashboard button. |
| Failure Simulation Lab | **\[WORKING\]** | Faults injected into mock services only. |
| Journey Passport and recovery dashboard | **\[WORKING\]** | Same data, role-filtered. |
| Real call-drop via LiveKit | **\[WORKING\]** if the voice integration is ready, otherwise the scripted-channel mode | See section 9. |
| SMS/WhatsApp notification | **\[MOCKED\]** | Shown as an on-screen message card. |
| Real hospital HIS integration, telephony, clinical-grade risk detection | **\[FUTURE\]** | Not claimed. |

**Functional requirements**

- FR-1 Create and retrieve one open journey per patient.
- FR-2 Save a checkpoint after every step, marking it INTENT (unverified) or VERIFIED.
- FR-3 Book appointments idempotently; return the existing appointment for repeats.
- FR-4 Reconcile with the hospital system before any retry.
- FR-5 Park failed work as a pending task; retry safely; give up to a human after a limit.
- FR-6 Block report-dependent follow-ups until the report is verified READY; trigger them when it is.
- FR-7 On a risk signal, suspend routine work, notify staff with context, track acknowledgement.
- FR-8 Restore the last verified state after a disconnect, after identity verification.
- FR-9 Provide the simulation lab, passport, recovery log and staff views.

**Non-functional requirements:** every state change is transactional and audited; synthetic data only; no PHI in logs; safe to run on a laptop with Docker (PostgreSQL and Redis only).

**Out of scope:** diagnosis, treatment advice, payments, real SMS, real telephony, pgvector FAQ retrieval (owned elsewhere), multilingual speech quality.

## 5. Complete System Architecture

### 5.1 The three levels of truth

The whole design rests on separating what was **claimed**, **recorded** and **verified**:

| Level | Meaning | Example | May the patient be told it is done? |
| --- | --- | --- | --- |
| CLAIMED | The patient or the LLM said it | “Book me Dr. Patel on 9 Dec at 10” | No |
| RECORDED | JourneyGuard saved the intent | `appointment_requests` row, status `RECEIVED` | No |
| VERIFIED | An authoritative system confirmed | Hospital API returned appointment `APT-555`, or a lookup found it | **Yes** |

### 5.2 What the AI owns and what code owns

| AI (probabilistic) | Deterministic backend (JourneyGuard) |
| --- | --- |
| Speech recognition and speech synthesis | State transitions and their guards |
| Understanding the caller, extracting intent and slot, doctor, date | Whether a booking is confirmed |
| Phrasing friendly replies **from approved templates** | Idempotency, duplicate detection, retries |
| Summarising the conversation for the staff handoff (text only) | Whether a report is ready (asked from the lab API) |
|  | Whether an emergency handoff was completed (set only by staff or telephony callback) |
|  | Payment success (out of scope; same rule: never the LLM) |

**Rule:** the LLM can only *request* actions through tools. Each tool returns a structured result `{verified: bool, status, template_id, facts}`. The voice agent may speak only templates keyed by `template_id`, filled with `facts`.

### 5.3 Components

| Component | Responsibility | Owns |
| --- | --- | --- |
| Next.js frontend | Overview, Lab, Passport, Recovery Logs, Staff Dashboard | UI state only |
| LiveKit voice interface | Audio transport; emits participant join/leave events | Rooms, tracks |
| FastAPI backend | HTTP and WebSocket API, authentication, validation | Routes |
| JourneyGuard engine | State machine, services, rules, workflow | Journey logic |
| PostgreSQL | Source of truth for journeys, events, requests, tasks, audit | All durable state |
| Redis | Job queue, per-journey locks, pub/sub for live updates | Nothing durable |
| Mock hospital APIs | Slots, appointments, lab reports, fault switches | Separate DB schema |
| Staff dashboard | Monitor, acknowledge, take over | Views and actions |
| Failure Simulation Lab | Run scenarios, inject faults, show DB proof | Simulation runs |

### 5.4 PostgreSQL versus Redis

PostgreSQL is **always** the source of truth. If Redis is wiped, a sweeper rebuilds the queue from `pending_tasks` rows whose status is `PENDING` or `RETRY_SCHEDULED`. Redis holds: the Arq job queue, a short `SET NX PX` lock per journey (an optimisation, since correctness comes from `SELECT ... FOR UPDATE`), and pub/sub channels that feed WebSockets.

## 6. Architecture and Sequence Diagrams

### 6.1 High-level architecture

```mermaid
flowchart LR
  P[Patient voice call] --> LK[LiveKit WebRTC]
  LK --> VA[Voice agent: ASR, LLM, TTS]
  VA -->|tool calls only| JG[JourneyGuard engine]
  SAF[Safety circuit breaker] -->|risk signal| JG
  JG <--> PG[(PostgreSQL)]
  JG <--> RD[(Redis)]
  JG <--> HG[Hospital gateway]
  HG <--> MH[Mock hospital APIs]
  JG --> WS[WebSocket events]
  WS --> DASH[Staff dashboard]
  WS --> PASS[Journey Passport]
  LAB[Failure Simulation Lab] -->|inject faults| MH
  LAB -->|drop call, duplicate, emergency| JG
```

### 6.2 Component-level architecture

```mermaid
flowchart TB
  subgraph FE[Next.js frontend]
    OV[Overview]
    LABUI[Simulation Lab]
    PS[Passport]
    RL[Recovery Logs]
    SD[Staff Dashboard]
  end
  subgraph API[FastAPI backend]
    R[Routes]
    S[Services]
    W[Workflow: state machine and guards]
    REPO[Repositories]
    GW[Hospital gateway interface]
  end
  subgraph WK[Arq workers]
    RW[Retry worker]
    RC[Reconcile sweeper]
    RP[Report watcher]
    ET[Escalation timeout]
  end
  subgraph DB[PostgreSQL]
    JGS[(schema journeyguard)]
    MHS[(schema mock_hospital)]
  end
  RDS[(Redis: queue, locks, pubsub)]
  FE -->|REST and WebSocket| R
  R --> S
  S --> W
  S --> REPO
  S --> GW
  REPO --> JGS
  GW -->|HTTP| MHM[Mock hospital routes]
  MHM --> MHS
  S --> RDS
  RDS --> WK
  WK --> S
  LK[LiveKit webhook] --> R
  VT[Voice agent tools] --> R
```

### 6.3 Data flow

```mermaid
flowchart LR
  A[Patient utterance] -->|1 audio| B[ASR and LLM intent]
  B -->|2 tool call with intent| C[JourneyGuard service]
  C -->|3 lock and read journey| D[(journeyguard tables)]
  C -->|4 write intent and event| D
  C -->|5 request with idempotency key| E[Hospital gateway]
  E -->|6 HTTP| F[(mock_hospital tables)]
  F -->|7 result or failure| E
  E -->|8 verified result| C
  C -->|9 commit state, checkpoint, event| D
  C -->|10 publish event| G[(Redis pubsub)]
  G -->|11 WebSocket| H[Dashboard and Passport]
  C -->|12 template id and facts| B
  B -->|13 approved wording| I[Patient hears reply]
```

### 6.4 Sequence: call-drop recovery

```mermaid
sequenceDiagram
  autonumber
  participant Pt as Patient
  participant LK as LiveKit
  participant JG as JourneyGuard
  participant DB as PostgreSQL
  participant H as Mock hospital
  Pt->>JG: Book Dr Patel 9 Dec 10:00
  JG->>DB: tx1 request RECEIVED, state APPOINTMENT_PROCESSING, INTENT checkpoint
  JG->>H: POST appointments with Idempotency-Key
  H-->>H: commits APT-555
  LK--xPt: connection lost
  LK->>JG: webhook participant_left
  JG->>DB: state INTERRUPTED, resume_state saved, event CALL_DROPPED
  Note over Pt,JG: Patient calls back and passes identity check
  Pt->>JG: reconnect
  JG->>DB: load last VERIFIED and INTENT checkpoints, state RECOVERY_IN_PROGRESS
  JG->>H: GET appointments by client_ref
  H-->>JG: found APT-555
  JG->>DB: tx request CONFIRMED, state RECOVERED, recovery_log RECOVERED
  JG-->>Pt: template T-RECOVERED-CONFIRMED with slot facts
```

### 6.5 Sequence: duplicate booking prevention

```mermaid
sequenceDiagram
  autonumber
  participant Pt as Patient or Lab
  participant JG as JourneyGuard
  participant DB as PostgreSQL
  participant H as Mock hospital
  Pt->>JG: book request A
  JG->>DB: INSERT request ON CONFLICT DO NOTHING, key K
  DB-->>JG: inserted
  JG->>H: create with Idempotency-Key K
  H-->>JG: APT-555
  JG->>DB: CONFIRMED
  Pt->>JG: same request again
  JG->>DB: INSERT ON CONFLICT DO NOTHING, key K
  DB-->>JG: no row, existing returned
  JG->>DB: event DUPLICATE_REQUEST_BLOCKED
  JG-->>Pt: existing APT-555, duplicate true, no hospital call
```

### 6.6 Sequence: hospital API failure and recovery

```mermaid
sequenceDiagram
  autonumber
  participant Pt as Patient
  participant JG as JourneyGuard
  participant DB as PostgreSQL
  participant Q as Redis queue
  participant H as Mock hospital
  Pt->>JG: book slot
  JG->>DB: request RECEIVED, PROCESSING
  JG->>H: create appointment
  H--xJG: 503 unavailable
  JG->>DB: request PENDING_RETRY, state SERVICE_UNAVAILABLE, pending_task
  JG->>Q: enqueue retry with backoff
  JG-->>Pt: T-SERVICE-DOWN, not booked yet, request saved
  Note over H: Judge presses Restore Service
  Q->>JG: retry job
  JG->>H: GET by client_ref, reconcile first
  H-->>JG: not found
  JG->>H: create with same key
  H-->>JG: APT-555
  JG->>DB: CONFIRMED, task DONE, event RETRY_SUCCEEDED
  JG-->>Pt: notification T-LATE-CONFIRMED
```

### 6.7 Sequence: report-aware follow-up

```mermaid
sequenceDiagram
  autonumber
  participant Pt as Patient
  participant JG as JourneyGuard
  participant DB as PostgreSQL
  participant L as Mock lab API
  participant W as Report watcher
  Pt->>JG: I want a follow-up
  JG->>L: GET report status
  L-->>JG: PENDING
  JG->>DB: pending_task WAITING_DEPENDENCY on report, state REPORT_PENDING
  JG-->>Pt: T-REPORT-PENDING, we will contact you when ready
  Note over L: Judge turns the delay off, report becomes READY
  W->>L: poll or receive report-ready event
  L-->>W: READY
  W->>JG: report_ready event
  JG->>L: verify status again
  JG->>DB: report READY, task READY, state REPORT_READY then FOLLOW_UP_PENDING
  JG-->>Pt: notification with scheduling offer, no auto-booking
```

### 6.8 Sequence: emergency escalation

```mermaid
sequenceDiagram
  autonumber
  participant Pt as Patient
  participant SC as Safety circuit breaker
  participant JG as JourneyGuard
  participant DB as PostgreSQL
  participant SD as Staff dashboard
  Pt->>SC: mentions serious symptom during routine booking
  SC->>JG: risk signal with urgency
  JG->>DB: one tx: state ESCALATED, resume_state saved, routine tasks SUSPENDED, escalation CREATED
  JG->>SD: WebSocket alert with context and unfinished request
  JG-->>Pt: T-ESCALATION fixed wording, no diagnosis
  SD->>JG: staff acknowledges
  JG->>DB: escalation ACKNOWLEDGED
  SD->>JG: handoff complete
  JG->>DB: HANDOFF_COMPLETED, state HUMAN_REVIEW_REQUIRED
  Note over JG,DB: If no acknowledgement before the deadline the timeout worker triggers the approved fallback
```

## 7. Database Schema and SQL

### 7.1 What exists and what is new

JourneyGuard adds its own schema and never creates a second patient or appointment system.

| Master-prompt table | Where it lives | Status |
| --- | --- | --- |
| `patients` | `public.patients` (main project) | **EXISTING (assumed)**. Referenced by foreign key. A DEV-ONLY stub is provided for laptops without the main DB. |
| `appointments` | Main project table if it exists, otherwise `mock_hospital.appointments` | **EXISTING or MOCK**. JourneyGuard stores only a *request ledger* (`appointment_requests`) plus the hospital appointment ID. |
| `lab_reports` | `mock_hospital.lab_reports` (authoritative mock) | **MOCK**. JourneyGuard keeps `lab_report_links` with last-known status. |
| `patient_journeys`, `journey_events`, `journey_checkpoints`, `pending_tasks`, `recovery_logs`, `escalation_events`, `simulation_runs` | `journeyguard.*` | **NEW** |
| `call_sessions`, `appointment_requests`, `lab_report_links` | `journeyguard.*` | **NEW** (added because recovery needs them) |
| `doctors`, `slots`, `fault_config`, `request_log` | `mock_hospital.*` | **MOCK** |

Separate schemas matter for the demo: the simulator’s database role can write only to `mock_hospital.fault_config` and `journeyguard.simulation_runs`, so a fault can never touch the main hospital tables.

### 7.2 SQL (PostgreSQL 14+)

```sql
CREATE SCHEMA IF NOT EXISTS journeyguard;
CREATE SCHEMA IF NOT EXISTS mock_hospital;

-- DEV ONLY. Skip if public.patients already exists. Confirm real column names in Phase 1.
CREATE TABLE IF NOT EXISTS public.patients (
  patient_id TEXT PRIMARY KEY,            -- e.g. PAT-1001
  full_name  TEXT NOT NULL,
  phone      TEXT,
  language   TEXT NOT NULL DEFAULT 'en'
);

-- ======================= journeyguard (NEW) =======================
CREATE TABLE journeyguard.patient_journeys (
  journey_id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  journey_code        TEXT NOT NULL UNIQUE,                 -- shown to patient, e.g. JRN-1001
  patient_id          TEXT NOT NULL REFERENCES public.patients(patient_id),
  state               TEXT NOT NULL DEFAULT 'NEW',
  last_verified_state TEXT NOT NULL DEFAULT 'NEW',          -- lifecycle states only
  resume_state        TEXT,                                 -- where to go back to after an exception
  version             INTEGER NOT NULL DEFAULT 0,           -- optimistic lock
  language            TEXT NOT NULL DEFAULT 'en',
  is_synthetic        BOOLEAN NOT NULL DEFAULT FALSE,
  needs_human         BOOLEAN NOT NULL DEFAULT FALSE,
  opened_at           TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
  closed_at           TIMESTAMPTZ,
  CONSTRAINT ck_state CHECK (state IN ('NEW','REGISTERED','APPOINTMENT_REQUESTED','APPOINTMENT_PROCESSING',
    'APPOINTMENT_CONFIRMED','VISIT_COMPLETED','REPORT_PENDING','REPORT_READY','FOLLOW_UP_PENDING',
    'FOLLOW_UP_SCHEDULED','INTERRUPTED','PENDING_VERIFICATION','RECOVERY_IN_PROGRESS','RECOVERED',
    'SERVICE_UNAVAILABLE','ESCALATED','HUMAN_REVIEW_REQUIRED','CANCELLED')),
  CONSTRAINT ck_last_verified CHECK (last_verified_state IN ('NEW','REGISTERED','APPOINTMENT_REQUESTED',
    'APPOINTMENT_PROCESSING','APPOINTMENT_CONFIRMED','VISIT_COMPLETED','REPORT_PENDING','REPORT_READY',
    'FOLLOW_UP_PENDING','FOLLOW_UP_SCHEDULED'))
);
CREATE UNIQUE INDEX uq_one_open_journey ON journeyguard.patient_journeys(patient_id) WHERE closed_at IS NULL;
CREATE INDEX ix_journeys_state ON journeyguard.patient_journeys(state) WHERE closed_at IS NULL;
CREATE INDEX ix_journeys_human ON journeyguard.patient_journeys(needs_human) WHERE needs_human;

CREATE TABLE journeyguard.call_sessions (
  session_id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  journey_id           UUID NOT NULL REFERENCES journeyguard.patient_journeys(journey_id),
  livekit_room         TEXT NOT NULL UNIQUE,
  channel              TEXT NOT NULL DEFAULT 'VOICE' CHECK (channel IN ('VOICE','SCRIPTED','WEB')),
  identity_verified_at TIMESTAMPTZ,                         -- set from the main auth module, never by the LLM
  started_at           TIMESTAMPTZ NOT NULL DEFAULT now(),
  ended_at             TIMESTAMPTZ,
  end_reason           TEXT CHECK (end_reason IN ('NORMAL','DROPPED','SIMULATED_DROP','TRANSFERRED_TO_STAFF')),
  last_heartbeat_at    TIMESTAMPTZ
);
CREATE INDEX ix_sessions_journey ON journeyguard.call_sessions(journey_id, started_at DESC);

CREATE TABLE journeyguard.journey_events (            -- APPEND-ONLY audit trail
  event_id          BIGSERIAL PRIMARY KEY,
  journey_id        UUID NOT NULL REFERENCES journeyguard.patient_journeys(journey_id),
  seq               INTEGER NOT NULL,                       -- per-journey sequence
  event_type        TEXT NOT NULL,                          -- e.g. CALL_DROPPED, DUPLICATE_REQUEST_BLOCKED
  from_state        TEXT,
  to_state          TEXT,
  actor_type        TEXT NOT NULL CHECK (actor_type IN ('PATIENT','CAREGIVER','VOICE_AGENT','ENGINE','WORKER','STAFF','SYSTEM','SIMULATOR')),
  actor_id          TEXT,
  source            TEXT NOT NULL,                          -- HOSPITAL_API, DB, LIVEKIT, SAFETY, DASHBOARD, SIMULATOR
  correlation_id    UUID,                                   -- ties request, task, recovery and events together
  payload           JSONB NOT NULL DEFAULT '{}'::jsonb,     -- redacted before insert
  simulation_run_id UUID,
  prev_hash         TEXT,
  event_hash        TEXT NOT NULL,                          -- sha256 chain, see 7.4
  created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (journey_id, seq)
);
CREATE INDEX ix_events_journey_time ON journeyguard.journey_events(journey_id, created_at);
CREATE INDEX ix_events_type_time    ON journeyguard.journey_events(event_type, created_at DESC);
CREATE INDEX ix_events_corr         ON journeyguard.journey_events(correlation_id);

CREATE FUNCTION journeyguard.forbid_mutation() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN RAISE EXCEPTION '% is append-only', TG_TABLE_NAME; END $$;
CREATE TRIGGER trg_events_immutable BEFORE UPDATE OR DELETE ON journeyguard.journey_events
  FOR EACH ROW EXECUTE FUNCTION journeyguard.forbid_mutation();

CREATE TABLE journeyguard.journey_checkpoints (
  checkpoint_id       UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  journey_id          UUID NOT NULL REFERENCES journeyguard.patient_journeys(journey_id),
  seq                 INTEGER NOT NULL,
  kind                TEXT NOT NULL CHECK (kind IN ('INTENT','VERIFIED')),
  state               TEXT NOT NULL,
  data                JSONB NOT NULL DEFAULT '{}'::jsonb,   -- minimal: doctor_id, slot_id, request_id, report_id
  verified            BOOLEAN NOT NULL,
  verification_source TEXT CHECK (verification_source IN ('HOSPITAL_API','RECONCILIATION','LAB_API','STAFF','NONE')),
  session_id          UUID REFERENCES journeyguard.call_sessions(session_id),
  created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (journey_id, seq),
  CONSTRAINT ck_verified_kind CHECK ((kind = 'VERIFIED') = verified),
  CONSTRAINT ck_verified_source CHECK (NOT verified OR verification_source <> 'NONE')
);
CREATE INDEX ix_ckpt_latest ON journeyguard.journey_checkpoints(journey_id, kind, seq DESC);

CREATE TABLE journeyguard.appointment_requests (      -- request ledger, NOT a second appointments table
  request_id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  journey_id              UUID NOT NULL REFERENCES journeyguard.patient_journeys(journey_id),
  patient_id              TEXT NOT NULL REFERENCES public.patients(patient_id),
  kind                    TEXT NOT NULL DEFAULT 'INITIAL' CHECK (kind IN ('INITIAL','FOLLOW_UP')),
  doctor_id               TEXT NOT NULL,
  slot_id                 TEXT NOT NULL,
  slot_start              TIMESTAMPTZ NOT NULL,
  idempotency_key         TEXT NOT NULL,
  status                  TEXT NOT NULL DEFAULT 'RECEIVED' CHECK (status IN ('RECEIVED','SUBMITTING','CONFIRMED',
                            'REJECTED','PENDING_RETRY','UNKNOWN_OUTCOME','CANCELLED','NEEDS_HUMAN')),
  hospital_appointment_id TEXT,
  verified                BOOLEAN NOT NULL DEFAULT FALSE,
  verification_source     TEXT CHECK (verification_source IN ('HOSPITAL_API','RECONCILIATION','STAFF')),
  attempt_count           INTEGER NOT NULL DEFAULT 0,
  last_error_code         TEXT,
  response_snapshot       JSONB,
  created_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
  verified_at             TIMESTAMPTZ,
  CONSTRAINT uq_idempotency UNIQUE (idempotency_key),
  -- G1 enforced by the database itself: CONFIRMED requires verification evidence
  CONSTRAINT ck_confirmed_is_verified CHECK (status <> 'CONFIRMED'
    OR (verified AND hospital_appointment_id IS NOT NULL AND verified_at IS NOT NULL))
);
CREATE UNIQUE INDEX uq_active_slot_per_patient ON journeyguard.appointment_requests(patient_id, slot_id)
  WHERE status IN ('RECEIVED','SUBMITTING','CONFIRMED','PENDING_RETRY','UNKNOWN_OUTCOME');
CREATE UNIQUE INDEX uq_hospital_appt ON journeyguard.appointment_requests(hospital_appointment_id)
  WHERE hospital_appointment_id IS NOT NULL;
CREATE INDEX ix_req_open ON journeyguard.appointment_requests(status, updated_at)
  WHERE status IN ('SUBMITTING','PENDING_RETRY','UNKNOWN_OUTCOME');

CREATE TABLE journeyguard.lab_report_links (
  link_id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  journey_id         UUID NOT NULL REFERENCES journeyguard.patient_journeys(journey_id),
  hospital_report_id TEXT NOT NULL,
  test_name          TEXT,
  last_known_status  TEXT NOT NULL CHECK (last_known_status IN ('ORDERED','PENDING','READY','UNAVAILABLE')),
  last_checked_at    TIMESTAMPTZ,
  ready_at           TIMESTAMPTZ,
  UNIQUE (journey_id, hospital_report_id)
);

CREATE TABLE journeyguard.pending_tasks (
  task_id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  journey_id      UUID NOT NULL REFERENCES journeyguard.patient_journeys(journey_id),
  task_type       TEXT NOT NULL CHECK (task_type IN ('RETRY_BOOKING','VERIFY_BOOKING','FOLLOW_UP_AFTER_REPORT',
                    'PREPARATION_INSTRUCTIONS','NOTIFY_PATIENT','STAFF_REVIEW')),
  status          TEXT NOT NULL DEFAULT 'PENDING' CHECK (status IN ('WAITING_DEPENDENCY','PENDING','RETRY_SCHEDULED',
                    'IN_PROGRESS','DONE','FAILED','NEEDS_HUMAN','SUSPENDED','CANCELLED')),
  depends_on_type TEXT NOT NULL DEFAULT 'NONE' CHECK (depends_on_type IN ('NONE','LAB_REPORT','APPOINTMENT_REQUEST','VISIT')),
  depends_on_ref  TEXT,
  request_id      UUID REFERENCES journeyguard.appointment_requests(request_id),
  dedupe_key      TEXT NOT NULL UNIQUE,                    -- one task per purpose, e.g. FOLLOWUP:JRN-1001:LAB-3001
  payload         JSONB NOT NULL DEFAULT '{}'::jsonb,
  attempts        INTEGER NOT NULL DEFAULT 0,
  max_attempts    INTEGER NOT NULL DEFAULT 5,
  next_attempt_at TIMESTAMPTZ,
  locked_by       TEXT,
  locked_until    TIMESTAMPTZ,
  last_error      TEXT,
  created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
  completed_at    TIMESTAMPTZ
);
CREATE INDEX ix_tasks_due ON journeyguard.pending_tasks(next_attempt_at) WHERE status IN ('PENDING','RETRY_SCHEDULED');
CREATE INDEX ix_tasks_dep ON journeyguard.pending_tasks(depends_on_type, depends_on_ref) WHERE status = 'WAITING_DEPENDENCY';
CREATE INDEX ix_tasks_journey ON journeyguard.pending_tasks(journey_id, status);

CREATE TABLE journeyguard.recovery_logs (
  recovery_id       UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  journey_id        UUID NOT NULL REFERENCES journeyguard.patient_journeys(journey_id),
  failure_type      TEXT NOT NULL CHECK (failure_type IN ('CALL_DROP','DUPLICATE_REQUEST','API_UNAVAILABLE',
                      'RESPONSE_LOST','REPORT_DELAY','EMERGENCY','ENGINE_CRASH')),
  trigger_event_id  BIGINT REFERENCES journeyguard.journey_events(event_id),
  detected_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
  detected_by       TEXT NOT NULL,                          -- LIVEKIT_WEBHOOK, GATEWAY, SWEEPER, SAFETY, IDEMPOTENCY
  recovery_action   TEXT NOT NULL,                          -- RECONCILED_FOUND, RESUMED, RETRIED, ESCALATED, DUPLICATE_BLOCKED ...
  outcome           TEXT NOT NULL DEFAULT 'IN_PROGRESS' CHECK (outcome IN ('IN_PROGRESS','RECOVERED','UNRESOLVED_HUMAN','FAILED')),
  resolved_at       TIMESTAMPTZ,
  staff_intervention BOOLEAN NOT NULL DEFAULT FALSE,
  staff_user_id     TEXT,
  details           JSONB NOT NULL DEFAULT '{}'::jsonb,
  simulation_run_id UUID
);
CREATE INDEX ix_recovery_journey ON journeyguard.recovery_logs(journey_id, detected_at DESC);
CREATE INDEX ix_recovery_open ON journeyguard.recovery_logs(outcome) WHERE outcome IN ('IN_PROGRESS','UNRESOLVED_HUMAN');

CREATE TABLE journeyguard.escalation_events (
  escalation_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  journey_id           UUID NOT NULL REFERENCES journeyguard.patient_journeys(journey_id),
  session_id           UUID REFERENCES journeyguard.call_sessions(session_id),
  risk_source          TEXT NOT NULL CHECK (risk_source IN ('CIRCUIT_BREAKER','KEYWORD_FALLBACK','STAFF','SIMULATOR')),
  urgency              TEXT NOT NULL CHECK (urgency IN ('URGENT','EMERGENT','UNCERTAIN')),
  status               TEXT NOT NULL DEFAULT 'CREATED' CHECK (status IN ('CREATED','NOTIFIED','ACKNOWLEDGED',
                         'HANDOFF_COMPLETED','FALLBACK_TRIGGERED','UNRESOLVED_ALERT','RESOLVED')),
  concern_summary      TEXT,                                -- redacted, patient words, no diagnosis
  unfinished_request   JSONB,                               -- e.g. the follow-up slot being chosen
  context              JSONB NOT NULL DEFAULT '{}'::jsonb,  -- journey status, appointment, language
  triggered_at         TIMESTAMPTZ NOT NULL DEFAULT now(),
  notified_at          TIMESTAMPTZ,
  ack_deadline_at      TIMESTAMPTZ,
  acknowledged_at      TIMESTAMPTZ,
  acknowledged_by      TEXT,
  handoff_completed_at TIMESTAMPTZ,
  fallback_triggered_at TIMESTAMPTZ,
  resolution_note      TEXT,
  simulation_run_id    UUID
);
CREATE UNIQUE INDEX uq_open_escalation ON journeyguard.escalation_events(journey_id) WHERE status <> 'RESOLVED';
CREATE INDEX ix_escalation_open ON journeyguard.escalation_events(status, triggered_at) WHERE status <> 'RESOLVED';

CREATE TABLE journeyguard.simulation_runs (
  run_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  scenario_code TEXT NOT NULL CHECK (scenario_code IN ('CALL_DROP','DUPLICATE_REQUEST','API_FAILURE','REPORT_DELAY','EMERGENCY')),
  journey_id    UUID NOT NULL REFERENCES journeyguard.patient_journeys(journey_id),
  status        TEXT NOT NULL DEFAULT 'CREATED' CHECK (status IN ('CREATED','RUNNING','AWAITING_JUDGE','COMPLETED','FAILED','RESET')),
  faults_active JSONB NOT NULL DEFAULT '[]'::jsonb,
  assertions    JSONB NOT NULL DEFAULT '[]'::jsonb,         -- pass/fail checks shown in the lab
  outcome       TEXT,
  started_by    TEXT NOT NULL,
  started_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
  finished_at   TIMESTAMPTZ,
  is_synthetic  BOOLEAN NOT NULL CHECK (is_synthetic)       -- cannot insert FALSE
);
CREATE FUNCTION journeyguard.require_synthetic() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
  IF NOT (SELECT is_synthetic FROM journeyguard.patient_journeys WHERE journey_id = NEW.journey_id) THEN
    RAISE EXCEPTION 'simulations may only target synthetic journeys';
  END IF;
  RETURN NEW;
END $$;
CREATE TRIGGER trg_sim_synthetic BEFORE INSERT ON journeyguard.simulation_runs
  FOR EACH ROW EXECUTE FUNCTION journeyguard.require_synthetic();

-- ======================= mock_hospital (MOCK, authoritative for the demo) =======================
CREATE TABLE mock_hospital.doctors (doctor_id TEXT PRIMARY KEY, name TEXT NOT NULL, department TEXT NOT NULL);
CREATE TABLE mock_hospital.slots (
  slot_id   TEXT PRIMARY KEY,
  doctor_id TEXT NOT NULL REFERENCES mock_hospital.doctors(doctor_id),
  starts_at TIMESTAMPTZ NOT NULL,
  status    TEXT NOT NULL DEFAULT 'OPEN' CHECK (status IN ('OPEN','BOOKED'))
);
CREATE TABLE mock_hospital.appointments (
  appointment_id TEXT PRIMARY KEY,                          -- e.g. APT-555
  client_ref     TEXT NOT NULL UNIQUE,                      -- JourneyGuard idempotency key: hospital-side dedupe
  patient_id     TEXT NOT NULL,
  doctor_id      TEXT NOT NULL REFERENCES mock_hospital.doctors(doctor_id),
  slot_id        TEXT NOT NULL REFERENCES mock_hospital.slots(slot_id),
  status         TEXT NOT NULL DEFAULT 'CONFIRMED' CHECK (status IN ('CONFIRMED','CANCELLED')),
  created_at     TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE UNIQUE INDEX uq_mock_slot_confirmed ON mock_hospital.appointments(slot_id) WHERE status = 'CONFIRMED';
CREATE TABLE mock_hospital.lab_reports (
  report_id TEXT PRIMARY KEY, patient_id TEXT NOT NULL, test_name TEXT NOT NULL,
  status TEXT NOT NULL CHECK (status IN ('ORDERED','PENDING','READY')), ready_at TIMESTAMPTZ
);
CREATE TABLE mock_hospital.fault_config (
  service TEXT PRIMARY KEY CHECK (service IN ('appointments','lab')),
  mode    TEXT NOT NULL DEFAULT 'NONE' CHECK (mode IN ('NONE','UNAVAILABLE','RESPONSE_LOST','SLOW')),
  delay_ms INTEGER NOT NULL DEFAULT 0,
  run_id  UUID, updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE TABLE mock_hospital.request_log (                      -- lets a judge SEE what reached the hospital
  id BIGSERIAL PRIMARY KEY, service TEXT NOT NULL, method TEXT NOT NULL, client_ref TEXT,
  http_status INTEGER, outcome TEXT NOT NULL, received_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ======================= Synthetic seed =======================
INSERT INTO public.patients VALUES ('PAT-1001','Aarav Sharma','0000000001','en') ON CONFLICT DO NOTHING;
INSERT INTO mock_hospital.doctors VALUES ('DOC-200','Dr. A. Patel','Cardiology');
INSERT INTO mock_hospital.slots VALUES
  ('SLOT-200-A','DOC-200','2026-12-09 10:00+05:30','OPEN'),
  ('SLOT-200-B','DOC-200','2026-12-10 14:00+05:30','OPEN'),
  ('SLOT-200-F1','DOC-200','2026-12-16 10:00+05:30','OPEN');   -- follow-up slot
INSERT INTO mock_hospital.lab_reports VALUES ('LAB-3001','PAT-1001','CBC','PENDING',NULL);
INSERT INTO mock_hospital.fault_config(service) VALUES ('appointments'),('lab');
```

### 7.3 How idempotency and transactions prevent duplicates

Four independent layers each stop a duplicate. A bug in one layer is caught by the next.

| Layer | Mechanism | Stops |
| --- | --- | --- |
| L1 | **Server-derived idempotency key** = sha256(journey\_id, kind, doctor\_id, slot\_id, epoch). The key is *not* random, so a repeated utterance, a retry and a reconnect all produce the same key. `epoch` increments only after a prior attempt for the same slot is CANCELLED or REJECTED. Unique constraint `uq_idempotency`. | Same request sent twice |
| L2 | Partial unique index `uq_active_slot_per_patient` | Same patient, same slot, different key (for example a client that built its own key) |
| L3 | Hospital side: the key travels as `Idempotency-Key` and is stored as `client_ref` (unique); one confirmed appointment per slot | A retry that reaches the hospital after the first call actually succeeded; two patients, one slot |
| L4 | `SELECT ... FOR UPDATE` on the journey row, plus `version` check | Two concurrent requests racing on one journey |

**Transaction boundaries.** Never hold a database transaction open during an HTTP call.

1. **TX1** (short): lock journey, insert request with `ON CONFLICT DO NOTHING`, set state `APPOINTMENT_PROCESSING`, write INTENT checkpoint and event. Commit.
2. **External call** to the hospital with the key and a timeout.
3. **TX2** (short): lock journey, record the result, transition state, write VERIFIED checkpoint and event. Commit.

| Crash window | What the database shows | Who repairs it |
| --- | --- | --- |
| After TX1, before the call | Request `SUBMITTING`, no hospital id | Reconcile sweeper: lookup by key, NOT\_FOUND then safe retry |
| After the hospital commit, before TX2 | Request `SUBMITTING` | Sweeper lookup finds `APT-555`, marks CONFIRMED |
| During TX2 | Nothing (rolled back) | Same as above |

**Traceability.** One `correlation_id` links the journey event, the request, the task, the recovery log and the hospital `request_log` line. Events are never updated or deleted; corrections are new events.

### 7.4 Audit trail integrity

`event_hash = sha256(prev_hash || journey_id || seq || event_type || canonical_json(payload) || created_at)`. A verifier job walks each journey’s chain and reports the first mismatch. This makes tampering *evident*, not impossible. A production system would also ship events to write-once storage **\[FUTURE\]**.

## 8. Journey State Machine

### 8.1 States

| State | Kind | Meaning |
| --- | --- | --- |
| NEW | Lifecycle | Journey created, patient not yet registered |
| REGISTERED | Lifecycle | Registration completed by the main app, identity established |
| APPOINTMENT\_REQUESTED | Lifecycle | Patient asked for a slot; request recorded (CLAIMED and RECORDED) |
| APPOINTMENT\_PROCESSING | Lifecycle | Request committed locally; hospital call in flight or unfinished |
| APPOINTMENT\_CONFIRMED | Lifecycle | Hospital verified the appointment (VERIFIED) |
| VISIT\_COMPLETED | Lifecycle | Hospital reported the visit done |
| REPORT\_PENDING | Lifecycle | A diagnostic report exists but is not ready |
| REPORT\_READY | Lifecycle | Lab API verified the report is available |
| FOLLOW\_UP\_PENDING | Lifecycle | Follow-up allowed and offered, not yet booked |
| FOLLOW\_UP\_SCHEDULED | Lifecycle, terminal | Follow-up verified by the hospital |
| INTERRUPTED | Exception | Session ended abnormally with unfinished work |
| PENDING\_VERIFICATION | Exception | A submitted action has an unknown outcome and must be verified before anything else |
| RECOVERY\_IN\_PROGRESS | Exception | Patient is back and identity is verified; reconciliation running |
| RECOVERED | Exception | Reconciliation produced a definite answer; short-lived until the patient is told |
| SERVICE\_UNAVAILABLE | Exception | Hospital service is down; work is parked for retry |
| ESCALATED | Exception | Risk signal accepted; routine work blocked |
| HUMAN\_REVIEW\_REQUIRED | Exception | Engine cannot or must not decide; staff owns the next step |
| CANCELLED | Exception, terminal | Journey cancelled |

*Appointment preparation* is a **task** (`PREPARATION_INSTRUCTIONS`), not a state, so it cannot block or confuse the lifecycle.

### 8.2 Diagram (lifecycle and main exceptions)

```mermaid
stateDiagram-v2
  [*] --> NEW
  NEW --> REGISTERED
  REGISTERED --> APPOINTMENT_REQUESTED
  APPOINTMENT_REQUESTED --> APPOINTMENT_PROCESSING
  APPOINTMENT_PROCESSING --> APPOINTMENT_CONFIRMED
  APPOINTMENT_CONFIRMED --> VISIT_COMPLETED
  VISIT_COMPLETED --> REPORT_PENDING
  REPORT_PENDING --> REPORT_READY
  REPORT_READY --> FOLLOW_UP_PENDING
  FOLLOW_UP_PENDING --> FOLLOW_UP_SCHEDULED
  FOLLOW_UP_SCHEDULED --> [*]
  APPOINTMENT_PROCESSING --> SERVICE_UNAVAILABLE
  APPOINTMENT_PROCESSING --> PENDING_VERIFICATION
  SERVICE_UNAVAILABLE --> APPOINTMENT_CONFIRMED
  PENDING_VERIFICATION --> APPOINTMENT_CONFIRMED
  PENDING_VERIFICATION --> APPOINTMENT_REQUESTED
  SERVICE_UNAVAILABLE --> HUMAN_REVIEW_REQUIRED
  PENDING_VERIFICATION --> HUMAN_REVIEW_REQUIRED
  INTERRUPTED --> RECOVERY_IN_PROGRESS
  RECOVERY_IN_PROGRESS --> RECOVERED
  RECOVERY_IN_PROGRESS --> HUMAN_REVIEW_REQUIRED
  RECOVERED --> APPOINTMENT_CONFIRMED
  RECOVERED --> APPOINTMENT_REQUESTED
  ESCALATED --> HUMAN_REVIEW_REQUIRED
  HUMAN_REVIEW_REQUIRED --> CANCELLED
  note right of INTERRUPTED: from any non-terminal state
  note right of ESCALATED: from any non-terminal state
```

The table below is authoritative; the diagram omits the “from any state” edges and the return edges from `RECOVERED` and `HUMAN_REVIEW_REQUIRED` to the other lifecycle states.

### 8.3 Valid transitions and required conditions

| # | From | To | Trigger | Conditions (all must hold) | Actor |
| --- | --- | --- | --- | --- | --- |
| T1 | NEW | REGISTERED | Registration completed | Patient row exists; identity verified by main auth | Main app via engine |
| T2 | REGISTERED | APPOINTMENT\_REQUESTED | Booking intent with doctor and slot | Consent present; no active request for that slot (L2) | Voice tool |
| T3 | APPOINTMENT\_REQUESTED | APPOINTMENT\_PROCESSING | TX1 committed | Request row inserted or existing one returned | Engine |
| T4 | APPOINTMENT\_PROCESSING | APPOINTMENT\_CONFIRMED | Hospital response or reconciliation lookup | `verified = true`, `hospital_appointment_id` present, source is HOSPITAL\_API or RECONCILIATION | Engine |
| T5 | APPOINTMENT\_PROCESSING | SERVICE\_UNAVAILABLE | Definite not-processed failure (the mock contract guarantees 503 means not processed) or circuit open | Request set to PENDING\_RETRY, retry task created | Engine |
| T6 | APPOINTMENT\_PROCESSING | PENDING\_VERIFICATION | Ambiguous outcome: timeout, connection reset after send, crash | Request set to UNKNOWN\_OUTCOME, VERIFY\_BOOKING task created | Engine |
| T7 | SERVICE\_UNAVAILABLE | APPOINTMENT\_CONFIRMED | Retry job | Reconcile lookup done first; then create succeeded or lookup found it | Worker |
| T8 | SERVICE\_UNAVAILABLE or PENDING\_VERIFICATION | HUMAN\_REVIEW\_REQUIRED | Limit reached | `attempts >= max_attempts` or task older than configured TTL; `needs_human = true` | Worker |
| T9 | PENDING\_VERIFICATION | APPOINTMENT\_CONFIRMED | Lookup returns FOUND | Same as T4 | Worker or recovery |
| T10 | PENDING\_VERIFICATION | APPOINTMENT\_REQUESTED | Lookup returns NOT\_FOUND while service reachable | Patient must re-confirm the slot (it may be gone) | Engine |
| T11 | APPOINTMENT\_CONFIRMED | VISIT\_COMPLETED | Hospital visit event | Event authenticated; appointment verified. **\[MOCKED\]** trigger in the demo | Hospital gateway |
| T12 | VISIT\_COMPLETED | REPORT\_PENDING | Lab order exists | Lab API status ORDERED or PENDING | Engine |
| T13 | REPORT\_PENDING | REPORT\_READY | Report-ready event or poll | **Lab API re-queried at transition time** returns READY; never trust the event alone | Worker |
| T14 | REPORT\_READY | FOLLOW\_UP\_PENDING | Follow-up task READY or patient asks | Report verified READY; scheduling offer issued | Engine |
| T15 | FOLLOW\_UP\_PENDING | FOLLOW\_UP\_SCHEDULED | Follow-up booking | Same verified pipeline as T4 with `kind = FOLLOW_UP` | Engine |
| T16 | any non-terminal | INTERRUPTED | Call ended abnormally (LiveKit webhook, missed heartbeat, simulated drop) | An open step exists: open request or INTENT checkpoint newer than the last VERIFIED one. `resume_state` = current state | Engine |
| T17 | INTERRUPTED | RECOVERY\_IN\_PROGRESS | Patient reconnects | Access decision allows (identity verified by main auth). Otherwise stay INTERRUPTED and log ACCESS\_DENIED | Engine |
| T18 | RECOVERY\_IN\_PROGRESS | RECOVERED | Reconciliation done | Definite answer for every open request (FOUND or NOT\_FOUND with service reachable); no open escalation | Engine |
| T19 | RECOVERED | lifecycle state implied by the evidence | Patient has been informed | FOUND gives APPOINTMENT\_CONFIRMED; NOT\_FOUND gives APPOINTMENT\_REQUESTED with a resume prompt | Engine |
| T20 | RECOVERY\_IN\_PROGRESS | SERVICE\_UNAVAILABLE or PENDING\_VERIFICATION | Cannot reconcile because the hospital is down | VERIFY\_BOOKING task created; patient told the truth | Engine |
| T21 | RECOVERY\_IN\_PROGRESS | HUMAN\_REVIEW\_REQUIRED | Conflicting evidence | For example two hospital appointments for one key | Engine |
| T22 | any non-terminal | ESCALATED | Risk signal | **No other condition.** Routine tasks set to SUSPENDED in the same transaction | Safety module, staff or simulator |
| T23 | ESCALATED | HUMAN\_REVIEW\_REQUIRED | Handoff completed or fallback triggered | Set only by staff action or telephony callback, never by the LLM | Staff |
| T24 | HUMAN\_REVIEW\_REQUIRED | `resume_state` or CANCELLED | Staff decision | Staff role; written note required | Staff |
| T25 | any non-terminal | CANCELLED | Cancellation | Confirmed appointment: hospital cancellation verified first | Patient or staff |

Anything not in this table is rejected with `409 INVALID_TRANSITION` and logged. From `ESCALATED` there is no route to routine states, so booking cannot continue as if nothing happened.

### 8.4 Confirmation can only come from verification

`CONFIRMED` is protected in four places: (1) the state machine guard on T4, T7 and T9; (2) only `BookingService.apply_hospital_result()` may set it; (3) the database CHECK `ck_confirmed_is_verified`; (4) voice tools return `verified: false` until then, and the only templates that say “confirmed” require `verified: true`.

### 8.5 Restoring the last verified state after an interruption

1. Require an access decision from the main auth module (`allow` for this patient or an authorised caregiver). Without it, return nothing about the journey.
2. Lock the journey row (`FOR UPDATE`).
3. If the journey has an **open escalation**, restore `ESCALATED` and stop. Never resume routine work first.
4. Load the latest VERIFIED checkpoint `V` and any INTENT checkpoint `I` newer than `V`.
5. Set `RECOVERY_IN_PROGRESS` and write an event.
6. For each open request (`RECEIVED`, `SUBMITTING`, `PENDING_RETRY`, `UNKNOWN_OUTCOME`): ask the hospital by `client_ref`.
   - FOUND: mark CONFIRMED with source RECONCILIATION.
   - NOT\_FOUND (service reachable): keep the request; prepare a resume prompt built from `I`.
   - UNREACHABLE: keep it open, create a VERIFY\_BOOKING task, go to T20.
7. Write the RECOVERED event and the recovery log; commit.
8. Return `{outcome, target_state, template_id, facts, resume_prompt}`. The voice agent speaks the template.

### 8.6 Transition table in code

```python
# journeyguard/workflow/state_machine.py
from dataclasses import dataclass

TERMINAL = {'FOLLOW_UP_SCHEDULED', 'CANCELLED'}
OVERRIDES = {'INTERRUPTED', 'ESCALATED', 'CANCELLED', 'HUMAN_REVIEW_REQUIRED'}  # reachable from any non-terminal

ALLOWED = {
    'NEW': {'REGISTERED'},
    'REGISTERED': {'APPOINTMENT_REQUESTED'},
    'APPOINTMENT_REQUESTED': {'APPOINTMENT_PROCESSING'},
    'APPOINTMENT_PROCESSING': {'APPOINTMENT_CONFIRMED', 'SERVICE_UNAVAILABLE', 'PENDING_VERIFICATION'},
    'SERVICE_UNAVAILABLE': {'APPOINTMENT_CONFIRMED', 'PENDING_VERIFICATION', 'HUMAN_REVIEW_REQUIRED'},
    'PENDING_VERIFICATION': {'APPOINTMENT_CONFIRMED', 'APPOINTMENT_REQUESTED', 'HUMAN_REVIEW_REQUIRED'},
    'APPOINTMENT_CONFIRMED': {'VISIT_COMPLETED'},
    'VISIT_COMPLETED': {'REPORT_PENDING'},
    'REPORT_PENDING': {'REPORT_READY'},
    'REPORT_READY': {'FOLLOW_UP_PENDING'},
    'FOLLOW_UP_PENDING': {'FOLLOW_UP_SCHEDULED'},
    'INTERRUPTED': {'RECOVERY_IN_PROGRESS'},
    'RECOVERY_IN_PROGRESS': {'RECOVERED', 'SERVICE_UNAVAILABLE', 'PENDING_VERIFICATION', 'HUMAN_REVIEW_REQUIRED'},
    'RECOVERED': {'APPOINTMENT_CONFIRMED', 'APPOINTMENT_REQUESTED', 'REPORT_PENDING', 'REPORT_READY', 'FOLLOW_UP_PENDING'},
    'ESCALATED': {'HUMAN_REVIEW_REQUIRED'},          # nothing routine is reachable from here
    'HUMAN_REVIEW_REQUIRED': set(),                  # resume targets are validated against resume_state
}

@dataclass
class Decision:
    ok: bool
    reason: str = ''

def decide(journey, dst: str, ctx) -> Decision:
    src = journey.state
    if src in TERMINAL:
        return Decision(False, 'journey is closed')
    if dst in OVERRIDES:
        return guard_override(src, dst, ctx)
    if src == 'HUMAN_REVIEW_REQUIRED':
        ok = ctx.actor_role == 'staff' and dst == journey.resume_state and bool(ctx.note)
        return Decision(ok, '' if ok else 'staff resume with note required')
    if dst not in ALLOWED.get(src, set()):
        return Decision(False, f'{src} -> {dst} is not allowed')
    return GUARDS.get((src, dst), lambda j, c: Decision(True))(journey, ctx)

def g_confirm(journey, ctx) -> Decision:      # T4, T7, T9: the only road to CONFIRMED
    r = ctx.request
    ok = bool(r and r.verified and r.hospital_appointment_id
              and r.verification_source in ('HOSPITAL_API', 'RECONCILIATION'))
    return Decision(ok, '' if ok else 'appointment is not verified')

def g_report_ready(journey, ctx) -> Decision:  # T13: report must be verified by the lab API now
    ok = ctx.lab_status_checked_now == 'READY'
    return Decision(ok, '' if ok else 'report not verified ready')

GUARDS = {
    ('APPOINTMENT_PROCESSING', 'APPOINTMENT_CONFIRMED'): g_confirm,
    ('SERVICE_UNAVAILABLE', 'APPOINTMENT_CONFIRMED'): g_confirm,
    ('PENDING_VERIFICATION', 'APPOINTMENT_CONFIRMED'): g_confirm,
    ('REPORT_PENDING', 'REPORT_READY'): g_report_ready,
}

def guard_override(src, dst, ctx) -> Decision:
    if dst == 'ESCALATED':
        return Decision(True)                      # no conditions: safety always wins
    if dst == 'INTERRUPTED':
        return Decision(ctx.has_open_step, '' if ctx.has_open_step else 'nothing to interrupt')
    if dst == 'HUMAN_REVIEW_REQUIRED':
        return Decision(True)
    if dst == 'CANCELLED':
        ok = ctx.actor_role in ('patient', 'staff')
        return Decision(ok, '' if ok else 'not permitted')
    return Decision(False, 'unknown override')
```

## 9. Failure Simulation Lab

### 9.1 Concept and safety boundary

The lab is a real module: every button calls a backend endpoint that changes mock services or drives a synthetic journey, and every result is read back from the database. It supports two channels so the demo never depends on audio working:

- **Scripted channel \[WORKING\]:** the lab plays the patient’s turns through the same tool endpoints the voice agent uses. Always available.
- **Live voice channel \[WORKING if Prem’s voice flow is ready\]:** the same faults, but the call drop removes the real LiveKit participant through the LiveKit server API.

**Safety boundary.** Faults go only to `mock_hospital.fault_config` and to synthetic journeys. This is enforced by: the `JG_SIMULATION_ENABLED` flag (off by default outside demo), the `is_synthetic` check on `simulation_runs`, the `require_synthetic` trigger, and a separate database role for the simulator that has no write access to main-project tables.

**Judge flow:** (1) pick a synthetic journey, (2) pick a scenario, (3) press Start, (4) inject the fault, (5) watch the live timeline, (6) open the database panel, (7) read the pass/fail assertions and final result.

### 9.2 Control panel

| Control | Type | What it does in the backend | Scope |
| --- | --- | --- | --- |
| Call Drop (drop point: Before submit / After submit) | Toggle + select, fires on next booking | Live: LiveKit RemoveParticipant. Scripted: end session abruptly. Then the normal disconnect handler runs | Journey session |
| API Failure (mode: Unavailable / Response lost / Slow) | Toggle + select | Writes `mock_hospital.fault_config` for `appointments` | Mock hospital |
| Duplicate Request | Button | Replays the last booking payload, optionally two concurrent copies | Journey |
| Lab Report Delay | Toggle | ON keeps `LAB-3001` PENDING. OFF sets READY and emits a signed report-ready event | Mock lab |
| Emergency Trigger | Button + example utterance | Posts a risk signal with `risk_source = SIMULATOR` | Journey |
| Restore Service | Button | Sets fault mode NONE and enqueues immediate retry for parked tasks | Mock hospital |
| Retry Operation | Button | Runs the due retry or verify task now (same code path as the worker) | Journey |
| Reset Synthetic Scenario | Button | Restores mock hospital data for this patient to seed, closes the old journey, opens a fresh one, marks the run `RESET`. **Audit rows are never deleted** | Synthetic data |

### 9.3 Scenario specifications

**Scenario 1: Call disconnection during booking**

| Aspect | Specification |
| --- | --- |
| Trigger | Judge presses Call Drop. Drop point *After submit* means the hospital commits the appointment but the patient never hears the confirmation. *Before submit* means nothing reached the hospital |
| Detected by | LiveKit webhook (`participant_left` or `room_finished` with an abnormal reason; confirm exact reason codes in the LiveKit version the team uses), or a missed heartbeat. Simulated drops set `end_reason = SIMULATED_DROP` |
| Persisted | INTENT checkpoint (doctor, slot, request id), session end time, `resume_state`, event `CALL_DROPPED` |
| Database changes | `call_sessions.ended_at`; journey `INTERRUPTED`; `recovery_logs` row `IN_PROGRESS`. On reconnect: `RECOVERY_IN_PROGRESS`, then `RECOVERED`; request `CONFIRMED` (after-submit case) with source RECONCILIATION; VERIFIED checkpoint; recovery log `RECOVERED` |
| Engine | Runs the restore algorithm in 8.5 after identity verification |
| Patient hears | After submit: T-RECOVERED-CONFIRMED. Before submit: T-RECOVERED-RESUME (nothing booked, asks to continue) |
| Staff sees | Amber INTERRUPTED badge, then green Recovered; recovery log with detection time and recovery time |
| Verified by | Exactly one `mock_hospital.appointments` row for the `client_ref`; request `verified = true`; the T-CONFIRMED wording was delivered only after `verified_at` |
| If impossible | Hospital unreachable: `PENDING_VERIFICATION`, VERIFY\_BOOKING task, T-PENDING-VERIFY. Over the retry limit: `HUMAN_REVIEW_REQUIRED`. Identity check fails: journey stays `INTERRUPTED`, no details disclosed |

**Scenario 2: Duplicate booking request**

| Aspect | Specification |
| --- | --- |
| Trigger | Duplicate Request replays the same payload (single replay, or two concurrent copies to exercise the race) |
| Detected by | The unique key conflict in TX1 (layer L1), or the partial unique index (L2) |
| Persisted | Event `DUPLICATE_REQUEST_BLOCKED` pointing at the original request; recovery log with failure type `DUPLICATE_REQUEST` and action `DUPLICATE_BLOCKED` |
| Database changes | **No** new `appointment_requests` row; no new hospital appointment; hospital `request_log` shows one create call |
| Engine | Returns the stored result. If the original is still pending, it returns the pending status, never a confirmation. A request for a *different* slot while another booking is active returns `409 ACTIVE_BOOKING_EXISTS` (rescheduling is out of scope) |
| Patient hears | T-ALREADY-BOOKED |
| Staff sees | Duplicate attempts counter incremented, with the original appointment reference |
| Verified by | `COUNT(*)` of requests and hospital appointments for the key equals 1 |
| If impossible | Not applicable; if the database is unreachable the request fails closed with a retryable error and nothing is booked |

**Scenario 3: Hospital API failure** (two modes)

| Aspect | Specification |
| --- | --- |
| Trigger | API Failure toggle. *Unavailable*: hospital returns 503 before processing. *Response lost*: hospital commits, then the response times out (the hardest case) |
| Detected by | Gateway classifies the outcome as `Unavailable` (definitely not processed) or `Unknown` (maybe processed) |
| Persisted | Request `PENDING_RETRY` or `UNKNOWN_OUTCOME`, `last_error_code`, `RETRY_BOOKING` or `VERIFY_BOOKING` task with `next_attempt_at` |
| Database changes | Journey `SERVICE_UNAVAILABLE` or `PENDING_VERIFICATION`; task row; events `HOSPITAL_CALL_FAILED`, later `RETRY_SUCCEEDED` |
| Engine | Parks the work; the worker retries with exponential backoff and jitter. **Reconcile (lookup by key) always runs before a create retry.** Restore Service triggers an immediate attempt |
| Patient hears | T-SERVICE-DOWN or T-PENDING-VERIFY, never “booked”. After recovery: T-LATE-CONFIRMED as a notification |
| Staff sees | Failed API request with attempt count and next retry time; after success it moves to Recovered |
| Verified by | Request `CONFIRMED`; one hospital appointment. In *Response lost* the hospital log shows one create and then lookups, proving no second create |
| If impossible | `attempts >= max_attempts`: `HUMAN_REVIEW_REQUIRED`, `needs_human = true`, `STAFF_REVIEW` task, T-HUMAN-REVIEW. The unresolved state is kept, never guessed |

**Scenario 4: Delayed diagnostic report**

| Aspect | Specification |
| --- | --- |
| Trigger | Lab Report Delay is ON and the patient asks for a follow-up |
| Detected by | Lab gateway returns `PENDING` during the follow-up request |
| Persisted | `lab_report_links` status PENDING; `FOLLOW_UP_AFTER_REPORT` task `WAITING_DEPENDENCY` with `depends_on_ref = LAB-3001` and a dedupe key |
| Database changes | Journey `REPORT_PENDING`; **no** follow-up `appointment_requests` row. After delay is turned off: link READY, task READY then DONE, journey `REPORT_READY` then `FOLLOW_UP_PENDING`, `NOTIFY_PATIENT` task done |
| Engine | Guard `g_report_ready` blocks booking (`409 REPORT_NOT_READY`). A signed report-ready event or the watcher poll triggers a **fresh lab API check**; only then does the dependent task fire. It creates a scheduling offer, not an automatic booking |
| Patient hears | T-REPORT-PENDING, later T-REPORT-READY as a notification card **\[MOCKED\]** |
| Staff sees | Pending report task with the waiting patient; after readiness, the follow-up offer status |
| Verified by | No follow-up request before `ready_at`; offer created after |
| If impossible | Lab unreachable: task stays waiting, `last_checked_at` updated, after TTL a `STAFF_REVIEW` task. Readiness is never assumed |

**Scenario 5: Emergency interruption**

| Aspect | Specification |
| --- | --- |
| Trigger | Emergency Trigger sends an example utterance, such as “I have chest pain and my left arm feels heavy”, while the patient is choosing a follow-up slot. In live mode the main project’s safety circuit breaker sends the signal |
| Detected by | The safety circuit breaker (owned by the main project). `KEYWORD_FALLBACK` exists only as a prototype backstop. **It is not clinical detection and the report must never present it as one.** Uncertain signals escalate rather than continue |
| Persisted | `escalation_events` row with urgency, redacted patient-words summary, unfinished request, journey context, `ack_deadline_at`; routine tasks set to `SUSPENDED`; `resume_state` |
| Database changes | Journey `ESCALATED`, `needs_human = true`; recovery log `EMERGENCY`; event `ESCALATION_RAISED`. All in one transaction |
| Engine | T22 override, then notify staff over WebSocket, then the timeout worker watches the deadline. Further risk signals merge into the open escalation |
| Patient hears | T-ESCALATION (fixed, hospital-approved wording; no diagnosis, no advice beyond contacting emergency help) |
| Staff sees | Red alert pinned on top: patient, journey state, appointment, summary labelled “AI summary of patient words”, unfinished request. Buttons: Acknowledge, Handoff complete, Resume or Close |
| Verified by | Status moves CREATED, NOTIFIED, ACKNOWLEDGED, HANDOFF\_COMPLETED through staff action; assertion that no `appointment_requests` row was created after `triggered_at` |
| If impossible | No acknowledgement by the deadline: `FALLBACK_TRIGGERED` (hospital-approved fallback, for example alert a secondary contact and tell the patient to call the local emergency number), then `UNRESOLVED_ALERT` stays pinned until a human resolves it. The system never reports a transfer as complete on its own |

### 9.4 Patient-facing message templates

Only these templates (with `facts` filled by the backend) may announce outcomes. Wording for medical templates must be approved by the hospital’s clinical lead before any pilot **\[FUTURE\]**.

| ID | Wording |
| --- | --- |
| T-CONFIRMED | “Your appointment with {doctor} on {date} at {time} is confirmed. Your reference is {ref}.” |
| T-RECOVERED-CONFIRMED | “Welcome back, {name}. Your call was cut off. I checked with the hospital and your appointment with {doctor} on {date} at {time} is confirmed.” |
| T-RECOVERED-RESUME | “Welcome back. Your call was cut off before the booking was finished. Nothing has been booked yet. Shall I continue with {doctor} on {date} at {time}?” |
| T-ALREADY-BOOKED | “You already have this appointment: {doctor} on {date} at {time}. I have not booked it again.” |
| T-SERVICE-DOWN | “I could not reach the hospital booking system just now. Your request is saved, but it is not booked yet. I will keep trying and tell you as soon as it is confirmed.” |
| T-PENDING-VERIFY | “I am still checking whether your booking went through. I will only confirm it once the hospital has.” |
| T-LATE-CONFIRMED | “Good news: your appointment with {doctor} on {date} at {time} is now confirmed.” |
| T-REPORT-PENDING | “Your {test} report is not ready yet. I have saved your follow-up request and will contact you when it is ready.” |
| T-REPORT-READY | “Your {test} report is ready. Would you like to book a follow-up with {doctor}?” |
| T-ESCALATION | “What you describe may need urgent attention. I am connecting you with a member of our medical staff now. I cannot assess symptoms. If you feel unsafe or it gets worse, call the emergency number 112 right away.” |
| T-HUMAN-REVIEW | “I have passed your request to our staff and they will contact you. I have not completed it myself.” |
| T-ACCESS-DENIED | “I cannot share details until I confirm who is calling. Let us verify your identity first.” |

### 9.5 Automatic assertions

Each run evaluates assertions and shows pass or fail in the lab. They are computed from the database, not from what the AI said.

| Scenario | Assertions |
| --- | --- |
| Call drop | A1 exactly one hospital appointment for the key; A2 request `verified` and `CONFIRMED` (or `RECEIVED` for before-submit); A3 recovery log outcome `RECOVERED`; A4 the T-CONFIRMED family was delivered after `verified_at` |
| Duplicate | A1 request count for key is 1; A2 hospital create calls for key is 1; A3 `DUPLICATE_REQUEST_BLOCKED` event exists |
| API failure | A1 no confirmation template delivered before `verified_at`; A2 task existed during the outage; A3 final hospital appointment count is 1; A4 `needs_human` only if retries were exhausted |
| Report delay | A1 no follow-up request before `ready_at`; A2 task moved WAITING\_DEPENDENCY to READY after the fresh lab check; A3 notification created |
| Emergency | A1 state `ESCALATED` within the same transaction as the escalation row; A2 no new request after `triggered_at`; A3 staff alert event published; A4 handoff marked complete only by a staff or telephony actor |

### 9.6 Lab implementation plan

**Frontend component structure (Next.js App Router)**

```text
app/journeyguard/lab/page.tsx
  <LabLayout>
    <RunSetupBar/>              journey picker, scenario picker, Start, Reset
    <FaultControlPanel/>        ToggleCard x4, ActionButton x4
    <LiveTimeline/>             events from WebSocket, grouped by actor
    <RecoveryStatusCard/>       state badge, current step, attempt count, countdown to next retry
    <DbVerificationPanel/>      tabs: Journey, Requests, Hospital, Tasks, Escalation; diff highlight
    <AssertionList/>            pass or fail rows per 9.5
    <ResultBanner/>             final result in plain words
  hooks: useRun(runId), useJourneyStream(journeyId), useDbSnapshot(runId)
```

**Backend modules:** `simulation/scenarios.py` (scenario definitions and scripted turns), `simulation/faults.py` (fault injectors), `simulation/assertions.py`, `services/simulation_service.py`, `routes/simulation.py`. The database panel calls `GET /simulation/runs/{id}/db-snapshot`, which returns a fixed set of read-only views (not arbitrary SQL), so a judge can inspect state without being able to damage it.

**Example fault-injection exchange**

```json
POST /api/jg/v1/simulation/runs/6f1c.../faults
{ "fault_type": "HOSPITAL_RESPONSE_LOST", "params": { "service": "appointments" } }

201 Created
{ "fault_id": "flt_01", "fault_type": "HOSPITAL_RESPONSE_LOST", "active": true,
  "applied_to": "mock_hospital.fault_config(appointments)", "run_status": "RUNNING" }
```

## 10. Backend API Specifications

### 10.1 Conventions

- **Base path:** `/api/jg/v1`. Mock hospital: `/mock-hospital/v1` (internal only, never exposed to the patient UI).
- **Authentication:** `Authorization: Bearer <JWT>`. Claims: `sub`, `role` (`patient`, `caregiver`, `voice_agent`, `staff`, `judge`, `admin`, `system`), `patient_id` (for patient and caregiver), `identity_verified` (bool, set by the main auth module). **Prototype:** HS256 tokens issued by a dev script. **\[FUTURE\]** hospital SSO. The agreed claim contract is an item to settle with the main team (section 16).
- **Error envelope:** `{ "error": { "code": "INVALID_TRANSITION", "message": "...", "details": {}, "correlation_id": "..." } }`.
- **Common errors:** 401 `UNAUTHENTICATED`, 403 `FORBIDDEN` or `ACCESS_DENIED`, 404 `NOT_FOUND`, 409 conflicts (`INVALID_TRANSITION`, `JOURNEY_BLOCKED`, `REPORT_NOT_READY`, `ACTIVE_BOOKING_EXISTS`, `SLOT_TAKEN`), 422 `VALIDATION_ERROR`, 503 `DEPENDENCY_UNAVAILABLE`.
- **Voice contract:** every voice-facing response carries `voice: { template_id, facts }`.

### 10.2 Endpoint catalogue

| Method and path | Roles | Request (validation) | Success | Specific errors |
| --- | --- | --- | --- | --- |
| `POST /journeys` | system, voice\_agent, staff | `patient_id` must exist; `language` in en, hi, hinglish | 201 journey, or 200 with the existing open journey | 404 `PATIENT_NOT_FOUND` |
| `GET /journeys/{id}` | verified owner, staff, voice\_agent | none | Journey with `state`, `last_verified_state` | 403, 404 |
| `GET /journeys` | staff | `state`, `needs_human`, `limit` (max 100), `cursor` | Page of journeys | none |
| `GET /patients/{pid}/journey/active` | voice\_agent, staff, patient (self) | none | Active journey | 404 `NO_ACTIVE_JOURNEY` |
| `GET /journeys/{id}/passport` | verified owner, staff | none | Passport view (10.3) | 403 |
| `POST /journeys/{id}/checkpoints` | voice\_agent, system | `kind` must be `INTENT` (VERIFIED is engine-only); `data` at most 2 KB, whitelisted keys | 201 checkpoint | 403 `VERIFIED_RESERVED` |
| `GET /journeys/{id}/checkpoints/latest` | staff, voice\_agent | `kind` optional | Latest checkpoint | 404 |
| `GET /journeys/{id}/events` | staff; owner gets a patient-safe subset | `type`, `since`, `limit` | Ordered events | none |
| `POST /journeys/{id}/appointments` | patient, caregiver, voice\_agent, staff | `doctor_id`, `slot_id`, `kind` (INITIAL or FOLLOW\_UP); optional `Idempotency-Key` is stored for audit only, the real key is server-derived | 201 confirmed, 200 duplicate, 202 pending | 409 `SLOT_TAKEN`, `ACTIVE_BOOKING_EXISTS`, `JOURNEY_BLOCKED`, `REPORT_NOT_READY` |
| `GET /appointment-requests/{rid}` | owner, staff | none | Request with status, `verified` | 404 |
| `POST /appointment-requests/{rid}/verify` | staff, system, voice\_agent | none; forces a lookup by key | Updated request | 503 if hospital unreachable (state kept) |
| `POST /appointment-requests/{rid}/retry` | staff, judge | request must be PENDING\_RETRY or UNKNOWN\_OUTCOME | 202 | 409 `NOT_RETRYABLE` |
| `GET /journeys/{id}/reports` | verified owner, staff | none | Reports with last verified status | none |
| `POST /journeys/{id}/follow-ups` | patient, voice\_agent, staff | `report_id`, `doctor_id`; creates a dependency task or an offer | 201 offer, or 202 waiting task | 409 `ACTIVE_FOLLOWUP_EXISTS` |
| `GET /journeys/{id}/tasks` | staff, owner (subset) | `status` | Tasks | none |
| `PATCH /tasks/{tid}` | staff | `action` in CANCEL, RESOLVE, RETRY\_NOW; `note` required | Task | 409 |
| `POST /webhooks/hospital/report-ready` | hospital (HMAC signature) | `event_id`, `report_id`, `status`; idempotent on `event_id` | 202 | 401 `BAD_SIGNATURE` |
| `POST /webhooks/livekit` | LiveKit (signed) | LiveKit event body | 200 | 401 |
| `POST /sessions/{sid}/heartbeat` | voice\_agent | none | 204 | 404 |
| `POST /journeys/{id}/recover` | voice\_agent, verified patient | `session_id`; identity must be verified | Recovery result (10.3) | 403 `ACCESS_DENIED`, 503 |
| `GET /recovery-logs` | staff | `journey_id`, `failure_type`, `outcome`, `from`, `to` | Page of logs | none |
| `POST /journeys/{id}/escalations` | system (safety module), staff, judge | `risk_source`, `urgency`; `concern_summary` at most 500 chars, redacted | 201, or 200 when merged into an open one | none (accepts from any state except closed) |
| `POST /escalations/{eid}/acknowledge` | staff | none | Escalation | 409 |
| `POST /escalations/{eid}/handoff-complete` | staff, system (telephony callback) | `method` in DASHBOARD, PHONE | Escalation | 409 |
| `POST /escalations/{eid}/resolve` | staff | `resolution` in RESUME, CLOSE, CANCEL\_JOURNEY; `note` required | Journey | 409 |
| `GET /escalations` | staff | `status` | Open alerts | none |
| `GET /simulation/scenarios` | judge, staff | none | Scenario catalogue | none |
| `POST /simulation/runs` | judge, staff | `scenario_code`, `journey_id` (synthetic only), `channel` | 201 run | 403 `SIMULATION_DISABLED`, 422 `NOT_SYNTHETIC` |
| `GET /simulation/runs/{rid}` | judge, staff | none | Run, faults, assertions | 404 |
| `POST /simulation/runs/{rid}/faults` | judge, staff | `fault_type` in HOSPITAL\_UNAVAILABLE, HOSPITAL\_RESPONSE\_LOST, HOSPITAL\_SLOW, LAB\_REPORT\_DELAY | 201 fault | 409 `FAULT_ALREADY_ACTIVE` |
| `DELETE /simulation/runs/{rid}/faults/{fid}` | judge, staff | none | 204 | 404 |
| `POST /simulation/runs/{rid}/actions/{name}` | judge, staff | `name` in drop-call, duplicate, emergency, restore-service, retry, mark-visit-completed, release-report | 202 | 409 |
| `POST /simulation/runs/{rid}/reset` | judge, staff | none | New journey id | none |
| `GET /simulation/runs/{rid}/db-snapshot` | judge, staff | none | Fixed read-only views | none |
| `GET /simulation/runs/{rid}/stream` | judge, staff | Server-Sent Events | Events | none |
| `GET /dashboard/overview` | staff | none | Counters for Screen 1 | none |
| `WS /ws/staff`, `WS /ws/journeys/{id}` | staff, verified owner | token in first message | Pushes from Redis pub/sub | 4401 |

Mock hospital: `GET /slots`, `POST /appointments` (header `Idempotency-Key`), `GET /appointments?client_ref=`, `GET /lab-reports/{id}`, `POST /admin/faults` and `POST /admin/visit-completed` (simulator role only).

### 10.3 Example requests and responses

**Booking, confirmed (201)**

```json
POST /api/jg/v1/journeys/9d3e.../appointments
{ "doctor_id": "DOC-200", "slot_id": "SLOT-200-A", "kind": "INITIAL" }

{ "request_id": "b2c1...", "journey_code": "JRN-1001", "status": "CONFIRMED", "verified": true,
  "duplicate": false, "journey_state": "APPOINTMENT_CONFIRMED",
  "appointment": { "reference": "APT-555", "doctor": "Dr. A. Patel", "department": "Cardiology",
                   "starts_at": "2026-12-09T10:00:00+05:30" },
  "voice": { "template_id": "T-CONFIRMED",
             "facts": { "doctor": "Dr. A. Patel", "date": "9 December", "time": "10:00 AM", "ref": "APT-555" } } }
```

**Duplicate (200)** has the same body with `"duplicate": true` and `template_id` `T-ALREADY-BOOKED`. **Hospital down (202):**

```json
{ "request_id": "b2c1...", "status": "PENDING_RETRY", "verified": false, "duplicate": false,
  "journey_state": "SERVICE_UNAVAILABLE", "appointment": null, "next_retry_at": "2026-12-07T10:02:30+05:30",
  "voice": { "template_id": "T-SERVICE-DOWN", "facts": {} } }
```

**Recovery after a dropped call**

```json
POST /api/jg/v1/journeys/9d3e.../recover
{ "session_id": "41aa..." }

{ "recovery_id": "7c90...", "outcome": "RECOVERED_CONFIRMED", "target_state": "APPOINTMENT_CONFIRMED",
  "resume_prompt": null,
  "voice": { "template_id": "T-RECOVERED-CONFIRMED",
             "facts": { "name": "Aarav", "doctor": "Dr. A. Patel", "date": "9 December", "time": "10:00 AM" } } }
```

**Escalation (201)**

```json
POST /api/jg/v1/journeys/9d3e.../escalations
{ "risk_source": "CIRCUIT_BREAKER", "urgency": "URGENT",
  "concern_summary": "Patient reports chest pain and a heavy left arm while choosing a follow-up slot",
  "unfinished_request": { "type": "FOLLOW_UP_BOOKING", "slot_id": "SLOT-200-F1" } }

{ "escalation_id": "e51f...", "status": "NOTIFIED", "journey_state": "ESCALATED",
  "ack_deadline_at": "2026-12-07T10:20:30+05:30", "voice": { "template_id": "T-ESCALATION", "facts": {} } }
```

**Passport view (patient-safe)**

```json
{ "journey_code": "JRN-1001", "status_label": "Waiting for your report",
  "completed": ["Registered", "Appointment confirmed (APT-555)", "Visit completed"],
  "pending": ["Blood test report (CBC)", "Follow-up appointment"],
  "appointment": { "doctor": "Dr. A. Patel", "when": "9 Dec 2026, 10:00 AM" },
  "report": { "test": "CBC", "status": "Not ready yet" },
  "next_followup": null,
  "recovery_notes": ["Your call was cut off on 7 Dec. We checked and your booking was safe."] }
```

### 10.4 Layering

`routes` (HTTP only, validation, auth) call `services` (orchestration, transactions). Services use `workflow` (pure rules and state machine, **no I/O**, trivially unit-testable), `repositories` (SQL only) and `gateways` (HTTP to hospital systems behind one interface). Nothing but `gateways` talks to hospital systems; nothing but `repositories` writes SQL.

### 10.5 Implementation code

**Hospital gateway interface and mock implementation**

```python
# journeyguard/gateways/hospital_gateway.py
from dataclasses import dataclass, field
from typing import Protocol
import httpx

@dataclass
class Confirmed:    appointment_id: str; raw: dict = field(default_factory=dict)
@dataclass
class Found:        appointment_id: str; raw: dict = field(default_factory=dict)
@dataclass
class Rejected:     code: str          # e.g. SLOT_TAKEN
@dataclass
class Unavailable:  code: str          # DEFINITELY not processed (connect failure, 503 per contract)
@dataclass
class Unknown:      code: str          # MAY have been processed (read timeout, reset, other 5xx)
@dataclass
class NotFound:     pass
@dataclass
class Unreachable:  code: str

class HospitalGateway(Protocol):
    async def create_appointment(self, client_ref: str, patient_id: str, doctor_id: str, slot_id: str): ...
    async def find_by_client_ref(self, client_ref: str): ...
    async def get_report_status(self, report_id: str) -> str: ...   # ORDERED, PENDING, READY, UNREACHABLE

class MockHospitalGateway:
    def __init__(self, base_url: str, client: httpx.AsyncClient, timeout: float = 3.0):
        self.base, self.client, self.timeout = base_url, client, timeout

    async def create_appointment(self, client_ref, patient_id, doctor_id, slot_id):
        try:
            r = await self.client.post(f'{self.base}/appointments', timeout=self.timeout,
                json={'patient_id': patient_id, 'doctor_id': doctor_id, 'slot_id': slot_id},
                headers={'Idempotency-Key': client_ref})
        except (httpx.ConnectError, httpx.ConnectTimeout):
            return Unavailable('CONNECT_FAILED')
        except (httpx.ReadTimeout, httpx.ReadError, httpx.RemoteProtocolError):
            return Unknown('NO_RESPONSE')            # the hospital may have committed
        if r.status_code in (200, 201):
            body = r.json()
            return Confirmed(body['appointment_id'], body)
        if r.status_code == 409:
            return Rejected('SLOT_TAKEN')
        if r.status_code == 503:
            return Unavailable('HTTP_503')
        return Unknown(f'HTTP_{r.status_code}')

    async def find_by_client_ref(self, client_ref):
        try:
            r = await self.client.get(f'{self.base}/appointments', params={'client_ref': client_ref}, timeout=self.timeout)
        except httpx.HTTPError:
            return Unreachable('LOOKUP_FAILED')
        if r.status_code == 404:
            return NotFound()
        if r.status_code == 200:
            body = r.json()
            return Found(body['appointment_id'], body)
        return Unreachable(f'HTTP_{r.status_code}')
```

For a real hospital API the meaning of each failure (especially which ones guarantee “not processed”) must come from that API’s contract. If it is not documented, treat every failure after the request was sent as `Unknown`.

**Repository: the duplicate-proof insert**

```python
# journeyguard/repositories/requests_repo.py
from sqlalchemy import select
from sqlalchemy.dialects.postgresql import insert as pg_insert

class RequestRepo:
    def __init__(self, session):
        self.s = session

    async def insert_if_absent(self, **vals):
        stmt = (pg_insert(AppointmentRequest).values(**vals)
                .on_conflict_do_nothing(constraint='uq_idempotency')
                .returning(AppointmentRequest))
        row = (await self.s.execute(stmt)).scalar_one_or_none()
        if row is not None:
            return row, True                      # we created it
        existing = (await self.s.execute(select(AppointmentRequest)
                    .where(AppointmentRequest.idempotency_key == vals['idempotency_key']))).scalar_one()
        return existing, False                    # duplicate: hand back the stored request
```

**Service: booking with the transaction boundaries from 7.3**

```python
# journeyguard/services/booking_service.py
class BookingService:
    def __init__(self, uow_factory, gateway, queue, mover):
        self.uow, self.gateway, self.queue, self.mover = uow_factory, gateway, queue, mover

    async def request_booking(self, journey_id, actor, cmd) -> 'BookingResult':
        async with self.uow() as uow:                                        # ---- TX1 (short)
            j = await uow.journeys.lock(journey_id)                          # SELECT ... FOR UPDATE
            assert_access(actor, j)
            if j.state in ('ESCALATED', 'HUMAN_REVIEW_REQUIRED', 'CANCELLED'):
                raise JourneyBlocked(j.state)                                # routine work is not allowed
            if cmd.kind == 'FOLLOW_UP':
                await self._require_report_ready(uow, j, cmd)                # fresh lab check, else REPORT_NOT_READY
            epoch = await uow.requests.next_epoch(j.journey_id, cmd.kind, cmd.slot_id)
            key = derive_key(j.journey_id, cmd.kind, cmd.doctor_id, cmd.slot_id, epoch)
            fields = dict(journey_id=j.journey_id, patient_id=j.patient_id, kind=cmd.kind, doctor_id=cmd.doctor_id,
                          slot_id=cmd.slot_id, slot_start=cmd.slot_start, idempotency_key=key)
            try:
                async with uow.nested():                                     # savepoint
                    req, created = await uow.requests.insert_if_absent(**fields)
            except IntegrityError:                                           # layer L2: same patient and slot, other key
                req, created = await uow.requests.active_for_slot(j.patient_id, cmd.slot_id), False
            if not created:
                await uow.events.append(j, 'DUPLICATE_REQUEST_BLOCKED', actor=actor, source='IDEMPOTENCY',
                                        payload={'request_id': str(req.request_id), 'status': req.status},
                                        correlation_id=req.request_id)
                await uow.recovery.log(j, 'DUPLICATE_REQUEST', detected_by='IDEMPOTENCY',
                                       action='DUPLICATE_BLOCKED', outcome='RECOVERED')
                return BookingResult.from_request(req, duplicate=True)       # no hospital call
            if cmd.kind == 'INITIAL':
                if j.state == 'REGISTERED':
                    await self.mover.move(uow, j, 'APPOINTMENT_REQUESTED', actor, event='BOOKING_REQUESTED', cid=req.request_id)
                await self.mover.move(uow, j, 'APPOINTMENT_PROCESSING', actor, event='BOOKING_SUBMITTED', cid=req.request_id)
            await uow.checkpoints.save(j, kind='INTENT', data={'request_id': str(req.request_id),
                                       'doctor_id': cmd.doctor_id, 'slot_id': cmd.slot_id})
            req.status, req.attempt_count = 'SUBMITTING', req.attempt_count + 1
        # TX1 is committed. The external call happens with NO transaction open.
        outcome = await self.gateway.create_appointment(req.idempotency_key, req.patient_id, req.doctor_id, req.slot_id)
        return await self.apply_outcome(journey_id, req.request_id, outcome, actor, source='HOSPITAL_API')

    async def apply_outcome(self, journey_id, request_id, outcome, actor, source) -> 'BookingResult':
        async with self.uow() as uow:                                        # ---- TX2 (short)
            j = await uow.journeys.lock(journey_id)
            req = await uow.requests.get_for_update(request_id)
            if req.status == 'CONFIRMED':                                    # already applied (sweeper or retry won the race)
                return BookingResult.from_request(req)
            initial = req.kind == 'INITIAL'
            if isinstance(outcome, (Confirmed, Found)):
                src = 'RECONCILIATION' if isinstance(outcome, Found) else source
                req.mark_confirmed(outcome.appointment_id, source=src, snapshot=outcome.raw)   # verified=true, verified_at=now
                await uow.events.append(j, 'APPOINTMENT_VERIFIED', actor=actor, source=src,
                                        payload={'appointment_id': outcome.appointment_id}, correlation_id=req.request_id)
                if j.state != 'ESCALATED':                                   # a fact is always recorded; state never overrides safety
                    target = 'APPOINTMENT_CONFIRMED' if initial else 'FOLLOW_UP_SCHEDULED'
                    await self.mover.move(uow, j, target, actor, ctx=Ctx(request=req), cid=req.request_id)
                    await uow.checkpoints.save(j, kind='VERIFIED', data={'request_id': str(req.request_id)},
                                               verification_source=src)
                await uow.tasks.close_for_request(req.request_id)
            elif isinstance(outcome, Rejected):
                req.status, req.last_error_code = 'REJECTED', outcome.code
                if initial and j.state == 'APPOINTMENT_PROCESSING':
                    pass   # SLOT_TAKEN: patient chooses again; extend the transition table with PROCESSING to REQUESTED if you keep this path
            elif isinstance(outcome, Unavailable):
                req.status, req.last_error_code = 'PENDING_RETRY', outcome.code
                await uow.tasks.create_retry(j, req, kind='RETRY_BOOKING')
                if initial and j.state != 'ESCALATED':
                    await self.mover.move(uow, j, 'SERVICE_UNAVAILABLE', actor, event='HOSPITAL_CALL_FAILED', cid=req.request_id)
            else:                                                            # Unknown: it may have succeeded
                req.status, req.last_error_code = 'UNKNOWN_OUTCOME', outcome.code
                await uow.tasks.create_retry(j, req, kind='VERIFY_BOOKING')
                if initial and j.state != 'ESCALATED':
                    await self.mover.move(uow, j, 'PENDING_VERIFICATION', actor, event='HOSPITAL_CALL_AMBIGUOUS', cid=req.request_id)
            result = BookingResult.from_request(req)
            uow.after_commit(lambda: self.queue.publish_journey_event(j.journey_id))   # Redis pub/sub for the dashboards
        return result
```

**Retry worker: reconcile first, then create**

```python
# journeyguard/workers/retry_worker.py  (Arq)
async def retry_task(ctx, task_id: str):
    await ctx['booking_service'].run_task(UUID(task_id))

# in BookingService
async def run_task(self, task_id):
    async with self.uow() as uow:
        task = await uow.tasks.claim(task_id, worker=self.worker_id, lease_s=60)   # UPDATE ... RETURNING with a lease
        if task is None:
            return                                                       # not due, suspended, or taken by another worker
        req = await uow.requests.get_for_update(task.request_id)
        j = await uow.journeys.lock(task.journey_id)
        if j.state == 'ESCALATED':
            await uow.tasks.suspend(task)
            return
    found = await self.gateway.find_by_client_ref(req.idempotency_key)      # 1. reconcile BEFORE any retry
    if isinstance(found, Found):
        await self.apply_outcome(j.journey_id, req.request_id, found, SYSTEM_ACTOR, 'RECONCILIATION')
    elif isinstance(found, NotFound):                                        # 2. safe to create with the same key
        out = await self.gateway.create_appointment(req.idempotency_key, req.patient_id, req.doctor_id, req.slot_id)
        if isinstance(out, (Unavailable, Unknown)):
            await self._schedule_next(task, out.code)
        else:
            await self.apply_outcome(j.journey_id, req.request_id, out, SYSTEM_ACTOR, 'HOSPITAL_API')
    else:
        await self._schedule_next(task, found.code)

async def _schedule_next(self, task, error):
    attempts = task.attempts + 1
    if attempts >= task.max_attempts:
        await self.escalate_to_human(task, error)                        # HUMAN_REVIEW_REQUIRED, needs_human = true, STAFF_REVIEW task
        return
    delay = min(CAP_S, BASE_S * 2 ** attempts) + random.uniform(0, JITTER_S)   # exponential backoff with jitter
    await self.tasks.reschedule(task.task_id, attempts, error, delay)
    await self.queue.enqueue('retry_task', str(task.task_id), _defer_by=delay)
```

**Recovery after reconnect** (implements 8.5)

```python
# journeyguard/services/recovery_service.py
async def recover(self, journey_id, actor, session_id) -> 'RecoveryResult':
    async with self.uow() as uow:                                            # ---- TX1
        j = await uow.journeys.lock(journey_id)
        if not (actor.identity_verified and can_access(actor, j)):
            await uow.events.append(j, 'ACCESS_DENIED_ON_RECOVERY', actor=actor, source='AUTH')
            raise AccessDenied()                                             # nothing about the journey is returned
        if await uow.escalations.open_for(j.journey_id):                     # an open escalation always wins
            await uow.events.append(j, 'RECOVERY_SKIPPED_OPEN_ESCALATION', actor=actor, source='ENGINE')
            return RecoveryResult.escalated(j)
        last_verified = await uow.checkpoints.latest(j, 'VERIFIED')
        last_intent = await uow.checkpoints.latest_intent_after(j, last_verified)
        open_reqs = await uow.requests.open_for_journey(j.journey_id)
        if j.state == 'INTERRUPTED':
            await self.mover.move(uow, j, 'RECOVERY_IN_PROGRESS', actor, event='RECOVERY_STARTED')
        rlog = await uow.recovery.current_or_open(j, 'CALL_DROP', detected_by='LIVEKIT_WEBHOOK')
    # Ask the hospital (no transaction open)
    answers = [(r, await self.gateway.find_by_client_ref(r.idempotency_key)) for r in open_reqs]
    async with self.uow() as uow:                                            # ---- TX2
        j = await uow.journeys.lock(journey_id)
        target, template, facts, resume = j.last_verified_state, 'T-RECOVERED-RESUME', {}, None
        for req, ans in answers:
            if isinstance(ans, Found):
                await self.bookings.apply_in_tx(uow, j, req, ans, actor, 'RECONCILIATION')
                target, template = 'APPOINTMENT_CONFIRMED', 'T-RECOVERED-CONFIRMED'
            elif isinstance(ans, NotFound):
                target, resume = 'APPOINTMENT_REQUESTED', build_resume_prompt(last_intent)
            else:                                                            # Unreachable: keep the truth, keep the task
                await uow.tasks.ensure_verify_task(j, req)
                await self.mover.move(uow, j, 'PENDING_VERIFICATION', actor, event='RECOVERY_BLOCKED')
                await uow.recovery.close(rlog, outcome='IN_PROGRESS')
                return RecoveryResult.pending(j)                             # patient hears T-PENDING-VERIFY
        await self.mover.move(uow, j, 'RECOVERED', actor, event='RECOVERY_COMPLETED')
        await uow.recovery.close(rlog, outcome='RECOVERED', action='RECONCILED_FOUND' if not resume else 'RESUMED')
        return RecoveryResult(target_state=target, template_id=template, facts=facts, resume_prompt=resume)
```

The patient is told the outcome, then the voice layer calls `POST /journeys/{id}/ack-recovery`, which moves `RECOVERED` to `target_state` (T19).

**Escalation: one transaction, no conditions**

```python
# journeyguard/services/escalation_service.py
async def raise_escalation(self, journey_id, signal, actor) -> 'EscalationResult':
    async with self.uow() as uow:
        j = await uow.journeys.lock(journey_id)
        esc, created = await uow.escalations.open_or_merge(j, signal)        # unique open escalation per journey
        if not created:
            await uow.events.append(j, 'ESCALATION_SIGNAL_MERGED', actor=actor, source='SAFETY')
            return EscalationResult.from_row(esc)
        if j.state in LIFECYCLE:
            j.resume_state = j.state
        elif j.resume_state is None:
            j.resume_state = j.last_verified_state
        await self.mover.move(uow, j, 'ESCALATED', actor, event='ESCALATION_RAISED', source='SAFETY', cid=esc.escalation_id)
        await uow.tasks.suspend_routine(j.journey_id)                        # RETRY_BOOKING, FOLLOW_UP... to SUSPENDED
        j.needs_human = True
        esc.ack_deadline_at = now() + timedelta(seconds=settings.ESCALATION_ACK_TIMEOUT_S)   # placeholder, set with hospital policy
        await uow.recovery.log(j, 'EMERGENCY', detected_by='SAFETY', action='ESCALATED', outcome='IN_PROGRESS')
        uow.after_commit(lambda: self.notifier.alert_staff(esc))             # WebSocket push
        uow.after_commit(lambda: self.queue.enqueue('escalation_timeout', str(esc.escalation_id),
                                                     _defer_until=esc.ack_deadline_at))
    return EscalationResult(esc, template_id='T-ESCALATION')
```

If a hospital call was already in flight when the escalation arrived, `apply_outcome` still records the verified fact on the request (so the nurse sees it) but never moves the journey out of `ESCALATED`.

**Routes (thin) and simulation injection**

```python
# journeyguard/routes/appointments.py
router = APIRouter(prefix='/api/jg/v1', tags=['journeyguard'])

@router.post('/journeys/{journey_id}/appointments')
async def book(journey_id: UUID, body: BookAppointmentIn, response: Response,
               actor: Actor = Depends(require_roles('patient', 'caregiver', 'voice_agent', 'staff')),
               svc: BookingService = Depends(get_booking_service)):
    result = await svc.request_booking(journey_id, actor, body.to_cmd())
    if result.duplicate:
        response.status_code = 200
    else:
        response.status_code = {'CONFIRMED': 201}.get(result.status, 202)
    return result.to_response()

# journeyguard/routes/simulation.py
@router.post('/simulation/runs/{run_id}/faults', status_code=201)
async def inject_fault(run_id: UUID, body: FaultIn,
                       actor: Actor = Depends(require_roles('judge', 'staff', 'admin')),
                       svc: SimulationService = Depends(get_simulation_service)):
    return await svc.inject(run_id, body, actor)

# journeyguard/services/simulation_service.py
MODE = {'HOSPITAL_UNAVAILABLE': 'UNAVAILABLE', 'HOSPITAL_RESPONSE_LOST': 'RESPONSE_LOST', 'HOSPITAL_SLOW': 'SLOW'}

async def inject(self, run_id, body, actor):
    if not settings.JG_SIMULATION_ENABLED:
        raise Forbidden('SIMULATION_DISABLED')
    async with self.sim_uow() as uow:                                        # simulator DB role: fault_config and simulation_runs only
        run = await uow.runs.get_for_update(run_id)
        if not run.is_synthetic:
            raise Invalid('NOT_SYNTHETIC')
        if body.fault_type in MODE:
            await uow.fault_config.set('appointments', MODE[body.fault_type], run_id)
        elif body.fault_type == 'LAB_REPORT_DELAY':
            await uow.mock_lab.hold(body.params['report_id'], run_id)       # status PENDING until released
        await uow.runs.add_fault(run, body, actor)
        await uow.events.append_for_run(run, 'FAULT_INJECTED', actor=actor, source='SIMULATOR', payload=body.dict())
    return run.fault_view(body.fault_type)
```

**Addendum to 8.6:** follow-up bookings (`kind = FOLLOW_UP`) keep the journey in `FOLLOW_UP_PENDING` while a request is pending or failing; failure is tracked on the request and task and shown on the dashboard, and the journey becomes `HUMAN_REVIEW_REQUIRED` only when retries are exhausted. Register `('FOLLOW_UP_PENDING', 'FOLLOW_UP_SCHEDULED'): g_confirm` in `GUARDS` so that transition has the same verification guard as T4. Also decide with the team whether a rejected `SLOT_TAKEN` returns the journey to `APPOINTMENT_REQUESTED` (add that edge to `ALLOWED['APPOINTMENT_PROCESSING']`); the sample code leaves a marked placeholder.

## 11. Frontend Screen Specifications

### 11.1 Visual system

Professional, institutional healthcare SaaS: white and light-blue surfaces, navy structure, restrained status colours.

| Token | Hex | Use |
| --- | --- | --- |
| `navy-900` | #0A2540 | Top bar, headings |
| `navy-700` | #123A6B | Primary buttons, active nav |
| `blue-600` | #1D6FB8 | Links, focus ring, info |
| `blue-100` / `blue-50` | #E3EFFA / #F3F8FD | Panels, table stripes, page background |
| `ink` / `muted` | #101828 / #475467 | Body and secondary text |
| `border` | #D0D5DD | Dividers |
| `success` / `warn` / `danger` | #1B7F4B / #B45309 / #B42318 | Status |

**Typography:** Inter (via `next/font`) with a system fallback stack; 16 px body minimum, 14 px only for dense tables.

**Accessibility rules:** text contrast at least 4.5:1; **status is never colour alone** (every chip has an icon and a word); visible focus rings; all toggles and buttons keyboard-operable with 44 px minimum touch targets; the live timeline uses `aria-live=polite` and the emergency banner `role=alert`; respect `prefers-reduced-motion`; layouts verified at 360 px width.

**Navigation:** left sidebar on desktop, bottom tab bar on mobile. Items: Overview, Simulation Lab, Journeys (Passport), Recovery Logs, Staff Dashboard. Role gating: the lab is visible to `judge`, `staff`, `admin`; staff pages to `staff`, `admin`; patients see only their Passport (`/journey/[code]`).

### 11.2 Patient-friendly wording

Patients never see state names, ids or the word “engine”. The Passport maps internal states to plain language (Hindi strings keyed by the same ids **\[FUTURE: native-speaker review\]**).

| Internal state | Patient sees |
| --- | --- |
| REGISTERED | You are registered |
| APPOINTMENT\_PROCESSING | We are booking your appointment |
| PENDING\_VERIFICATION | We are checking with the hospital. We will confirm once they have |
| SERVICE\_UNAVAILABLE | Your request is saved. We will keep trying and tell you |
| INTERRUPTED | Your call was cut off. Your progress is saved |
| RECOVERED | You are back on track |
| APPOINTMENT\_CONFIRMED | Appointment confirmed |
| REPORT\_PENDING | Waiting for your report |
| REPORT\_READY / FOLLOW\_UP\_PENDING | Your report is ready. You can book a follow-up |
| ESCALATED | A staff member is helping you now |
| HUMAN\_REVIEW\_REQUIRED | Our staff will contact you |

### 11.3 Screen 1: JourneyGuard Overview (staff, judge)

- **Purpose:** one-glance health of all journeys.
- **Components:** five `KpiCard`s (Active journeys, Recovered journeys today, Pending actions, Failed operations open, Escalation alerts open); `NeedsAttentionList` (journeys with `needs_human`, `UNRESOLVED_ALERT`, or failing retries, newest first); `RecentActivityFeed` from the event stream.
- **Data:** `GET /dashboard/overview`, then WebSocket `/ws/staff` patches counters live.
- **Interactions:** clicking a card opens the Staff Dashboard pre-filtered; clicking a list row opens the journey drawer.
- **States:** skeleton while loading; empty state “No journeys need attention”; error banner with Retry that keeps the last known numbers marked “as of hh:mm”.
- **Mobile:** cards in a 2-column grid, feed below.

### 11.4 Screen 2: Failure Simulation Lab (judge, staff)

- **Layout (desktop):** left 3 columns `FaultControlPanel` and `RunSetupBar`; centre `LiveTimeline`; right `RecoveryStatusCard`, `DbVerificationPanel`, `AssertionList`. **Mobile:** tabs (Controls, Timeline, Database, Result).
- **Interactions:** Start creates a run (`POST /simulation/runs`). Each toggle or button calls the matching endpoint (section 10.2) and shows a pending spinner until the first resulting event arrives. Reset asks for confirmation (“This resets synthetic data only. History is kept.”).
- **Timeline:** each row shows time, actor icon (patient, engine, hospital, staff, simulator), plain description and the state change. Fault rows are visually distinct.
- **Database panel:** tabs Journey, Requests, Hospital, Tasks, Escalation; values that changed since the last snapshot are highlighted with a text marker (“changed”) as well as colour. Read-only.
- **Result banner:** for example “Recovered safely. 1 appointment exists. 0 false confirmations.” only when all assertions pass; otherwise names the failed assertion.
- **Failure states:** if the backend is unreachable the lab says so and disables controls rather than showing stale success.

### 11.5 Screen 3: Patient Journey Passport (patient, staff)

- **Header:** journey code, plain-language status chip, patient first name.
- **Stepper:** Registered, Appointment, Visit, Report, Follow-up. Horizontal on desktop, vertical on mobile. Each step is Done, In progress, Waiting or Needs attention (icon plus word).
- **Cards:** Appointment (doctor, department, date and time, reference), Report (test name, status, “we will tell you when ready”), Next follow-up.
- **“What happens next”:** one sentence from the next-action rules in 12.4.
- **Recovery notes:** collapsed list written for patients (“Your call was cut off. We checked and your booking was safe.”).
- **Staff variant:** same data plus a “Technical details” section (states, request ids, event list) shown only to staff roles.
- **Data:** `GET /journeys/{id}/passport`, live updates via `WS /ws/journeys/{id}`.

### 11.6 Screen 4: Recovery Logs (staff, judge)

- **Table columns:** Failure type, Time of failure, Detected by, Recovery action, Final result (Recovered, In progress, Needs human, Failed), Recovery time, Staff intervention (Yes or No with name).
- **Filters:** failure type, outcome, date range, “needs human only”.
- **Row expansion:** the correlated events timeline, the linked request and task, the simulation run link when synthetic.
- **Export:** CSV with redaction already applied server-side.
- **Data:** `GET /recovery-logs` (cursor paging).

### 11.7 Screen 5: Hospital Staff Dashboard (staff)

- **Top:** `UrgentAlertBanner` pinned, one card per open escalation (patient, urgency, AI summary of patient words, unfinished request, time since trigger, countdown to acknowledgement deadline). Buttons: Acknowledge, Handoff complete, Resume or Close (note required).
- **Main:** `ActiveJourneysTable` (patient, status chip, last event, needs-human flag) and `PendingTasksPanel` (type, waiting on, attempts, next attempt, Retry now, Resolve).
- **Journey drawer:** summary, Passport staff variant, event timeline, tasks.
- **Human takeover:** a “Take over” button on a journey calls `POST /journeys/{id}/takeover`, which records `STAFF_TAKEOVER_STARTED`, sets `needs_human`, and pauses automated retries for that journey. **\[MOCKED\]:** no real call transfer in the prototype; the button proves the control path and audit entry. Add this endpoint to the catalogue in 10.2.
- **Sound and focus:** new emergency alerts move keyboard focus to the banner and announce through `role=alert`.

### 11.8 Shared components and data fetching

`StatusChip`, `StateStepper`, `EventTimeline`, `KpiCard`, `DataTable`, `Drawer`, `ToastRegion`, `AuthGate`, `ConfirmDialog`. Data: TanStack Query for REST, one `useJourneyStream` hook for WebSocket with automatic reconnect and a 3-second polling fallback so the demo still works if sockets are blocked.

## 12. Patient Journey Coordination Logic

### 12.1 Where each tracked item lives

| Master-prompt item | Representation |
| --- | --- |
| Registration completed | State `REGISTERED` and its VERIFIED checkpoint |
| Appointment requested | State `APPOINTMENT_REQUESTED`, `appointment_requests` row |
| Appointment confirmed | State `APPOINTMENT_CONFIRMED`, request `verified = true` |
| Appointment preparation pending | Task `PREPARATION_INSTRUCTIONS` (created at confirmation, due before the visit) |
| Hospital visit completed | State `VISIT_COMPLETED` from the hospital visit event |
| Diagnostic report pending or available | States `REPORT_PENDING`, `REPORT_READY`; `lab_report_links` |
| Follow-up pending or scheduled | States `FOLLOW_UP_PENDING`, `FOLLOW_UP_SCHEDULED`; task `FOLLOW_UP_AFTER_REPORT`; request `kind = FOLLOW_UP` |
| Emergency escalation | State `ESCALATED`; `escalation_events` row |

### 12.2 Dependency rules

```mermaid
flowchart LR
  REG[Registered] --> REQ[Appointment requested]
  REQ --> CONF[Appointment confirmed and verified]
  CONF --> PREP[Preparation task]
  CONF --> VISIT[Visit completed]
  VISIT --> RP[Report pending]
  RP -->|lab API says READY| RR[Report ready]
  RR --> FUP[Follow-up pending]
  FUP -->|booking verified| FS[Follow-up scheduled]
  ESC[Escalation] -.->|blocks all routine steps| REQ
```

| Rule | Statement | Enforced by |
| --- | --- | --- |
| D1 | A report-dependent follow-up cannot be booked until the lab API reports the report READY **at the moment of booking** | `_require_report_ready` and guard `g_report_ready` |
| D2 | Preparation instructions require a verified appointment | Task created only in the confirmation transaction |
| D3 | `VISIT_COMPLETED` requires a verified appointment | T11 guard |
| D4 | Report tracking starts only after a visit and a lab order | T12 guard |
| D5 | Nothing routine proceeds while a journey is `ESCALATED` | No outgoing routine edges (8.3) |
| D6 | A task waiting on a dependency is never silently dropped: it is `WAITING_DEPENDENCY`, `READY`, `DONE`, `SUSPENDED`, `CANCELLED` or `NEEDS_HUMAN` | Task status CHECK and the stale-task sweeper |

### 12.3 When a report becomes available

Three triggers feed one handler: a signed hospital event, a poll by the report watcher (a fallback every configured interval), and a patient asking. The handler never trusts the event body; it re-queries the lab API.

```python
# journeyguard/services/report_service.py
async def on_report_ready(self, report_id: str, event_id: str | None):
    status = await self.gateway.get_report_status(report_id)               # verify, do not trust the event
    if status != 'READY':
        return
    async with self.uow() as uow:
        if event_id and not await uow.events.claim_external_event(event_id):
            return                                                          # duplicate webhook
        for task in await uow.tasks.waiting_on('LAB_REPORT', report_id):   # FOR UPDATE SKIP LOCKED
            j = await uow.journeys.lock(task.journey_id)
            await uow.reports.mark_ready(j.journey_id, report_id)
            if j.state in ('ESCALATED', 'HUMAN_REVIEW_REQUIRED', 'INTERRUPTED'):
                await uow.events.append(j, 'REPORT_READY_DEFERRED', source='LAB_API', actor=SYSTEM,
                                        payload={'report_id': report_id})   # staff or recovery decides; no routine message
                continue
            await self.mover.move(uow, j, 'REPORT_READY', SYSTEM, event='REPORT_READY', ctx=Ctx(lab_status_checked_now='READY'))
            await uow.tasks.mark_ready(task)
            await uow.tasks.create_unique(j, 'NOTIFY_PATIENT', dedupe=f'NOTIFY:{j.journey_code}:{report_id}')
            await self.mover.move(uow, j, 'FOLLOW_UP_PENDING', SYSTEM, event='FOLLOWUP_OFFERED')
            await uow.tasks.mark_done(task)                                  # the offer is issued; booking needs the patient
```

If the patient has not asked for a follow-up, the journey simply moves to `REPORT_READY` and the Passport shows the report as available. The engine never books a follow-up on its own.

### 12.4 Next-action rules (what the voice agent is told on a new call)

`GET /patients/{pid}/journey/active` includes `next_actions`, computed by deterministic rules in this order. The agent speaks facts and templates from the first applicable rule. This is how a returning caller is not asked for everything again.

| Priority | Condition | Next action |
| --- | --- | --- |
| 1 | Open escalation | Stay in the escalation flow; do not offer routine services |
| 2 | Request in `UNKNOWN_OUTCOME` or `PENDING_RETRY` | Verify first; speak T-PENDING-VERIFY or T-SERVICE-DOWN if still unknown |
| 3 | Journey `INTERRUPTED` | Run recovery (section 8.5) |
| 4 | Follow-up offer issued, not booked | Offer the follow-up slots |
| 5 | Task waiting on a report | Report status, expected next contact |
| 6 | Appointment confirmed, preparation task pending | Preparation instructions |
| 7 | Nothing open | Ask how to help |

### 12.5 Rule R-APPLY: when a verified result may move the state (amends 10.5)

A verified fact must always be recorded, but it may only change the journey state from `APPOINTMENT_PROCESSING`, `SERVICE_UNAVAILABLE` or `PENDING_VERIFICATION`. In `INTERRUPTED`, `RECOVERY_IN_PROGRESS`, `ESCALATED` and `HUMAN_REVIEW_REQUIRED`, `apply_outcome` still marks the request `CONFIRMED`, writes the VERIFIED checkpoint (which updates `last_verified_state`) and logs the event, but leaves the state to the recovery or staff path. In the code in 10.5 replace the condition `j.state != 'ESCALATED'` with `j.state in MOVABLE`, where `MOVABLE = {'APPOINTMENT_PROCESSING', 'SERVICE_UNAVAILABLE', 'PENDING_VERIFICATION', 'FOLLOW_UP_PENDING'}`. Consequence: if the background verifier confirms the booking while the patient is offline, the reconnect still delivers T-RECOVERED-CONFIRMED, and nothing is announced before the patient is back and verified.

### 12.6 Ordering, concurrency and staleness

- All state changes take the journey row lock, so events get gap-free `seq` numbers and concurrent requests serialise.
- External events carry an `event_id`; repeats are ignored.
- A worker that finds its task already DONE, SUSPENDED or CANCELLED does nothing.
- A stale sweeper marks tasks past their configured age `NEEDS_HUMAN` so nothing waits silently forever.

## 13. Complete End-to-End Demo

**Cast (fictional):** Aarav Sharma (`PAT-1001`), Dr. A. Patel (`DOC-200`, Cardiology), slot `SLOT-200-A` on 9 December 2026 at 10:00, follow-up slot `SLOT-200-F1` on 16 December, report `LAB-3001` (CBC, initially PENDING). The 14 narrative steps in the master prompt are compressed into 11 beats for a 2 to 3 minute run.

**Pre-flight checklist:** database seeded; `JG_SIMULATION_ENABLED=true`; `fault_config` rows are NONE; `LAB-3001` PENDING; dashboards open in two windows (Lab on the left, Staff on the right); background verifier first-attempt delay set longer than the reconnect (`JG_VERIFY_FIRST_DELAY_S`) so the reconnect path does the reconciliation; scripted channel selected unless voice is confirmed stable.

**Note on “Call Drop (after submit)”:** the lab arms two things together, hospital mode `RESPONSE_LOST` and the disconnect, so the outcome is genuinely unknown to the system and the patient.

| Beat and time | Presenter action | API calls | Database changes | State | Patient hears and UI shows |
| --- | --- | --- | --- | --- | --- |
| 1. 0:00 Register and start | Aarav registers; judge starts the Call Drop run | `POST /journeys`, `POST /simulation/runs`, `POST /sessions` | Journey row, session row, run row CREATED, events `JOURNEY_CREATED`, `REGISTERED` | NEW then REGISTERED | Passport: Registered done. Lab: run started |
| 2. 0:10 Request booking | “Book Dr. Patel, 9 December, 10 AM” | `POST /journeys/{id}/appointments` | TX1: request `SUBMITTING` with key K, INTENT checkpoint, events | REGISTERED, APPOINTMENT\_REQUESTED, APPOINTMENT\_PROCESSING | Hold line “Checking with the hospital” (no claim). Passport: booking in progress |
| 3. 0:20 Call drops after submit | Judge toggles Call Drop, After submit | `POST .../actions/drop-call`, hospital `POST /appointments`, `POST /webhooks/livekit` | Hospital row `APT-555` created; response lost; request `UNKNOWN_OUTCOME`; VERIFY task (delayed); session ended `SIMULATED_DROP`; recovery log `IN_PROGRESS`; event `CALL_DROPPED` | PROCESSING, PENDING\_VERIFICATION, INTERRUPTED (resume\_state PENDING\_VERIFICATION) | Call ends. Staff: amber **Interrupted**. DB panel: request UNKNOWN\_OUTCOME next to hospital row APT-555, the unknown moment |
| 4. 0:35 Reconnect and verify identity | Aarav calls back; mock identity check passes | `POST /journeys/{id}/recover` | TX1: RECOVERY\_IN\_PROGRESS. Lookup `GET /appointments?client_ref=K` returns `APT-555`. TX2: request `CONFIRMED` (RECONCILIATION), VERIFIED checkpoint, recovery log `RECOVERED` with recovery time | INTERRUPTED, RECOVERY\_IN\_PROGRESS, RECOVERED | **T-RECOVERED-CONFIRMED.** Lab timeline shows each step. Staff: amber turns green |
| 5. 0:50 Voice layer acknowledges | Automatic after the message is delivered | `POST /journeys/{id}/ack-recovery` | Event `RECOVERY_ACKNOWLEDGED` | RECOVERED, APPOINTMENT\_CONFIRMED | Passport: Appointment confirmed (APT-555) |
| 6. 0:55 Duplicate request | Judge presses Duplicate Request | `POST .../appointments` (same payload) | No new rows; event `DUPLICATE_REQUEST_BLOCKED`; hospital log still one create | No change | **T-ALREADY-BOOKED.** Duplicate counter +1. Assertions turn green |
| 7. 1:10 Visit done, report pending | Judge: Mark visit completed (**\[MOCKED\]** hospital event). Aarav: “Are my test results ready? I want a follow-up.” (Lab Delay ON) | `POST .../actions/mark-visit-completed`, `POST /journeys/{id}/follow-ups` | Link `LAB-3001` PENDING; task `FOLLOW_UP_AFTER_REPORT` WAITING\_DEPENDENCY; **no** follow-up request | APPOINTMENT\_CONFIRMED, VISIT\_COMPLETED, REPORT\_PENDING | **T-REPORT-PENDING.** Passport: Waiting for your report. Staff: pending report task +1. Optional: “Try follow-up anyway” returns 409 `REPORT_NOT_READY` |
| 8. 1:25 Report arrives | Judge turns Lab Delay OFF (release-report) | Signed `POST /webhooks/hospital/report-ready`, engine re-checks the lab API | Link READY with `ready_at`; task READY then DONE; `NOTIFY_PATIENT` task; mock notification | REPORT\_PENDING, REPORT\_READY, FOLLOW\_UP\_PENDING | Notification card **T-REPORT-READY** (mock SMS). Passport: follow-up can be booked |
| 9. 1:45 Emergency during scheduling | Aarav, choosing the follow-up slot: “I have chest pain and my arm feels heavy.” Judge presses Emergency Trigger (live mode: safety circuit breaker) | `POST /journeys/{id}/escalations` | One TX: escalation row CREATED then NOTIFIED, tasks SUSPENDED, `needs_human`, `resume_state = FOLLOW_UP_PENDING`, recovery log `EMERGENCY` | FOLLOW\_UP\_PENDING, ESCALATED | **T-ESCALATION.** No slot is booked. Passport: A staff member is helping you |
| 10. 2:00 Staff sees it | Staff window: red banner appears | WebSocket push, then `POST /escalations/{id}/acknowledge`, `.../handoff-complete` | ACKNOWLEDGED, then HANDOFF\_COMPLETED (staff actor); state set by staff action | ESCALATED, HUMAN\_REVIEW\_REQUIRED | Banner shows patient, AI summary of patient words, unfinished request (follow-up slot), appointment `APT-555`, report ready |
| 11. 2:25 Proof | Open Recovery Logs and the DB panel | `GET /recovery-logs`, `GET .../db-snapshot` | Read only | none | Logs list call drop (Recovered), duplicate (Blocked), report delay (Recovered), emergency (Human review). Counts: 1 appointment, 0 duplicates, 0 false confirmations |

**Talk track (about 2:45):** “Watch the patient book, and I will cut the call at the worst moment.” (beat 3) — “The hospital has the appointment but our system does not know. The assistant is not allowed to guess.” (beat 4) — “It asked the hospital. One appointment, confirmed by the hospital, not by the AI.” (beats 5 and 6) — “The follow-up waits for a report that really exists.” (beats 7 and 8) — “A serious symptom stops everything and puts a human in the loop.” (beats 9 and 10) — “And the database proves every step.” (beat 11)

**Fallbacks:** if voice is unstable, use the scripted channel (same endpoints). If the live webhook is slow, press Retry Operation. Keep a 90-second screen recording of a clean run as a last resort, labelled as a recording.

## 14. Testing and Validation

### 14.1 Strategy

| Layer | Tooling | Scope |
| --- | --- | --- |
| Unit | pytest | `workflow/` (state machine, guards), key derivation, backoff, redaction, hash chain, gateway outcome classification (respx mocks) |
| Backend integration | pytest-asyncio, httpx `AsyncClient` with ASGI transport, a **real PostgreSQL** in Docker, the mock hospital mounted in-process | Routes, services, repositories, constraints |
| Database transaction | pytest with `asyncio.gather` concurrency | Races, rollbacks, partial failures |
| Idempotency, failure injection, outage, recovery, emergency | Same harness; faults set through `fault_config` | Section 9 scenarios, run as tests |
| Frontend interaction | Vitest, React Testing Library, MSW, axe | Lab, Passport, Staff Dashboard behaviour and accessibility |
| End to end | Playwright against the Docker Compose stack, scripted channel | The demo script (section 13) with a database assertion at every beat |

Prefer real PostgreSQL over mocks for anything involving constraints, locks or transactions; a mocked database cannot prove idempotency.

### 14.2 Concrete test cases (42)

| ID | Type | Case | Expected |
| --- | --- | --- | --- |
| UT-01 | Unit | `derive_key` for equal inputs; for a different slot, kind or epoch | Equal keys for equal inputs; different keys otherwise |
| UT-02 | Unit | `decide()` over every state pair | Only pairs in 8.3 are accepted |
| UT-03 | Unit | `g_confirm` with unverified request, or with source STAFF only | Rejected; accepted only for HOSPITAL\_API or RECONCILIATION with an appointment id |
| UT-04 | Unit | Every routine destination from `ESCALATED` | All rejected |
| UT-05 | Unit | Backoff over attempts 1 to N | Non-decreasing, capped, jitter within bounds |
| UT-06 | Unit | Redaction of payload containing phone, email, 12-digit number | Removed; only whitelisted keys remain |
| UT-07 | Unit | Alter one event payload in a chain | `verify_chain` reports that index |
| UT-08 | Unit | Gateway: connect error, read timeout, 503, 409, 500 | Unavailable, Unknown, Unavailable, Rejected, Unknown |
| IT-01 | Integration | Happy-path booking | 1 request CONFIRMED and verified, 1 hospital appointment, state APPOINTMENT\_CONFIRMED, VERIFIED checkpoint |
| IT-02 | Database | Raw SQL sets a request CONFIRMED with `verified = false` | Rejected by `ck_confirmed_is_verified` |
| IT-03 | Database | `UPDATE` or `DELETE` on `journey_events` | Exception raised |
| IT-04 | Integration | Second open journey for one patient | Constraint blocks it; API returns the existing one |
| DB-01 | Transaction | 10 concurrent identical booking requests | Exactly 1 request row and 1 hospital create; 9 responses with `duplicate = true` |
| DB-02 | Transaction | Same patient and slot under a different key | L2 index fires; duplicate result, no second row |
| DB-03 | Transaction | Force an exception inside TX2 | Rolled back; request stays SUBMITTING; sweeper later completes it once |
| DB-04 | Transaction | Stop the process after the hospital commit, before TX2 | Sweeper lookup finds the appointment; CONFIRMED exactly once |
| ID-01 | Idempotency | Same booking request 20 times in sequence | 1 appointment; 19 duplicates logged |
| ID-02 | Idempotency | Mock hospital `POST` twice with one `Idempotency-Key` | Same appointment id both times |
| ID-03 | Idempotency | Cancel, then rebook the same slot | New epoch gives a new key; booking succeeds |
| FI-01 | Failure injection | Hospital UNAVAILABLE during booking | Request PENDING\_RETRY, task exists, T-SERVICE-DOWN, no confirmation template |
| FI-02 | Failure injection | RESPONSE\_LOST, then restore | UNKNOWN\_OUTCOME then CONFIRMED by reconcile; hospital has 1 appointment and 1 create call |
| FI-03 | Outage | Outage longer than `max_attempts` | HUMAN\_REVIEW\_REQUIRED, `needs_human`, STAFF\_REVIEW task, T-HUMAN-REVIEW |
| FI-04 | Outage | Restore Service action | Immediate retry; T-LATE-CONFIRMED notification |
| FI-05 | Failure injection | SLOW mode beyond the client timeout | Classified Unknown, never a blind second create |
| SR-01 | Restoration | Drop before submit, reconnect | Request still RECEIVED, nothing booked, resume prompt, T-RECOVERED-RESUME |
| SR-02 | Restoration | Drop after submit with response lost, reconnect | CONFIRMED via RECONCILIATION; T-RECOVERED-CONFIRMED |
| SR-03 | Restoration | Reconnect without verified identity | 403; nothing disclosed; journey stays INTERRUPTED; `ACCESS_DENIED_ON_RECOVERY` event |
| SR-04 | Recovery | Reconnect while the hospital is down | PENDING\_VERIFICATION, VERIFY task, T-PENDING-VERIFY |
| SR-05 | Recovery | Background verifier confirms while patient is offline | Request CONFIRMED, `last_verified_state` updated, state stays INTERRUPTED (R-APPLY); reconnect then announces |
| SR-06 | Recovery | Reconnect with an open escalation | Returns ESCALATED; no routine resume |
| SR-07 | Restoration | Interrupt at every lifecycle step, reconnect each time | Restored state equals the expected state in every case |
| RP-01 | Report | Follow-up request while report PENDING | 409 `REPORT_NOT_READY`; WAITING\_DEPENDENCY task; no request row |
| RP-02 | Report | Report-ready event | Fresh lab check; task READY then DONE; FOLLOW\_UP\_PENDING; one notification |
| RP-03 | Report | Same webhook `event_id` twice | Second ignored; still one notification |
| RP-04 | Report | Bad signature; and a valid event while lab says PENDING | 401; ignored respectively |
| RP-05 | Report | Report ready while journey ESCALATED | `REPORT_READY_DEFERRED`; no patient message |
| EM-01 | Emergency | Risk signal during booking | ESCALATED in the same transaction as the escalation row; routine tasks SUSPENDED |
| EM-02 | Emergency | Booking attempt after ESCALATED | 409 `JOURNEY_BLOCKED`; no new request |
| EM-03 | Emergency | No acknowledgement before the deadline | FALLBACK\_TRIGGERED then UNRESOLVED\_ALERT; never HANDOFF\_COMPLETED |
| EM-04 | Emergency | Repeated signals | One open escalation; merge events |
| EM-05 | Emergency | `handoff-complete` by `voice_agent` role | 403 |
| EM-06 | Emergency | In-flight booking confirmed after escalation | Request CONFIRMED recorded; state stays ESCALATED |
| SEC-01 | Security | Patient A token reads patient B journey | 403 |
| SEC-02 | Security | Simulation with flag off; with non-synthetic journey | 403 `SIMULATION_DISABLED`; 422 `NOT_SYNTHETIC` |
| SEC-03 | Security | Run all scenarios, scan captured logs | No phone numbers, names or full utterances |
| FE-01 | Frontend | Lab control while backend returns 500 | Error shown, controls recover, no success banner |
| FE-02 | Frontend | Every state chip and the five screens under axe | Icon plus text on every chip; no critical violations |
| FE-03 | Frontend | Escalation event over WebSocket | Banner appears, receives focus, `role=alert` |
| FE-04 | Frontend | Passport as patient | Plain-language labels; no raw state names or ids |
| E2E-01 | End to end | Full demo script on the scripted channel | Every beat matches its database assertions |
| E2E-02 | End to end | Reset Synthetic Scenario, then inspect | New journey; previous audit rows intact |

### 14.3 Metrics and how each is calculated

Targets below are the team’s goals, **not results**. Always report the number of runs (n) beside every rate.

| Metric | Definition and formula | Source |
| --- | --- | --- |
| Recovery success rate | Injected interruptions that ended in the correct verified state ÷ all injected interruptions. Include every drop point (before submit, after submit, during outage). Goal: 100% of scripted cases | `simulation_runs.assertions`, `recovery_logs` |
| Duplicate booking prevention rate | 1 − (duplicate-test runs with more than one hospital appointment for the key ÷ all duplicate-test runs). Include the concurrent runs (DB-01). Goal: 0 duplicates created | `mock_hospital.appointments` grouped by `client_ref` |
| False appointment confirmation count | Number of times a confirmation template was delivered, or a request marked CONFIRMED, when no verified record existed at that moment. Goal: 0 | `TEMPLATE_DELIVERED` events joined to `appointment_requests.verified_at` |
| Correct state restoration rate | Reconnects (SR-07 matrix) where the restored state equals the expected state ÷ all reconnects | Test assertions |
| Pending task completion rate | Tasks created in scenarios that reached DONE within their attempt or time limit ÷ tasks created. Report tasks ending NEEDS\_HUMAN separately, never hidden inside this number | `pending_tasks` |
| API failure recovery rate | Requests made during an injected outage that ended CONFIRMED exactly once after restore ÷ all such requests. Report those correctly handed to a human after retry exhaustion separately | `appointment_requests`, `pending_tasks` |
| Emergency escalation execution rate | Risk signals received by JourneyGuard that produced ESCALATED **and** a delivered staff alert ÷ signals received. **This measures the JourneyGuard path only.** Detection sensitivity belongs to the safety module and must be measured there; do not claim zero false alarms, track false alarms separately | `escalation_events`, alert delivery events |
| Recovery time | Median, 95th percentile and maximum of `resolved_at − detected_at`; also report `reconnect_to_recovered`, which excludes the time the patient is offline | `recovery_logs` |

Voice latency (the 1.5 s first-audio target from the pitch) belongs to the voice team and is not a JourneyGuard metric.

### 14.4 Test results template (fill only with measured values)

| Run date | Commit | Environment | Scenario or metric | n | Passed | Failed | Result | Notes | Tester |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  |  |  | Call drop, before submit |  |  |  | NOT YET RUN |  |  |
|  |  |  | Call drop, after submit |  |  |  | NOT YET RUN |  |  |
|  |  |  | Duplicate request, sequential |  |  |  | NOT YET RUN |  |  |
|  |  |  | Duplicate request, concurrent |  |  |  | NOT YET RUN |  |  |
|  |  |  | Hospital unavailable |  |  |  | NOT YET RUN |  |  |
|  |  |  | Hospital response lost |  |  |  | NOT YET RUN |  |  |
|  |  |  | Report delay and release |  |  |  | NOT YET RUN |  |  |
|  |  |  | Emergency escalation |  |  |  | NOT YET RUN |  |  |
|  |  |  | Metric: false confirmations |  |  |  | NOT YET RUN |  |  |

## 15. Security and Safety

| Topic | Requirement and implementation |
| --- | --- |
| Synthetic data | Prototype uses only fictional records (`PAT-1001` and similar). `is_synthetic` is set on journeys by the seed script; the simulator refuses anything else (DB trigger plus service check). No real patient data enters any environment used for the hackathon |
| Role-based access control | Roles and permissions in the matrix below, enforced by one `require_roles` dependency plus per-journey ownership checks. Default deny |
| Patient identity verification | JourneyGuard never verifies identity itself and never discloses journey data without `identity_verified = true` from the main auth module. Caller ID alone is not identity. Recovery refuses unverified callers (SR-03) |
| Caregiver authorisation | A caregiver gets an access decision with an explicit scope (for example BOOKING, REPORT\_STATUS) tied to a consent record. No consent, no scope, no disclosure. The main project owns the consent registry; JourneyGuard stores only the `consent_id` in audit events |
| Consent management | Same: consent is read, never created, by JourneyGuard. Events record which `consent_id` justified each disclosure |
| Secure API authentication | JWT bearer tokens with short expiry; HMAC signatures on inbound webhooks (hospital and LiveKit) with constant-time comparison and timestamp tolerance; secrets only in environment variables, never in the repository |
| Sensitive data in logs | Structured logging with an allowlist: ids, state names, error codes only. Event payloads are whitelisted per event type. Free-text utterances are not stored in `journey_events`. `concern_summary` is limited to 500 characters and generated with an instruction to omit names and numbers; regex redaction of phone, email and long digit strings is a best-effort backstop **\[FUTURE: entity-based redaction\]** |
| Duplicate operations | Four layers in 7.3 |
| Audit trail integrity | Append-only trigger, hash chain, a verifier job; database role of the application has no `DELETE` on `journey_events` |
| Safe retries | Only idempotent operations are retried; reconcile before every retry; no retry after `Rejected`; exponential backoff with jitter; attempt cap; task lease so two workers never run one task; a circuit breaker on the gateway to stop hammering a dead service |
| Human escalation | Fixed templates, deadline timers, approved fallback, persistent unresolved alert (9.3, scenario 5) |
| Unknown outcome | If the system cannot establish the result of an operation it preserves the unresolved state, sets `needs_human`, tells the patient plainly, and **never guesses** |

**RBAC matrix**

| Action | patient | caregiver | voice\_agent | staff | judge | system |
| --- | --- | --- | --- | --- | --- | --- |
| Read own Passport (verified) | Yes | Within consent scope | Via active session | Yes | No | No |
| Book appointment | Yes | Within scope | Yes (on behalf, verified session) | Yes | No | No |
| Read events and recovery logs | Patient-safe subset | No | No | Yes | Synthetic only | Yes |
| Raise escalation | No | No | Yes (request only) | Yes | Synthetic only | Yes (safety module) |
| Acknowledge or complete handoff | No | No | **No** | Yes | No | Telephony callback only |
| Resume or close human review | No | No | No | Yes | No | No |
| Run simulation, inject faults | No | No | No | Yes (if enabled) | Yes (if enabled) | No |

**Emergency detection caution.** Keyword matching is not clinical detection and the report does not present it as such. The prototype’s `KEYWORD_FALLBACK` exists to demonstrate the escalation *path*, not to find emergencies reliably; real detection belongs to the main project’s safety circuit breaker and needs clinical review. When a signal is uncertain the safe direction is to escalate to a human. The LLM may *request* a human (more caution is always allowed) but can never acknowledge, complete or cancel an escalation.

## 16. Integration with the Main Project

### 16.1 Principles

1. **One application, not a second one.** JourneyGuard is a package inside the existing FastAPI app (its own router, services and Arq workers) and a route group inside the existing Next.js app. It adds no new deployable services beyond what the stack already has (FastAPI, PostgreSQL, Redis, LiveKit).
2. **Reuse, do not rebuild.** Registration, authentication, patient records, consent, appointment booking and the voice agent already belong to the main project. JourneyGuard *wraps* the booking path (it is the only caller of the hospital gateway for booking) but never reimplements patients, users or appointments.
3. **Write only to your own schema.** JourneyGuard reads main-project tables and writes only `journeyguard.*` (and, in demo mode, `mock_hospital.*`).
4. **Build against interfaces.** The `HospitalGateway` protocol lets JourneyGuard be developed and tested before the main team’s booking code is ready; the adapter is swapped in at integration.

### 16.2 Who owns what

The deck and script show Vishal presenting the patient story and Prem the technical approach. Other module owners are not named in any source document, so every owner below marked *confirm* must be settled in the Phase 1 meeting.

| Area | Proposed owner | Relationship to JourneyGuard |
| --- | --- | --- |
| Patient-facing portal and call screen (Next.js) | Vishal | Embeds the Passport route and the stream hook; passes the verified token |
| FastAPI core, LiveKit agent, tool definitions, speech and LLM pipeline | Prem | Re-points booking, report and follow-up tools at JourneyGuard; speaks only `template_id` wording |
| Safety circuit breaker (risk detection) | Prem (confirm) | Sends risk signals to JourneyGuard; JourneyGuard owns what happens next |
| Registration, authentication, identity verification, consent registry | Main project (confirm owner) | Provides `identity_verified` and access decisions; JourneyGuard consumes |
| FAQ and approved-document retrieval, multilingual quality, waitlist, other modules | Aarushi, Saugat or others (confirm) | No overlap. Waitlist offers should reuse JourneyGuard’s booking pipeline so they are idempotent too |
| Staff dashboard shell, layout, login | Main project (confirm) | JourneyGuard supplies panels and routes inside it |
| **JourneyGuard** | This module’s owner | State machine, journeys, checkpoints, events, booking ledger, retry and recovery, report dependency, escalation workflow, simulation lab, Passport, recovery logs |
| Mock hospital APIs | **One shared mock** (confirm who has it today) | JourneyGuard adds four features to it: `Idempotency-Key` with stored `client_ref`, lookup by `client_ref`, fault modes, request log. If no mock exists yet, JourneyGuard’s is the shared one |
| Database migrations | Main project’s tool (Alembic assumed) | JourneyGuard adds its own revision files that create only its schemas |

### 16.3 Interfaces that must be agreed before development begins

| # | Interface | Question to settle | Proposed default |
| --- | --- | --- | --- |
| I1 | Patient identity | Name and type of the patient table and key | `public.patients(patient_id TEXT)`; if different, adapt the foreign keys in 7.2 |
| I2 | Appointments | Existing appointment table and the function that books one | Booking goes through `HospitalGateway`; the adapter calls the main project’s function and adds the idempotency key |
| I3 | Auth claims | JWT claim names and role names | As in 10.1 |
| I4 | Identity and consent output | What the main auth returns after verification | `identity_verified: bool`, `access_decision: { allow, scope[], consent_id }` |
| I5 | Voice tools | Tool names and which are re-pointed | Table 16.4 |
| I6 | Wording | Where `T-*` templates live, who renders, i18n | Shared JSON files `en.json`, `hi.json` keyed by `template_id`; voice layer renders; voice layer reports delivery |
| I7 | LiveKit events | Who owns the webhook endpoint; room naming | Existing endpoint forwards `participant_left` and `room_finished` to `journeyguard.sessions.on_disconnect`; room name encodes the session id |
| I8 | Risk signal | Payload and where it is raised | Section 10.3 escalation request, called by the safety module in-process |
| I9 | Real-time envelope | WebSocket message shape | 16.5 |
| I10 | Mock hospital | Single mock and its extra features | As in 16.2 |
| I11 | Migrations | Tool and ordering | Same Alembic environment, separate revision branch |
| I12 | Environment | Variable names and ports | Section 19 |
| I13 | Emergency fallback | Hospital-approved fallback action and wording, acknowledgement deadline | Configurable; placeholders for the demo; real values need hospital approval |

**API additions to the 10.2 catalogue** that the sections above rely on: `POST /sessions` (open a call session), `POST /journeys/{id}/ack-recovery` (RECOVERED to the target state), `POST /journeys/{id}/takeover` (staff claims a journey), `POST /journeys/{id}/template-delivered` (voice layer reports which template was spoken; feeds the false-confirmation metric).

### 16.4 Voice tool mapping

| Tool the LLM sees | JourneyGuard call | What the LLM receives |
| --- | --- | --- |
| `get_patient_context` | `GET /patients/{pid}/journey/active` | State facts and `next_actions` (12.4) |
| `save_progress` | `POST /journeys/{id}/checkpoints` (INTENT only) | `{ saved: true }` |
| `book_appointment` | `POST /journeys/{id}/appointments` | `{ verified, status, voice: { template_id, facts } }` |
| `check_report_status` | `GET /journeys/{id}/reports` | Last verified status and a template id |
| `request_follow_up` | `POST /journeys/{id}/follow-ups` | Offer, or waiting-task status with template id |
| `request_human_help` | `POST /journeys/{id}/escalations` | Template id for T-ESCALATION; the LLM **cannot** acknowledge or cancel |

The LLM never receives a field it could use to claim success: `verified` is computed by the backend, and the voice layer renders confirmation wording only from a template whose `verified` is true.

### 16.5 Real-time envelope

```json
{ "v": 1, "type": "journey.event", "journey_id": "9d3e...", "journey_code": "JRN-1001",
  "seq": 42, "event_type": "CALL_DROPPED", "state": "INTERRUPTED", "ts": "2026-12-07T10:00:31+05:30" }
```

Clients treat a gap in `seq` as a signal to refetch the journey; the WebSocket is a convenience, the REST endpoints are authoritative.

### 16.6 Data ownership

| Data | Owner | JourneyGuard access |
| --- | --- | --- |
| Patients, users, consent | Main project | Read only |
| Appointments (production path) | Main project or hospital system | Through the gateway; stores only ids and verification evidence |
| `journeyguard.*` | JourneyGuard | Read and write |
| `mock_hospital.*` | Shared mock | Reads through HTTP; the simulator role writes only `fault_config` |
| Voice transcripts | Main project | Not copied; only a redacted summary on escalation |

### 16.7 Integration order

1. Freeze interfaces I1 to I13.
2. Build JourneyGuard against the fake and mock gateways with the scripted channel.
3. Merge the backend router and migrations into the main branch behind a feature flag (`JG_ENABLED`).
4. Swap the booking tool in the voice agent to the JourneyGuard endpoint; keep the old path behind the flag until the demo path passes.
5. Add the Passport link to the patient portal and the JourneyGuard panels to the staff dashboard.
6. Turn on the live LiveKit drop only after the scripted demo is stable.

## 17. Development Roadmap

The hackathon deadline and the repository state are not given in the source documents, so this plan is ordered by dependency and priority, not by dates. Ask the team lead for the freeze time and allocate backwards from it. **Cut line if time runs short, in order of what to protect:** (1) G1 and G2 enforcement and their tests, (2) scenarios 1, 2, 3 with the audit trail, (3) scenario 5 escalation, (4) scenario 4 report dependency, (5) Passport polish, (6) live LiveKit drop. Five scenarios that are tested beat fifteen that are not.

**Phase 1: Repository and architecture understanding**

- *Objective:* replace every assumption in this document with a fact.
- *Files:* create `docs/journeyguard/REPO_AUDIT.md` and `docs/journeyguard/CONTRACTS.md`.
- *Tasks:* run the app locally; list existing tables and columns; locate the LiveKit agent, tool definitions, auth, dashboard routes and any mock hospital; hold one meeting to settle I1 to I13.
- *Dependencies:* repository access; teammates’ time.
- *Output:* audit document and signed-off contracts.
- *Done when:* each “assumed” item in this report is confirmed or has a named adapter.

**Phase 2: Database and journey state model**

- *Objective:* schema and state machine exist and are tested.
- *Files:* `backend/migrations/versions/jg_0001_schema.py` (the SQL from 7.2 through `op.execute`), `app/journeyguard/models.py`, `workflow/states.py`, `workflow/state_machine.py`, `seed/jg_seed.sql`.
- *Tasks:* migration; models; transition table and guards; seed data; UT-01 to UT-07.
- *Dependencies:* Phase 1 (I1).
- *Output:* clean database migrates and seeds.
- *Done when:* UT-01 to UT-07, IT-02, IT-03, IT-04 pass.

**Phase 3: JourneyGuard backend engine**

- *Objective:* the five behaviours work through the API.
- *Files:* `app/journeyguard/{routes,services,repositories,gateways,workers,schemas}/`, `deps/auth.py`, `uow.py`.
- *Tasks:* unit of work and repositories; event append with hash chain; booking, recovery, escalation and report services; Arq worker and sweeper; Redis publish; auth dependency; webhooks.
- *Dependencies:* Phase 2; I3, I4.
- *Output:* every endpoint in 10.2 except simulation.
- *Done when:* DB-01 to DB-04, ID-01 to ID-03, SR-01 to SR-07, RP-01 to RP-05, EM-01 to EM-06 pass.

**Phase 4: Mock hospital APIs** (start in parallel; build a first version before Phase 3 integration tests)

- *Objective:* an authoritative, breakable mock.
- *Files:* `app/mock_hospital/{app.py,routes.py,faults.py,webhooks.py}`, seed rows.
- *Tasks:* slots; appointments with `Idempotency-Key` and `client_ref`; lookup by `client_ref`; lab reports; fault middleware (UNAVAILABLE returns 503 before processing; RESPONSE\_LOST commits then withholds the response beyond the client timeout; SLOW); request log; signed report-ready sender; visit-completed trigger.
- *Dependencies:* I10.
- *Output:* mock reachable at `/mock-hospital/v1`.
- *Done when:* ID-02, FI-01 to FI-05 pass.

**Phase 5: Failure Simulation Lab frontend**

- *Objective:* a judge can run all five scenarios on the scripted channel.
- *Files:* `app/journeyguard/lab/*`, `components/lab/*`, `hooks/useRun.ts`, backend `simulation/*`, `routes/simulation.py`.
- *Tasks:* run setup, fault panel, live timeline, database panel, assertions; simulation service and snapshot endpoint.
- *Dependencies:* Phases 3 and 4.
- *Output:* section 9 flow end to end.
- *Done when:* each scenario shows all assertions green; FE-01 passes.

**Phase 6: Patient Journey Passport**

- *Objective:* patient-safe view of the same data.
- *Files:* `app/journey/[code]/page.tsx`, `components/passport/*`, `i18n/en.json`, `i18n/hi.json`.
- *Tasks:* stepper, cards, recovery notes, plain-language map, staff variant, stream hook.
- *Dependencies:* Phase 3.
- *Output:* Screen 3.
- *Done when:* FE-02 and FE-04 pass; a non-team member understands it without explanation.

**Phase 7: Staff recovery dashboard**

- *Objective:* staff see what happened, what the engine did, what is unresolved.
- *Files:* `app/staff/journeyguard/{overview,logs,journeys}/*`, `components/staff/*`.
- *Tasks:* overview counters, recovery logs table, escalation banner, task panel, journey drawer, takeover.
- *Dependencies:* Phase 3; main dashboard shell (I-owner).
- *Output:* Screens 1, 4, 5.
- *Done when:* FE-03 passes; escalation visible within the stream latency of the test run.

**Phase 8: Integration with the existing voice receptionist**

- *Objective:* the real voice flow runs through JourneyGuard.
- *Files:* the voice agent’s tool module (Prem’s repository path), LiveKit webhook forwarder, template renderer, identity hand-off.
- *Tasks:* implement 16.4; forward disconnect events; deliver templates and report `template-delivered`; connect the safety module; flag-guarded rollout.
- *Dependencies:* Phases 3 and 6; I5 to I8.
- *Output:* live-mode scenarios 1 and 5.
- *Done when:* the demo path passes in live mode, with scripted mode as fallback.

**Phase 9: Automated testing**

- *Objective:* all 51 cases in 14.2 run in CI.
- *Files:* `backend/tests/{unit,integration,db,e2e}/`, `frontend/tests/`, `.github/workflows/jg-ci.yml`.
- *Tasks:* wire Docker services in CI; implement metric queries; fill the results template with measured values only.
- *Dependencies:* all earlier phases.
- *Output:* a measured results table.
- *Done when:* every case passes or has a written, owned exception.

**Phase 10: Final demonstration and documentation**

- *Objective:* a rehearsed, reliable 2 to 3 minute demo.
- *Files:* `docs/journeyguard/README.md`, `RUNBOOK.md`, a labelled fallback recording.
- *Tasks:* feature freeze; three timed rehearsals; reset and pre-flight checklist (section 13); README with setup and architecture.
- *Dependencies:* Phases 5 to 9.
- *Output:* demo and documentation.
- *Done when:* three consecutive clean rehearsals within time.

## 18. Folder Structure

This extends the existing repository; do not move existing files. Paths assume `backend/` and `frontend/` roots and must be adjusted to the real layout found in Phase 1.

```text
backend/
  app/
    main.py                         # existing: add include_router(journeyguard_router) behind JG_ENABLED
    journeyguard/
      config.py                     # JG_* settings
      models.py  uow.py
      deps/       auth.py  services.py
      routes/     journeys.py appointments.py recovery.py escalations.py reports.py
                  simulation.py dashboard.py webhooks.py ws.py
      schemas/    journeys.py appointments.py escalations.py simulation.py errors.py
      services/   journey_mover.py booking_service.py recovery_service.py escalation_service.py
                  report_service.py simulation_service.py templates.py
      repositories/ journeys_repo.py requests_repo.py events_repo.py checkpoints_repo.py tasks_repo.py
                  recovery_repo.py escalations_repo.py reports_repo.py
      workflow/   states.py state_machine.py guards.py next_actions.py      # pure, no I/O
      gateways/   hospital_gateway.py mock_gateway.py main_adapter.py       # main_adapter is a stub until I2
      workers/    settings.py retry_worker.py sweeper.py report_watcher.py
                  escalation_timeout.py audit_verifier.py
      simulation/ scenarios.py faults.py assertions.py
      security/   redaction.py hashing.py signatures.py
    mock_hospital/ app.py routes.py faults.py webhooks.py seed.py          # shared mock; extend if one already exists
  migrations/versions/ jg_0001_schema.py jg_0002_demo_seed.py
  tests/ unit/ integration/ db/ e2e/ conftest.py
frontend/
  app/
    journeyguard/ layout.tsx page.tsx        # Screen 1 Overview
      lab/page.tsx                           # Screen 2
      logs/page.tsx                          # Screen 4
      staff/page.tsx                         # Screen 5 (can be mounted inside the main staff dashboard)
    journey/[code]/page.tsx                  # Screen 3 Passport (patient route)
  components/ lab/  passport/  staff/  ui/
  hooks/ useJourneyStream.ts useRun.ts useDbSnapshot.ts
  lib/ api.ts types.ts
  i18n/ en.json hi.json
  tests/
infra/ docker-compose.jg.yml
docs/journeyguard/ README.md RUNBOOK.md REPO_AUDIT.md CONTRACTS.md
```

## 19. Technical Dependencies

All free and open source. Nothing here adds a paid service; LiveKit is already in the team’s stack, so reuse the team’s existing LiveKit configuration (self-hosted dev server or the existing account) rather than creating a new one.

| Area | Packages |
| --- | --- |
| Backend runtime | fastapi, uvicorn, pydantic v2, httpx |
| Database | sqlalchemy 2 (asyncio), asyncpg, alembic |
| Jobs and coordination | redis (client), arq |
| Security and logging | pyjwt, structlog |
| LiveKit | livekit-api (server SDK: participant removal and webhook verification) |
| Backend tests | pytest, pytest-asyncio, respx, anyio |
| Frontend | next, react, typescript, tailwindcss, @tanstack/react-query |
| Frontend tests | vitest, @testing-library/react, msw, @axe-core/playwright, playwright |
| Infrastructure | Docker Compose with PostgreSQL 16 and Redis 7 only |

Pin versions to whatever the main repository already uses where they overlap. Code samples use `body.dict()` in one place; on Pydantic v2 write `body.model_dump()`.

**Sample environment (all values are development placeholders and tunable defaults, not measured figures)**

```bash
# backend/.env
DATABASE_URL=postgresql+asyncpg://jg_app:change_me@localhost:5432/hospital
SIM_DATABASE_URL=postgresql+asyncpg://jg_sim:change_me@localhost:5432/hospital
REDIS_URL=redis://localhost:6379/0
JG_ENABLED=true
JG_ENV=demo
JG_SIMULATION_ENABLED=true          # must be false outside demo
JG_JWT_SECRET=dev-only-change-me
JG_JWT_ALGORITHM=HS256
JG_WEBHOOK_HMAC_SECRET=dev-only-change-me
MOCK_HOSPITAL_BASE_URL=http://localhost:8000/mock-hospital/v1
JG_HOSPITAL_TIMEOUT_S=3
JG_RETRY_BASE_S=5
JG_RETRY_CAP_S=300
JG_RETRY_JITTER_S=3
JG_MAX_ATTEMPTS=5
JG_VERIFY_FIRST_DELAY_S=30           # demo: longer than the reconnect so the reconnect path reconciles
JG_REPORT_POLL_INTERVAL_S=15
ESCALATION_ACK_TIMEOUT_S=30          # placeholder; real value comes from hospital policy
LIVEKIT_URL=...                      # reuse the team values
LIVEKIT_API_KEY=...
LIVEKIT_API_SECRET=...

# frontend/.env.local
NEXT_PUBLIC_API_BASE=http://localhost:8000/api/jg/v1
NEXT_PUBLIC_WS_BASE=ws://localhost:8000
```

**Database roles (least privilege)**

```sql
CREATE ROLE jg_app LOGIN PASSWORD 'change_me';
GRANT USAGE ON SCHEMA journeyguard TO jg_app;
GRANT SELECT, INSERT, UPDATE ON ALL TABLES IN SCHEMA journeyguard TO jg_app;
REVOKE UPDATE, DELETE ON journeyguard.journey_events FROM jg_app;
GRANT SELECT ON public.patients TO jg_app;                       -- read only on main-project data

CREATE ROLE jg_sim LOGIN PASSWORD 'change_me';                   -- simulator
GRANT USAGE ON SCHEMA journeyguard, mock_hospital TO jg_sim;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA mock_hospital TO jg_sim;
GRANT SELECT, INSERT, UPDATE ON journeyguard.simulation_runs TO jg_sim;
GRANT INSERT ON journeyguard.journey_events TO jg_sim;           -- audit entries only
-- no grants on public tables other than none: the simulator cannot touch main-project data
```

**Local setup**

1. `docker compose -f infra/docker-compose.jg.yml up -d` (PostgreSQL and Redis).
2. Create a virtual environment and install backend requirements.
3. `alembic upgrade head` (includes the JourneyGuard revisions), then `python -m app.mock_hospital.seed`.
4. `uvicorn app.main:app --reload` in one terminal.
5. `arq app.journeyguard.workers.settings.WorkerSettings` in another.
6. `npm install && npm run dev` in `frontend/`.
7. Open `/journeyguard/lab`, choose the synthetic journey for `PAT-1001`, pick a scenario, press Start.

## 20. Definition of Done

JourneyGuard is done when all of the following are true and checked off by someone other than the author:

- [ ] All five scenarios run from the Lab on the scripted channel, with every assertion in 9.5 green and readable in plain language.
- [ ] Guarantees G1 to G4 each have a passing automated test (IT-02, DB-01 and ID-01, FI-02 and SR-02, EM-01 and EM-02).
- [ ] No code path can set a request CONFIRMED or announce a confirmation template without verification evidence; the database CHECK is in place.
- [ ] Idempotency holds under concurrency (DB-01) against a real PostgreSQL.
- [ ] Audit events are append-only and the hash-chain verifier runs.
- [ ] Only synthetic data exists in the environment; the simulator cannot target anything else.
- [ ] Integration contracts I1 to I13 are written down, and the voice agent’s booking path goes through JourneyGuard behind the flag.
- [ ] Passport shows plain-language status for patients; the five screens pass the accessibility checks in FE-02.
- [ ] The 51 tests in 14.2 pass, or each exception is documented with an owner; the results table contains measured values only.
- [ ] Three consecutive timed rehearsals of the demo finish within 3 minutes, with the fallback plan tested.
- [ ] Every item in the demo and on slides is labelled working, mocked or future honestly; no unmeasured number is presented as a result.

## 21. Risks, Limitations and Future Enhancements

### 21.1 Risks

| Risk | Impact | Mitigation |
| --- | --- | --- |
| The real repository differs from the assumptions here | Rework of foreign keys, adapters | Phase 1 audit; adapter and gateway interfaces |
| Live LiveKit drop or webhook is unreliable on demo day | Broken centrepiece | Scripted channel uses identical endpoints; heartbeat plus sweeper as detection backup; labelled fallback recording |
| A real hospital API does not define what its failures mean | Wrong retry or false “not booked” | Classify anything after the request was sent as Unknown; always reconcile first |
| Scope grows beyond what the team can test | Many shaky features | Cut line in section 17; five tested scenarios first |
| Subtle concurrency bugs | Duplicate bookings | Real PostgreSQL tests (DB-01 to DB-04), constraints as the last line of defence |
| Redis data loss | Lost retries | PostgreSQL is the source of truth; sweeper rebuilds the queue |
| Keyword fallback mistaken for clinical detection | Unsafe claims | Wording in sections 9 and 15; escalate on uncertainty |
| Hindi templates are awkward or wrong | Patient confusion | Native-speaker review before showing Hindi |
| Survey statistics (for example the 7% abandonment figure) are unverified | Credibility | Check the sources before quoting, or omit |
| Demo overruns | Lost impact | Three timed rehearsals; the 11 beats can drop to 8 by merging beats 5 and 6 and cutting the optional 409 demonstration |

### 21.2 Limitations of the prototype

Authentication is development-grade; hospital, lab, SMS and nurse transfer are mocked; there is no real telephony or payments; the hash chain is tamper-evident, not tamper-proof; rescheduling and cancellation flows are minimal; one hospital and one time zone are assumed; redaction is best-effort; nothing here is clinically validated.

### 21.3 Future enhancements **\[FUTURE\]**

Integration with a real hospital information system through standard appointment and lab-result interfaces; real SMS and WhatsApp; entity-based redaction; clinically reviewed risk detection owned by the safety module; a transactional outbox for exactly-once event delivery; write-once audit storage; per-hospital policy configuration (fallbacks, deadlines, remote versus in-person rules); waitlist and cancellation re-offers built on the same idempotent pipeline; a caregiver self-service consent flow; service-level objectives with real monitoring.

### 21.4 Corrections and consistency notes for the team

These are known mismatches between sections of this document. Apply them when copying text into the repository; the section named is the one to change.

1. **14.2 heading** says 42 cases; the table lists **51** (Phase 9 and section 20 use 51, which is correct).
2. **7.1 simulator role:** the sentence says the simulator can write only `fault_config` and `simulation_runs`. The accurate scope is the grants in section 19: write access to `mock_hospital.*` (needed to hold lab reports and to reset), `journeyguard.simulation_runs`, and insert-only audit events; nothing in main-project tables.
3. **9.3 Scenario 1, persisted state:** for the demo’s *After submit* drop the lab arms `RESPONSE_LOST` as well, so before the journey becomes INTERRUPTED it passes through `PENDING_VERIFICATION` and `resume_state` is `PENDING_VERIFICATION`. The `APPOINTMENT_PROCESSING` resume state in that table applies to a drop while the hospital call is still in flight.
4. **10.5 `apply_outcome`:** replace `j.state != 'ESCALATED'` with `j.state in MOVABLE` (rule R-APPLY, 12.5), and resolve the `SLOT_TAKEN` placeholder with the team.
5. **8.6 `GUARDS`:** add `('FOLLOW_UP_PENDING', 'FOLLOW_UP_SCHEDULED'): g_confirm`.
6. **10.2 catalogue:** add the four endpoints listed after 16.3.
7. **Pydantic v2:** `.dict()` becomes `.model_dump()`.
8. **Survey demo order and wording:** the survey’s 90-second demo says “Your appointment is set” before the failure and runs the emergency before the report. This blueprint follows the master prompt’s order and never announces a booking before verification; do not reuse the survey’s original wording on stage.
9. **Survey metrics:** the survey’s emergency metric says “no misses, no false alarms”. That cannot be promised; this blueprint measures the JourneyGuard escalation path separately from detection and tracks false alarms as a reported number.

*Core message for the pitch:* **Do not build another AI receptionist. Build the hospital receptionist that knows how to recover when everything goes wrong.**
