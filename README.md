# Anemonautas — Open Energy Engineering

An open engineering and research project on software, mathematics and electricity markets, with a focus on Spain and France.

Maintained by [Anemonautas](https://anemonautas.com/).

## About

This repository documents our ongoing work to develop expertise in electricity systems and energy software engineering.

We study how electricity is generated, transported, traded and balanced, and how software can support the people operating these systems. We translate what we learn into technical notes, mathematical models, experiments and tested implementations.

The repository is public from its inception. Anyone is welcome to explore the work, reproduce experiments, report mistakes or contribute.

**Status:** early development. The curriculum below defines the intended scope. Modules and projects will be published progressively.

## Scope

- Electricity systems, generation, storage and flexibility.
- European electricity markets, with particular attention to Spain and France.
- Energy economics, portfolio management and risk.
- Energy data engineering, forecasting and statistical evaluation.
- Mathematical optimisation and operational decision support.
- Industrial software, system integration and reliability.

Gas, hydrogen and carbon markets may become additional research areas in the future.

## Curriculum

The initial programme is designed around an estimated 240 hours of study and practical engineering.

| Module | Topics | Hours | Status |
| --- | --- | ---: | --- |
| 01. Electrical systems | AC systems, three-phase power, frequency, voltage, losses, power flow and stability | 24 | Planned |
| 02. Generation, storage and flexibility | Generation technologies, operational constraints, batteries and demand flexibility | 16 | Planned |
| 03. European electricity markets | Day-ahead and intraday trading, market coupling, balance and ancillary services | 20 | Planned |
| 04. Spanish electricity market | OMIE, Red Eléctrica, CNMC, market operation, imbalance settlement and regulation | 20 | Planned |
| 05. French electricity market | RTE, Enedis, CRE, EPEX SPOT, balancing, capacity and regulation | 20 | Planned |
| 06. Energy economics and risk | Retail and generation economics, portfolios, hedging and financial exposure | 20 | Planned |
| 07. Energy data engineering | Time series, telemetry, market data, provenance, quality and reconciliation | 20 | Planned |
| 08. Industrial software and operations | SCADA, EMS, BMS, industrial protocols, state estimation and alarms | 20 | Planned |
| 09. Statistics and forecasting | Demand, renewable generation, pricing, temporal validation and economic evaluation | 24 | Planned |
| 10. Operations research and optimisation | LP, MILP, economic dispatch, unit commitment, storage and robust optimisation | 24 | Planned |
| 11. Energy software reliability | Critical systems, safety constraints, observability, testing and industrial cybersecurity | 16 | Planned |
| 12. Integrated project | Economic operation of an energy portfolio in Spain and France | 16 | Planned |
| **Total** | | **240** | |

The programme will evolve as we identify gaps, test assumptions and learn from other practitioners.

## Planned projects

- Electrical network simulator.
- Spanish and French imbalance settlement engines.
- Economic evaluation of electricity demand forecasts.
- Battery storage optimiser.
- Industrial telemetry diagnostics.
- Energy portfolio operation simulator.

These are planned engineering exercises, not production-ready solutions. Each project will identify its modelling assumptions, applicable market rules and limitations.

## Repository structure

The intended structure is:

```text
open-energy-engineering/
├── README.md
├── curriculum/
├── modules/
├── projects/
├── datasets/
├── glossary/
├── resources/
└── references/
```

A module may contain technical notes, references, exercises and their solutions, source code, tests and reproducible experiments.

The core notes will use English where practical, with Spanish and French terminology for national market concepts.

## Research and engineering standards

- Cite primary sources and record the versions and dates of applicable market rules.
- Distinguish observed data, assumptions, simulations and validated results.
- Record dataset provenance, units, time zones, publication times and revisions.
- Use Python and `uv` for reproducible environments, where appropriate.
- Test numerical examples, physical invariants, edge cases and regression scenarios with automated tests.
- Document unsuccessful experiments and unresolved questions.
- Avoid publishing confidential client information or data without permission.

## Core references

### Open courses and knowledge

- [Data Science for Energy System Modelling — Fabian Neumann, TU Berlin](https://fneum.github.io/data-science-for-esm/)
- [Open Electricity Economics](https://open-electricity-economics.org/)
- [Quantitative Energy Economics — Anthony Papavasiliou](https://ap-rg.eu/courses/quantitative-energy-economics-linma-2415/)
- [Open Power Systems Planning Models — Andrés Ramos, Comillas](https://pascua.iit.comillas.edu/aramos/openmodels.htm)
- [Open Energy Modelling Initiative — learning materials](https://wiki.openmod-initiative.org/wiki/Learning_materials)

### Open-source engineering

- [PyPSA](https://pypsa.org/) and [PyPSA-Eur](https://github.com/PyPSA/pypsa-eur)
- [pandapower](https://www.pandapower.org/)
- [Grid2Op](https://opensource.rte-france.com/projects/grid2op)
- [ASSUME](https://assume.readthedocs.io/en/latest/)
- [PowSyBl](https://opensource.rte-france.com/projects/powsybl)
- [LF Energy](https://lfenergy.org/)

### Market rules and data

- **Spain:** [Red Eléctrica](https://www.ree.es/), [ESIOS](https://www.esios.ree.es/), [OMIE](https://www.omie.es/), [CNMC](https://www.cnmc.es/).
- **France:** [RTE](https://www.services-rte.com/), [CRE](https://www.cre.fr/), [Enedis](https://www.enedis.fr/).
- **Europe:** [ENTSO-E Transparency Platform](https://transparency.entsoe.eu/), [ACER](https://www.acer.europa.eu/).

## Contributing

Contributions are welcome from anyone interested in energy systems, software or applied mathematics.

Useful contributions include:

- Corrections to technical explanations or market rules.
- References, worked examples and reproducible experiments.
- Code improvements, tests and independent validation.
- Perspectives from industry practitioners.

Open an issue or submit a pull request. Please cite relevant sources, identify assumptions and include tests for changes to computational results.

Content is identified as `planned`, `draft`, `reproducible` or `reviewed`. Review status refers to a documented review and is not a certification.

## Licensing

The intended licensing policy is MIT for original source code and CC BY 4.0 for original documentation. The corresponding license files will be added to the repository.

Third-party software, publications and datasets retain their respective licenses and terms of use.

## About Anemonautas

[Anemonautas](https://anemonautas.com/) is an engineering company working with software, applied mathematics and data. This repository is a public record of our exploration of the energy sector.
