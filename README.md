# PlasmaForge — Non-Transferred Plasma Torch Simulator

> Real-time 2D MHD simulation of a 900 kW non-transferred arc plasma torch, running entirely in the browser via HTML5 Canvas.

![PlasmaForge](https://img.shields.io/badge/simulation-MHD%202D-blue?style=flat-square) ![Power](https://img.shields.io/badge/power-900%20kW-orange?style=flat-square) ![Tech](https://img.shields.io/badge/tech-HTML5%20Canvas-green?style=flat-square) ![License](https://img.shields.io/badge/license-MIT-lightgrey?style=flat-square)

---

## Overview

**PlasmaForge** simulates the plasma jet produced by a non-transferred arc plasma torch. Both electrodes are contained inside the torch body; what you observe is the high-enthalpy plasma jet expelled through the nozzle — reaching temperatures of **8,000–16,000 K** and velocities of **100–400 m/s**.

The simulation couples fluid dynamics, electromagnetic forces, and thermal physics in real time using a stable Eulerian grid solver.

---

## Physics Model

| Module | Description |
|---|---|
| **Fluid dynamics** | Incompressible Navier-Stokes (Stam Stable Fluids, 2D) |
| **Joule heating** | Power deposition at nozzle exit proportional to input power (100–1000 kW) |
| **Lorentz force** | Z-pinch effect: `j × B` compresses the plasma column radially and accelerates it axially |
| **Buoyancy** | Hot gas rises via Boussinesq approximation |
| **Radiative loss** | Simplified bremsstrahlung + line emission: `~ε·T²` |
| **Molecular dissociation** | Air only — N₂/O₂ dissociation absorbs energy above ~6,600 K, capping column temperature |
| **Electrical conductivity** | `σ ∝ T^(3/2)` (Spitzer-like), gates the Lorentz coupling |

### Gas modes

| Gas | Peak T | Dominant spectral lines | Behavior |
|---|---|---|---|
| **Air** | ~14,000 K | N₂⁺ (391 nm), O⁺, N⁺ | Dissociation energy sink; blue–cyan palette |
| **Argon** | ~16,000 K | Ar⁺ (415 nm), Ar²⁺ | No dissociation; hotter, violet–blue palette |

---

## Controls

| Control | Effect |
|---|---|
| **Gas selector** | Switch between Air and Argon plasma |
| **Power (kW)** | Scale Joule heating and jet velocity (100–1000 kW) |
| **Gas flow** | Adjust volumetric flow rate of carrier gas |
| **Campo B (T)** | Increase z-pinch effect — narrower, faster jet |
| **Reset** | Clear all fields and restart |

---

## Real-Time Diagnostics

- **T_max** — peak plasma temperature (K)
- **V_jet** — mean axial velocity at nozzle exit (m/s)
- **Effective power** — fraction of input power deposited in plasma (kW)
- **Ionization %** — fraction of domain above ionization threshold

---

## Run Locally

No dependencies. No build step. Just open:

```bash
open antorcha_plasma.html
```

Or serve with any static HTTP server:

```bash
python3 -m http.server 8080
# → http://localhost:8080/antorcha_plasma.html
```

---

## Technical Notes

- Grid: 72 × 108 cells (≈ 7,776 nodes)
- Time step: Δt = 0.13 (sim units), 3 substeps/frame
- Pressure projection: Gauss-Seidel, 12 iterations
- Color palette: physically motivated spectral emission per gas type
- All computation runs on the CPU via typed arrays (`Float32Array`)

---

## Applications

Non-transferred plasma torches at this power level are used in:

- **Waste treatment** (hazardous / medical waste vitrification)
- **Metallurgy** (plasma smelting, spheroidization of metal powders)
- **Aerospace** (arc-jet testing, thermal protection systems)
- **Materials science** (plasma spraying, synthesis of nanomaterials)

---

## License

MIT — free to use, modify, and distribute.
