# Agent Workflow Architecture

> A solo developer's working architecture for collaborating with autonomous coding agents (e.g. Claude Code). Built from roughly 150 hours of experiments and codified through ~65 rules, 9 strategy principles, and a numbered list of named failure patterns.
>
> This is an architecture sketch, not a tutorial. It shows *what* the loop looks like once you have made most of the mistakes; whether the same shape fits your work is a separate question.

## Three layers

```
┌─────────────────────────────────┐
│  L1  decide-mode (entry gates)  │
├─────────────────────────────────┤
│  L2  do-work (7-phase pipeline) │
├─────────────────────────────────┤
│  L3  learn-loop (3-tier corpus) │
└─────────────────────────────────┘
```

---

## L1. Entry Gates (5 gates, top-down)

```
┌──────────────────────────────────────────────────┐
│ trivial-gate (6 YES/NO criteria)                 │
│   → bypass full pipeline  vs  enter it           │
├──────────────────────────────────────────────────┤
│ experiment vs product                            │
│   "let's try / play with X"   = sandbox mode     │
│   "make / ship / give to users" = product mode   │
│   sandbox mode is immune to ship-to-stranger     │
│   gates — 0 outcome is a valid sandbox state     │
├──────────────────────────────────────────────────┤
│ substantive vs procedural autonomy               │
│   shape / differentiation / posture → must ask   │
│   skill handoff / continuation → autonomy ok     │
├──────────────────────────────────────────────────┤
│ short "restart" reply signal                     │
│   user says "restart / redo" tersely →           │
│   1-2 sentences to realign before acting         │
├──────────────────────────────────────────────────┤
│ P-15 trigger (high-level direction squash)       │
│   high-level direction + no shape specified →    │
│   must list ≥3 real forks (incl "don't do it")   │
└──────────────────────────────────────────────────┘
```

---

## L2. Execution Pipeline (7 phases)

```
P0  trivial-gate ──────► if bypass, just do it
                          else continue

P1  Frame / decide
    ├─ default recommendation > listing N options
    ├─ DECISIONS.md (subject + lens + temptation list)
    ├─ ask user for refs (visual work: 2-3 concrete)
    ├─ PRD-locked scope (no scope creep mid-build)
    └─ private-by-default for any external surface

P2  Learn / research (if needed)
    ├─ 1 subagent per source, in parallel
    ├─ corpus precheck before ≥3 parallel subagents
    ├─ case studies: ≥2 sources + cite URL
    ├─ ≥3 vertical diversity (no clustered domain)
    ├─ explicit deployment floor (OS / browser ver)
    └─ ≤500-word digest back to main session
       (don't pollute main context with raw fetches)

P3  Execute
    ├─ autonomous-default for routine local work
    ├─ subagent writing ≥150 lines markdown:
    │     Write skeleton, then Edit per-section
    │     (prevents socket-error mid-stream)
    ├─ fix subagents: limit scope explicitly
    │     (don't replace the whole color family)
    ├─ Ralph-loop iteration as default
    │     (PROMPT.md + TODO.md + LOOP-LOG.md)
    └─ sideload (PlayCover / Wine / VM) before rewriting

P4  Verify
    ├─ main session distrusts self-attestation
    │     "build passes ≠ feature works"
    ├─ reviewer write-first protocol
    │     (must Write file, then return digest)
    ├─ main session ls/grep to verify landed files
    ├─ ≥5 parallel reviewers for big refactors
    ├─ functional regression: puppeteer / real-API /
    │     ffmpeg + Read for visual / data verify
    └─ audit findings distrusted (~1/3 false alarms)

P5  Synthesize + cross-cutting
    ├─ ≥3 subagents converging on same finding
    │     → promote to cross-cutting, not just dedup
    ├─ subject lock re-check (subject ≠ lens)
    └─ root cause over surface tweaks

P6  Two-layer quality gate
    ├─ Subproject review (per child) — 4 sections:
    │     delivery / verification / caveats / input
    └─ Formal retro (whole) — 4 questions:
          done right / done wrong /
          new failure mode / new rule
          + ❌ reconciliation table

P7  Memory deposit
    ├─ 4 memory types: user / feedback / project / ref
    ├─ MEMORY.md index, one line ≤200 chars
    ├─ knowledge corpus (long-lived, cross-session)
    └─ persona update (failure patterns / strategy)
```

---

## L3. Sedimentation Loop (3-tier corpus)

```
                  ┌──────────────────────────────────┐
                  │  current session                 │
                  └──────────────┬───────────────────┘
       retrieve                  │              append-only learning
       before non-routine work   │
                ▼                ▼
┌────────────────────────────────────────────────────┐
│ MEMORY.md (auto-memory index)                       │
│   feedback_*.md  — rules                            │
│   project_*.md   — project state                    │
│   reference_*.md — external pointers                │
│   user_*.md      — user profile / standards         │
├────────────────────────────────────────────────────┤
│ persona/ (9 files)                                  │
│   identity / principles / strategy /                │
│   failure-patterns (numbered P-01..P-N) /           │
│   product-bar Q1-Q4 / verification-habits /         │
│   learning-protocol / growth-journal /              │
│   why-workflow-exists                               │
├────────────────────────────────────────────────────┤
│ knowledge/ (domain-organized notes)                 │
│   aesthetics/ (canon / teardowns / ui-decisions)    │
│   ui-design / llm-api / desktop-os / web /          │
│   market / cli / workflows                          │
│                                                     │
│ search.sh — unified retrieval across all 3 tiers    │
└────────────────────────────────────────────────────┘
```

---

## Core reflexes (cross-phase)

| Reflex | Trigger | Action |
|---|---|---|
| **P-15** | high-level direction + no shape specified | list ≥3 real forks (include "don't do it" or "reverse direction") |
| **no reflexive apology** | user says "wrong" | distinguish factual error / preference divergence / user misjudgment; verify before conceding |
| **no proactive dogfood** | a new rule just landed | don't propose to test or apply it preemptively; wait for real trigger |
| **default recommendation** | offering user choices | one pick + data ground + own the wrong-call + calibrate unknowns |
| **short rebuild = realign** | user tersely says "redo" | 1-2 sentences to realign, don't fall back to last default |
| **experiment mode = no ship gate** | sandbox phase reviewer | don't apply ship-to-stranger / N-day ship as a gate |
| **root cause over surface** | user says "no change" | enumerate structural categories you have not touched |

---

## Cross-phase guard families (multi-rule clusters)

- **Visual Reference family** (5 rules) — ground design in real references / ask user for refs before inferring / reference vs implementation-path disambiguation / don't lock down with rigid template / sanitize brand strings on reuse
- **Self-attestation distrust family** (6 rules) — visual verification limit / scene workflow / subagent screenshot self-verify / VLM finding skepticism / audit finding skepticism / real-API persona smoke / audio-visual sync data verify
- **Subagent fan-out family** (≥10 rules) — learning-via-subagent / corpus precheck / incremental save / case-study source floor / vertical diversity / deployment floor / agent retry narrow scope / reviewer write-first / fix scope limit

---

## Known gaps (live debt)

| # | Gap | State |
|---|---|---|
| C2 | Rule promotion rate vs activation rate decoupled (rules keep growing, behavior change does not match) | Retirement-SOP candidate not executed |
| C3 | P-15 母条 keeps spawning child rules instead of getting a real fix | Trigger-rule candidate not executed |
| C4 | MEMORY.md index size overflowing warning limit | Archived-entry pruning done; family merges not executed |
| —  | "Wall rules": strategy principles that have never blocked a single project | Not pruned or rewritten |

---

## Caveats

- **This is a single person's working architecture.** Most of the rules came from a specific failure, then survived because they kept being useful. They are not universal best practices.
- **Sandbox / experimental mode is a first-class state.** A solo dev's workflow with 0 shipped outcomes is not a broken pipeline — it's the experimental mode working as intended. The gates above explicitly de-fang ship-to-stranger framings during this mode.
- **Memory is debt.** Rules accumulate fast (the snapshot here grew from roughly 45 to 65 rules over a single week). Without a retirement SOP, the corpus stops helping. The "known gaps" table above is the unpaid bill.

---

## License

CC0 1.0 Universal — no rights reserved. Steal, fork, ignore, mock, or use whole. No attribution required.

---

*Snapshot 2026-05-24. Architecture may have drifted since.*
