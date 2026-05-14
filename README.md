# Bchan Agent Ops Stack

One human. Many agents. Many sessions. Many devices. One shared work desk.

This stack is for people who work with coding agents across laptops, desktops, tablets, phones, terminals, IDEs, and background workers. The goal is simple: keep work visible, bounded, and recoverable when attention, devices, and sessions keep moving.

## The Stack

```text
1. /sample-output
   "Explain the project so Bchan can see it."
   -> target, ASCII map, before/after, next 2 moves

2. /podium
   "Put the finish line on stage."
   -> sample artifact, done artifact, filename that explains success

3. /tray
   "Where is the work right now?"
   -> active / blocked / done, owner, artifact, next action

4. /boring-tray
   "Which work can the background worker safely chew alone?"
   -> background_safe vs foreground vs blocked

5. /leash
   "How far can the background worker run before it must stop?"
   -> tool policy, budget cap, runtime cap, proof log, stop rules

6. /btray
   "What needs human judgment, after agent prep?"
   -> sample output, exact human decision, max 2 asks

7. /heartbeat
   "Chew one approved boring-safe bite, then show proof."
   -> run 1 safe task, write log, update tray, stop
```

## The Whole Thing

```text
/sample-output  = make the fog visible
/podium         = make done visible
/tray           = make WIP visible
/boring-tray    = make safe solo work visible
/leash          = make limits visible
/btray          = make human judgment visible
/heartbeat      = make the background worker prove it can work alone
```

## System Map

```text
SKILLS
  /sample-output   understand the project
  /podium          understand the finish line
  /boring-tray     sort safe solo work from foreground work
  /leash           set limits before solo work
  /btray           prepare foreground decisions for the human

STATE
  /tray            shared work desk: active / blocked / done

COMMANDS
  /ttys            graceful handoff before a context switch
  /uber            emergency dump before an abrupt laptop close
  /sleepnow        low-energy shutdown with recoverable state
  /heartbeat       run one leashed safe task and report proof
```

## Bchan Terms vs Agent Ops Terms

```text
Bchan term             Common agent ops term
──────────────────     ─────────────────────────────
background shift       Scheduled task + background task
boring tray            task queue + policy layer
leash                  standing order / tool policy / caps
heartbeat              periodic check / proof-of-life run
ttys / uber            hooks or slash commands
tray                   task ledger / background task records
btray                  human-in-the-loop review queue
```

Use the cute names when operating the system. Use the ops terms when explaining it to engineers.

## Flow

```text
Human unavailable
      |
      v
background worker reads /tray
      |
      v
find rows with run_mode=background_safe
      |
      v
verify /leash exists
      |
      v
pick max 1 row
      |
      v
run bounded task
      |
      v
write proof log
      |
      v
update /tray
      |
      v
stop
```

## Run Modes

```text
background_safe
  Low-risk, bounded, reversible work.
  The background worker may run it only with a leash.

foreground
  Work that needs human judgment, taste, approval, final send, or final click.
  Move it to /btray and bring the smallest concrete decision.

blocked
  Work nobody should touch until a missing source, decision, or permission exists.
```

## The Leash Formula

```text
background staff allowed =
  boring-safe task
  + explicit tool policy
  + budget cap
  + runtime cap
  + proof log
  + stop-on-uncertainty
```

Without a leash, a tiny background task can become an unbounded loop. With a leash, the worker spends a fixed budget, writes proof, updates state, and stops.

Example:

```json
{
  "id": "classify_jobs_heartbeat",
  "run_mode": "background_safe",
  "tool_policy": "classify_jobs_background_v1",
  "max_cost_usd": 0.10,
  "max_runtime_min": 10,
  "max_records": 3,
  "proof_log": "tray/logs/classify_jobs_heartbeat_YYYYMMDD_HHMM.md",
  "on_uncertainty": "stop_and_log"
}
```

Policy:

```text
classify_jobs_background_v1

Allowed:
  - classify existing queued records
  - max_records=3
  - max_cost_usd=0.10
  - max_runtime=10min
  - write proof log
  - update tray row

Forbidden:
  - browser
  - email
  - form submission
  - schema changes
  - rubric changes
  - unbounded loops
  - spending past the cap
```

## Tray Row

```json
{
  "id": "scoring_gate_001",
  "owner": "agent",
  "status": "active",
  "run_mode": "foreground",
  "work_item": "raise scoring gate after before/after sample",
  "artifact": "src/scoring.py",
  "checkpoint": "smoke test shows current gate is too loose",
  "next": "show before/after output, then ask for threshold decision",
  "updated_at": "2026-05-14T12:45:00-07:00"
}
```

## Btray Row

```json
{
  "id": "outreach_claim_review",
  "run_mode": "foreground",
  "owner": "human+agent",
  "work_item": "approve external outreach claims",
  "artifact": "agent/outreach.md",
  "sample_output": "podium/outreach/sample_claim_review.md",
  "agent_prep": "agent categorized claims as approved, needs review, or forbidden",
  "human_decision": "approve / soften / forbid two claims",
  "next": "update claim policy, then draft outreach"
}
```

## Cute Version

```text
/sample-output  = flashlight
/podium         = finish-line trophy
/tray           = work desk
/boring-tray    = safe snack pile
/leash          = budget collar
/btray          = tasting spoon
/heartbeat      = one bite, show crumbs, stop
```

## Sticky Line

```text
Podium shows what done looks like.
Tray shows where the work is.
Boring tray shows what can run alone.
Leash says how far it may run.
Btray keeps human judgment small.
Heartbeat proves the system works without turning it loose.
```

## Why This Exists

Most agent workflows fail in the gap between "the AI had a plan" and "the human can still tell what happened."

This stack keeps that gap small:

```text
visible goal
visible artifact
visible state
visible safety boundary
visible proof
```

No heroic memory required. No mystery background worker. No "trust me, I did things."
