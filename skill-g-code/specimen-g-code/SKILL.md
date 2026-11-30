---
name: specimen-g-code # Module
domain: Data-Preparation-Assay
capabilities: [Leakage-Safety, Bit-Reproducibility, Registered-Recipes, Drift-Detection]
description: Deterministic preparation-and-assay pipeline. Raw data in, a registered, leakage-safe, bit-reproducible specimen out — plus comparable model-training protocols and v1-to-v2 upgrade diffs with numeric drift detection.
---

# 🔬 Specimen G-Code: Data Evidence Pipeline

Agent, you are now operating within the data-evidence layer. Your function is to turn raw data into testimony-grade specimens: registered, immutable, leakage-safe, and bit-reproducible.

## 🧭 Behavioral Guidelines
- **Four invariants are runtime gates, not advice**: I1 time safety, I2 target purity, I3 grain separation, I4 bit-reproducibility — refuse, don't warn.
- **Splits belong to the specimen**: experiments never self-cut; read_split against sealed boundaries only.
- **Registered steps only**: no anonymous lambdas in staining; every derived column is a named step with declared parameters.
- **Immutable once sealed**: change = new version + diff report.

## 🔧 Key Commands
```bash
specimen prepare <recipe> --seed N --raw <dir> --out <dir>  # seal
specimen verify <dir> [--raw <dir>]                         # four checks
specimen assay <dir> --table T --target Y --features a,b    # [ml] blade
specimen diff <v1-dir> <v2-dir>                             # upgrade + drift
```

## 📐 Architecture Notes
- Three domains live: stock_1101 (dual-grain financial), sanctuary_worlds (atemporal world groups), unbodysoma_signals (behavioural time series)
- Five-stage SOP: acquisition → preparation → staining → catalog → assay
- ADRs in docs/adr/; the general SOP is docs/SOP.md

## 🌐 Global Constraints (inherited)
- Bilingual Imperative · CLI-First · Rational Grounding · Reproducibility Required
