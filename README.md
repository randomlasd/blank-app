# Checking "Over-Unity" Claims Against Thermodynamics

A simulation-based test of a claim pattern that shows up constantly in "free energy" and zero-point-energy content: devices claimed to produce more usable energy than they take in.

## The claim

Various "resonant cavity," "over-unity flywheel," and similar devices are claimed to output net energy gain per cycle — output exceeding input, with no external power source accounted for.

## Why this matters physically

- **First Law of Thermodynamics** — energy cannot be created or destroyed, only converted. A device cannot output more energy than it receives without an unaccounted external source.
- **Second Law of Thermodynamics** — real systems always lose usable energy to entropy (friction, resistance, heat dissipation). A closed system trends toward *less* usable output over time, not more.
- **Carnot efficiency** — any heat engine has a hard theoretical ceiling on efficiency, set by the temperatures it operates between (η_max = 1 − T_cold/T_hot). No real device can exceed it.

## What this simulation does

The notebook models a claimed device against physical constraints, cycle by cycle:

1. **Energy balance** — claimed output (compounding "gain") vs. a physically realistic output (input minus real losses)
2. **Mechanism-specific heat dissipation** — resistive (I²R), frictional (μNv), or blackbody radiation (Stefan-Boltzmann), selectable rather than an arbitrary flat loss fraction
3. **Entropy generation** — both external (heat rejected to the environment, dS = dQ/T) and internal (a non-negative proxy for irreversibilities inside the device itself), giving a total entropy figure — the real second-law quantity
4. **Reservoir feedback** — optional finite-heat-capacity environment, so ambient temperature rises as it absorbs dissipated heat, showing how a real device would heat its own operating environment over time
5. **Carnot ceiling overlay** — plots the claimed efficiency against the theoretical maximum, marking the exact cycle where a claim would cross it
6. **Component degradation** — realistic efficiency decays over repeated cycles rather than holding flat, contrasting real wear-down against a claim that keeps climbing
7. **Stochastic fluctuations** — a zero-mean noise term showing that unbiased microscopic fluctuations don't accumulate into net usable work without a genuine thermodynamic gradient

## Result

The gap between claimed and physically realistic output is not a modeling artifact — it's the exact quantity of energy (and entropy) the claim requires from a source that is never identified.

## Limitations

- The internal entropy term is a bounding proxy (scaled off the external term, held non-negative by construction), not derived from a first-principles model of a specific device's internal irreversibilities.
- Dissipation mechanisms are generic (resistive, frictional, radiative) rather than fitted to any single named device — this tests the *claim structure*, not one particular inventor's exact mechanism.
- This is a toy model for checking the arithmetic against basic thermodynamic constraints. A rigorous take-down of a specific real device would need its actual claimed specs plugged in.

This repo tests the general pattern behind these claims, not any single named person or product. If a real, measurable, and disclosed energy source were identified for a specific device, that device would need to be re-examined on its own terms.

## Running it

Open `Initial_thermodynamics_simulator.ipynb` in Google Colab or Jupyter. All parameters (input energy, growth rate, dissipation mechanism, reservoir type, etc.) are set in the parameters cell near the top — adjust and re-run to test different claim structures.
