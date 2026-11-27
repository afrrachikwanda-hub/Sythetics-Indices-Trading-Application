# Deriv Synthetic Nexus v1.5.0 — Adaptive Shadow Research Build

This build is the next research stage after the supplied 3.5-week v1.4.5 run. It keeps the read-only Deriv public-data architecture but adds a larger, less selection-biased research layer and a recoverable self-critical gate.

## What changed in v1.5

- **Temporary, recoverable strategy suspension:** four consecutive signal losses trigger a cooldown instead of a permanent ban. Shadow outcomes continue to be recorded during the cooldown; recovery returns through DEGRADED/PROBATION rather than silently freezing the strategy forever.
- **Shadow candidate research:** strong candidate strategies are recorded even when the strict signal gate rejects them. Their future outcomes feed calibration and strategy-health research, but they are never presented as executable signals.
- **Decision audit trail:** each material WAIT/BLOCKED/RESEARCH_ONLY/QUALIFIED decision records its primary reason and gate state so silent periods are explainable.
- **Duration research:** multiple horizons are evaluated from shadow observations and actual signal outcomes. Duration selection is no longer learned only from emitted signals.
- **Direction-aware calibration:** UP/CALL and DOWN/PUT evidence are separated in the probability buckets.
- **Graded Volatility scoring:** Range mean reversion no longer collapses to a repeated 100/100 when all bonus conditions align.
- **Step research enhancement:** Step-specific stepiness, range and directional-continuation evidence are recorded more often as research candidates without forcing them into production status.
- **Options proposal fallback:** when a duration is not offered for a symbol, the public proposal layer can probe another configured duration instead of treating the entire quote request as dead. The model horizon and quoted duration remain separate.
- **Digit telemetry:** the final digit of captured ticks is stored for future Digit Options research. No digit strategy is enabled by this build.
- **Tick durability:** buffered tick writes flush by size or time and on shutdown.
- **Research dashboard:** GUI counters now include Shadow Resolved and Blocked/WAIT decisions, and the monitor shows the latest decision reason.

## Current strict signal gates

The v1.4 selectivity thresholds remain frozen for the research window:

- Data quality >= 90
- Setup Quality >= 78
- Final selectivity score >= 78
- Stable regime required
- Strategy agreement gap >= 10
- Opposing strategy score < 62
- Conservative empirical probability >= 72% once mature
- Probability edge >= +3 percentage points once a live quote exists
- Duration evidence >= 30 resolved observations for empirical selection
- Strategy health must not be SUSPENDED
- Positive expected value where a valid quote and calibrated probability are available

A research candidate may appear before all empirical gates mature, but it is labelled **RESEARCH ONLY — NOT EXECUTABLE**.

## Data collected

The main research database remains:

`data/synthetic_research.db`

New v1.5 tables:

- `shadow_observations`
- `decision_audits`

The existing database is migrated in place. **Keep the existing database when upgrading.** Do not replace it with a blank copy.

Exports now also include the two new tables.

## Silent-period diagnosis from the supplied v1.4.5 run

The supplied database contained 9,767,555 ticks and 120,272 evaluations across the period, even on dates with zero signals. The dominant signal-gap cause was a permanent four-loss suspension with no recovery path. v1.5 replaces that dead-end state with temporary suspension plus shadow-based recovery, and records the exact decision reason so a quiet day can be diagnosed from the GUI.

## Safety / execution

This project remains research-only and read-only. It does not authorize an account and does not buy or sell contracts.

## Run

1. Extract the ZIP to a writable folder.
2. Use `run_windows.bat` or run `python main.py` with Python 3.11+.
3. Keep your existing `data/synthetic_research.db`.
4. Watch the top counters: **TICKS**, **SHADOW RESOLVED**, **BLOCKED**, **SIGNALS**.
5. Use Research Lab → Export to preserve snapshots after the collection window.
