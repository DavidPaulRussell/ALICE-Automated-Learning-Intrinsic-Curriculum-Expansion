# ALICE (E23) · Python Repository Auto-Roll (`v2.1.0`)

**Automated Learning Intrinsic Curriculum Extension** running live and 100% offline in a single self-contained HTML file over an embedded **2,560-byte rank-2 Hadamard `TinyModel`** and **Telescopic Multi-Order Q20 Context-Folded Floors (`O8 → O6 → O4 → O2 → Bigram`)**.

Import any local Python repository—or pick from 8 built-in examples—and watch ALICE execute predefined epochs that measurably reduce both Python repository cross-entropy and held-out validation/test loss while progressively hardening every `.py` module and verifying each change through fail-closed safety gates.

---

## Verified Epoch Trajectory (`v2.1.0`)

| Benchmark | Epoch 0 (Baseline) | Epoch 20 (ALICE v2.1.0) | Improvement |
| :--- | :--- | :--- | :--- |
| **Built-In Repo Cross-Entropy** | `3.5146 nats/B` (`33.60 PPL`) | `0.2213 nats/B` (`1.25 PPL`, `0.319 bpb`) | **−93.7% loss** |
| **Built-In Static & Contract Checks** | `0 / 12` passing | `12 / 12` passing (`ast.parse` clean) | **100% pass** |
| **Imported 3-File Messy Repo** | `3.3043 nats/B` (`27.23 PPL`, `1/12`) | `0.0855 nats/B` (`1.09 PPL`, `12/12`) | **−97.4% loss** |
| **Held-Out Validation Bigram Loss** | `2.5576 nats` | `2.5388 nats` *(zero val leakage)* | **Monotonic drop** |
| **Held-Out Test Bigram Loss** | `2.5849 nats` | `2.5745 nats` | **Monotonic drop** |

---

## How ALICE (E23) Works

Every epoch executes the exact-linear four-rails curriculum loop across all **159 active training context bytes** (partitioned with zero orphan bytes and zero validation leakage):

1. **Diagnose (`E13`, `E7`, `E4`, `E9`, `E17`)**
   - **E13 + E7:** Sign-flipped expected free-energy gain $\Delta G_i$ paced by the spectral precision passband $\pi(t)/(\pi(t) + \mu_i)$.
   - **E4:** Exact lag-2 Gram-Schmidt orthogonal projection over real per-byte KL residuals with finite-sample DoF adjustment $\tilde{u}_i^{\mathrm{E4}}$.
   - **E9:** Exact 5-bin Pythagorean Brier decomposition ($\mathrm{BS} = \mathrm{Ref} + \mathrm{Miscal}$, verified to machine precision $< 10^{-15}$).
   - **E17:** Exact $4 \times 2$ Farkas dual conflict certificate $y^\star$ (`‖Aᵀy*‖ = 0`) and graded inconsistency $\eta_{\mathrm{ind}}$.
2. **Score, Admit & Pace (`E15`, `E1`, `E2`)**
   - Combines all four diagnostic signals, risk $r_i$, and cost $c_i$ into the unified linear score $s_i$, admits the top-$K$ lessons via box-LP with adaptive floor $\theta$ and shadow slot price $\nu$, and allocates hysteresis-stabilized shares $p_i$.
3. **Update Without Forgetting (`E6`, `E18`, `E19`)**
   - Applies Empirical Bayes conserved-mass natural-parameter updates strictly from `COUNTS.train`, guarded by **6-step exact bisection on the E19 anchor Hellinger boundary** ($\sqrt{D_{\sqrt{}}} \le \sqrt{\delta}$), guaranteeing average total-variation drift $\le \sqrt{\delta}$.
   - Folds admitted Python modules into the telescopic multi-order Q20 context store (`O8 → O6 → O4 → O2`, $\alpha = 0.0005$).
4. **Gate & Audit (`E20`, `E22`)**
   - Enforces a fail-closed, **latched E20 kill switch** on risk spikes or non-finite invariants (requiring explicit human release), tracks E22 loss attribution per lesson, and logs every epoch to an FNV-1a hash-chained ledger.

---

## Features

- **100% Offline & Zero Dependencies:** Single self-contained `.html` file (`vanilla HTML/CSS/JS + BigInt`). No CDN calls, no backend, no build step.
- **Import Any Python Repository:** Click **Import Python Repo** to select a local folder (`webkitdirectory`), pick multiple `.py` files, drag-and-drop files, paste a multi-file `# ===== FILE: path.py =====` bundle, or load the built-in messy 3-file sample. ALICE scores and progressively hardens **all imported files** across 5 mastery tiers (proportional indentation normalization, missing colons, bare `except:`, `from __future__ import annotations`, docstrings, safe `len()` division, finite-value guards, SHA-256 provenance, and companion `pytest` smoke tests).
- **8 Built-In Python Repository Examples:**
  1. `q20_adic_lattice` — Q20 / Adic Lattice
  2. `plasma_reactor_sim` — Physics & Reactor Sim
  3. `quant_ledger_hedge` — Quant Finance & Ledger
  4. `distributed_shard_router` — Distributed Shard Router
  5. `sub1bit_byte_llm` — Sub-1-Bit Byte Micro-LLM
  6. `sha256_sidecar_gate` — Cryptographic Sidecar Verifier
  7. `chl_stats_engine` — Hockey Stats & Standings
  8. `tiff_tensor_ledger` — TIFF Tensor State Ledger
- **Epoch Replay & Side-by-Side Diff:** Scrub backward/forward across any epoch (`0..T`) or toggle **Side-by-Side (Ep 0 vs Ep t)** to inspect exact line-level upgrades.
- **One-Click Exports:** Download the upgraded multi-file Python repository (`.py`) or the full hash-chained E23 epoch ledger (`.json`), both stamped with your license and copyright metadata.

---

## Quick Start

1. Open `alice_python_repo_autoroll.html` in any modern desktop or mobile browser.
2. Select one of the 8 built-in archetypes—or click **Import Python Repo** to load your own `.py` files/folder.
3. Configure **Epochs**, **Top-K**, and **E19 TV Cap $\sqrt{\delta}$**, then click **Auto-Roll via ALICE** or **Step +1 Epoch**.
4. Test safety gating anytime with **Inject E20 Risk Spike** and **Human Release Kill Switch**.

---

## License & Copyright

**COPYRIGHT (C) 2026 RUSSELL PHILIP SMITHSON**

`SPDX-License-Identifier: GPL-3.0-or-later`

This project is free software licensed under the **GNU General Public License, Version 3** (or, at your option, any later version), provided **as is, without warranty** of any kind. See the official license text at [https://www.gnu.org/licenses/gpl-3.0.en.html](https://www.gnu.org/licenses/gpl-3.0.en.html) and include a copy of `LICENSE` when distributing.