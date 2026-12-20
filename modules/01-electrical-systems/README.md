# 01 · Electrical systems

**Draft · 24 hours** including diagnostics, revision and modelling. Start with [diagnostic 1](exercises/01-three-phase.md). Attempt each diagnostic before studying its block. Record questions in the [progress log](notes/progress.md) and consult the [reading guide](references.md) during review.

[Spanish–English glossary · Glosario español–inglés](../../glossary/01-electrical-systems.md)

| Block | Hours | Learning goal | Diagnostic |
| --- | ---: | --- | --- |
| AC circuits and complex numbers | 3 | Move between sinusoidal signals, RMS phasors and complex impedance. Explain phase and conjugation. | 1 above |
| Three-phase systems and power | 4 | Distinguish line and phase quantities, reconcile active, reactive and apparent power, and integrate metered power over time. | [2 · PV self-consumption](exercises/02-pv.md) |
| Transmission, transformers and losses | 4 | Refer impedances across a transformer and estimate conductor and transformer losses at different loads. | |
| Frequency, voltage and stability | 4 | Interpret local and system measurements and distinguish steady operating limits from dynamic stability. | [3 · Event diagnosis](exercises/03-events.md) |
| Power flow, congestion and N-1 | 4 | Specify buses and branches, interpret flows and check limits after individual outages. | [4 · Outages](exercises/04-outages.md) |
| Numerical modelling with pandapower | 5 | Build a small AC network, check convergence and power balance, and compare base and outage cases with hand estimates. Explain discrepancies. | |

## Conventions and tools

All diagnostic data are synthetic. Use RMS AC quantities and total three-phase powers unless stated otherwise. At a load, positive P (kW) denotes consumption and positive Q (kvar) denotes inductive absorption. Report apparent power in kVA. State branch directions and document any conversion to software conventions.

From the repository root run `uv sync --locked --group electrical`. After validated implementations have tests, run `uv run --locked --group electrical pytest modules/01-electrical-systems/tests`. The source and test directories start empty.
