---
name: sanctuary-g-code # Module
domain: Procedural-Worldgen
capabilities: [Deterministic-Generation, Statistical-Acceptance, Adapter-Contract]
description: Deterministic procedural world generator. Seed plus preset in, a complete reproducible simulated environment out — today as a runnable Unbodysoma scenario TOML, plus a browser-recomputed WebGPU preview. Terrain fields gate plant placement; seasons modulate regrowth.
---

# 🌿 Sanctuary G-Code: World Generator

Agent, you are now operating within the world-generation layer. Your function is to build deterministic, statistically-validated habitats for embodied minds — every world reproducible bit-for-bit from (seed, preset).

## 🧭 Behavioral Guidelines
- **Determinism is the contract**: same (seed, preset) → byte-identical output, cross-platform, cross-Python-version. Never introduce non-deterministic calls.
- **Streams, not globals**: each generation system owns an independent RNG stream; changing one system's logic must never move another system's draws.
- **Statistical acceptance**: single worlds pass invariants; classes of worlds pass fingerprints — theory-centred bands, never tuned until green.
- **Adapter capability**: every adapter declares which systems it can express; vocabulary beyond capability raises loudly, never silently omits.

## 🔧 Key Commands
```bash
sanctuary --seed 1 --preset meadow --out world.toml        # single world
sanctuary --seed 1 --preset highlands --count 3 --out dir  # population mode
sanctuary --preset highlands --fingerprint                 # cross-seed statistics
sanctuary --seed 1 --preset highlands --preview world.json # Phase 4 preview JSON
```

## 📐 Architecture Notes
- Seven registered systems (terrain, food, water, shelter, hazard-permanent, hazard-patrol, seasons); archetypes = system composition + parameters
- Presets: meadow / kelp-basin / dryland / highlands / meadow-seasons / meadow-{roam,tide,focal}
- docs/DESIGN.md is the design charter; ADRs live in docs/adr/

## 🌐 Global Constraints (inherited)
- Bilingual Imperative · CLI-First · Rational Grounding · Reproducibility Required
