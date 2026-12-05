<p align="center">
  <img src="https://raw.githubusercontent.com/AI-MathPhys/.github/main/profile/banner.svg" width="100%" alt="AI-MathPhys — Solving Maths and Theoretical Physics with AI"/>
</p>

<p align="center">
  <a href="https://www.aurelienpelissier.com/research/"><img src="https://img.shields.io/badge/Website-aurelienpelissier.com-0f172a?style=flat&logo=safari&logoColor=white" alt="Website"/></a>
  <a href="https://orcid.org/0000-0001-6638-5829"><img src="https://img.shields.io/badge/ORCID-0000--0001--6638--5829-A6CE39?style=flat&logo=orcid&logoColor=white" alt="ORCID"/></a>
  <a href="https://github.com/AI-SysBio"><img src="https://img.shields.io/badge/Sister%20Org-AI--SysBio-1e293b?style=flat&logo=github&logoColor=white" alt="AI-SysBio"/></a>
  <img src="https://img.shields.io/badge/Public%20Repos-5-2563eb?style=flat" alt="Public Repos: 5"/>
  <img src="https://img.shields.io/badge/PyPI%20Packages-3-3775A9?style=flat&logo=pypi&logoColor=white" alt="PyPI Packages: 3"/>
  <img src="https://img.shields.io/badge/Formalization-Lean%204%20%2F%20Mathlib-7c3aed?style=flat" alt="Lean 4 / Mathlib"/>
</p>

Open-source research organization maintained by **[Aurélien Pélissier](https://www.aurelienpelissier.com/research/)** developing mathematically grounded AI libraries, reproducible scientific benchmarks, and machine-checked **Lean 4 / Mathlib** formalizations across **non-Markovian dynamical systems**, **differentiable renewal theory**, **quantum error correction**, **decision-aware Bayesian experimental design**, and **emergent geometry**.

---

## Public Repositories at a Glance

| Repository | Focus | Package / Archive | Stack | Paper &amp; License |
| :--- | :--- | :--- | :--- | :--- |
| **[`MemDyn`](https://github.com/AI-MathPhys/MemDyn)** | Source-isolated adaptive memory ODEs for interacting networks, causal attribution &amp; orthogonal residualization | [![PyPI](https://img.shields.io/pypi/v/memdyn.svg)](https://pypi.org/project/memdyn/) [![Zenodo](https://zenodo.org/badge/DOI/10.5281/zenodo.24874726.svg)](https://doi.org/10.5281/zenodo.24874726) | Python · JAX · SciPy | [PDF (40 pp.)](https://github.com/AI-MathPhys/MemDyn/blob/main/manuscript/MemDyn_manuscript.pdf) · MIT |
| **[`diff-renewal-network`](https://github.com/AI-MathPhys/diff-renewal-network)** | End-to-end differentiable renewal &amp; semi-Markov networks, Talbot Laplace solvers &amp; sensitivity-aware compression | [![PyPI](https://img.shields.io/pypi/v/diff-renewal-network.svg)](https://pypi.org/project/diff-renewal-network/) [![Zenodo](https://zenodo.org/badge/DOI/10.5281/zenodo.24872996.svg)](https://doi.org/10.5281/zenodo.24872996) | Python · JAX · Diffrax | [PDF (53 pp.)](https://github.com/AI-MathPhys/diff-renewal-network/blob/main/manuscript/Diff_Renewal_Network_manuscript.pdf) · MIT |
| **[`dag-cert`](https://github.com/AI-MathPhys/dag-cert)** | Joint root certification &amp; decision-aware Bayesian experimental design on correlated search DAGs | [![PyPI](https://img.shields.io/pypi/v/dagcert.svg)](https://pypi.org/project/dagcert/) [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24672265-blue.svg)](https://doi.org/10.5281/zenodo.24672265) | Python · Lean 4 | [PDF (257 pp.)](https://github.com/AI-MathPhys/dag-cert/blob/main/manuscript/dag_cert_manuscript.pdf) · MIT |
| **[`renewal-qec`](https://github.com/AI-MathPhys/renewal-qec)** | Exact renewal fault-memory identification, logical recovery reversals &amp; hardware replay in QEC | — | Python · PyMatching | [PDF](https://github.com/AI-MathPhys/renewal-qec/blob/main/manuscript/Renewal_QEC_manuscript.pdf) · MIT |
| **[`renewal-geometry`](https://github.com/AI-MathPhys/renewal-geometry)** | Machine-checked Lean 4 / Mathlib formalization reconstructing spacetime, spectral geometry &amp; SM actions | ![Lean 4](https://img.shields.io/badge/Proved-464%20%2F%20539%20statements-7c3aed.svg) | Lean 4 · Mathlib | [4 Papers](https://github.com/AI-MathPhys/renewal-geometry/tree/main/papers) · Apache-2.0 |

---

## Visual Overview

<table>
  <tr>
    <td width="50%" valign="top" align="center">
      <a href="https://github.com/AI-MathPhys/MemDyn">
        <img src="https://raw.githubusercontent.com/AI-MathPhys/MemDyn/main/figures/MemDyn_overview.png" width="100%" alt="MemDyn overview"/>
      </a>
      <br/>
      <sub><strong><a href="https://github.com/AI-MathPhys/MemDyn">MemDyn</a></strong> — Source-isolated unit-DC-gain adaptive memory channels decoupled from explicit interaction weights (<code>pip install memdyn</code>).</sub>
    </td>
    <td width="50%" valign="top" align="center">
      <a href="https://github.com/AI-MathPhys/diff-renewal-network">
        <img src="https://raw.githubusercontent.com/AI-MathPhys/diff-renewal-network/main/figures/Figure_1_DRN.png" width="100%" alt="Differentiable Renewal Networks Figure 1"/>
      </a>
      <br/>
      <sub><strong><a href="https://github.com/AI-MathPhys/diff-renewal-network">diff-renewal-network</a></strong> — Phase-type renewal dynamics separating predictive minimality from parameter sensitivity (<code>pip install diff-renewal-network</code>).</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top" align="center">
      <a href="https://github.com/AI-MathPhys/dag-cert">
        <img src="https://raw.githubusercontent.com/AI-MathPhys/dag-cert/main/figures/decision_vs_outcome_graphical_abstract.png" width="100%" alt="dag-cert graphical abstract"/>
      </a>
      <br/>
      <sub><strong><a href="https://github.com/AI-MathPhys/dag-cert">dag-cert</a></strong> — Certifying ε-optimal root decisions on correlated search graphs without identifying the best full outcome (<code>pip install dagcert</code>).</sub>
    </td>
    <td width="50%" valign="top" align="center">
      <a href="https://github.com/AI-MathPhys/renewal-qec">
        <img src="https://raw.githubusercontent.com/AI-MathPhys/renewal-qec/main/results/figures/witness.png" width="100%" alt="renewal-qec three-round ambiguity witness"/>
      </a>
      <br/>
      <sub><strong><a href="https://github.com/AI-MathPhys/renewal-qec">renewal-qec</a></strong> — Two renewal fault laws with identical adjacent two-round statistics that flip the Bayes-optimal logical recovery at round 3.</sub>
    </td>
  </tr>
</table>

---

## Research Pillars

### 1. Non-Markovian &amp; Memory-Augmented Network Dynamics

- **[`AI-MathPhys/MemDyn`](https://github.com/AI-MathPhys/MemDyn)** — *MemDyn: Learning Interacting Dynamical Systems with Source-Isolated Adaptive Memory*  
  Isolates nonlinear loading and recovery kinetics inside private, unit-DC-gain two-stage memory channels $(z_{ir}, h_{ir})$ while confining cross-source integration to explicit direct ($D$), delayed ($B$), and diagonal-free sparse pairwise ($\Gamma$) interaction weights. Ships `MemDynModel` (open-loop), `ClosedLoopMemDyn` (autonomous interventions), `MemDynOrtho` (exact `0.0%` Stage-1 attribution drift under partial observability), gauge-invariant hysteresis diagnostics, `22` SHA-256-locked archives across 6 domains, and a multi-license processed dataset archive on [Zenodo (`10.5281/zenodo.24874726`)](https://doi.org/10.5281/zenodo.24874726).

- **[`AI-MathPhys/diff-renewal-network`](https://github.com/AI-MathPhys/diff-renewal-network)** — *Differentiable Renewal Networks: When Predictive Minimality Fails Parameter Learning*  
  Compiles non-exponential renewal and semi-Markov networks into strictly mass-conserving, end-to-end differentiable JAX operators: exact marked-race compilation (up to `1,074×` local state reduction), matrix-free `SparseDRN`, stiffness-free contour-inverted `Talbot-DRN`, strictly Metzler sensitivity-aware positive compression (`Pos-Sens`), conditional neural clocks with analytical age conditioning, and convex Fisher experimental design. Backed by `46` SHA-256-verified archives and [Zenodo (`10.5281/zenodo.24872996`)](https://doi.org/10.5281/zenodo.24872996).

### 2. Quantum Error Correction with Fault Memory

- **[`AI-MathPhys/renewal-qec`](https://github.com/AI-MathPhys/renewal-qec)** — *When Renewal Fault Memory Reverses the Optimal Logical Correction in Quantum Error Correction*  
  Establishes exact syndrome-difference moment identification for stationary renewal Pauli-$X$ fault processes, constructs an explicit three-round logical ambiguity witness (with minimax excess risk floor `3809/469476 ≈ 0.81 pp` for two-round-calibrated decoders), evaluates matched four-arm rotated surface-code replays under identical 2-pass Exchange + PyMatching inference (`+5.08`–`+5.27 pp` logical error drop from temporal memory at $d=11$), and transfers causal elapsed-time detector hazards to Google Quantum AI's public distance-29 repetition-code hardware dataset (`229M` detector decisions).

### 3. Decision-Aware Bayesian Experimental Design &amp; Certification

- **[`AI-MathPhys/dag-cert`](https://github.com/AI-MathPhys/dag-cert)** — *Certify the Decision, Not the Outcome: Bayesian Experimental Design on Search Graphs*  
  Unifies exact conic minimax decision geometry, witness-mixture acquisition (**CD-Joint** / **Adaptive LMA-CD**), shared-frontier DAG expansion ($O(1)$ vs. $\Omega(2^D)$ discovery separation), and decision-local stopping (**Summed Tails** / **DF-LCV-SE**) across synthetic graphs, protein engineering, agentic workflows, and SameGame—accompanied by `76` SHA-256-verified experimental suites, a 257-page monograph ([Zenodo `10.5281/zenodo.24672265`](https://doi.org/10.5281/zenodo.24672265)), and complete **Lean 4** proofs.

### 4. Formalized Mathematical Physics in Lean 4

- **[`AI-MathPhys/renewal-geometry`](https://github.com/AI-MathPhys/renewal-geometry)** — *Renewal Geometry in Lean 4*  
  Machine-checked Lean 4 / Mathlib formalization (plus reusable `MathPhys` library) reconstructing spacetime, spectral (noncommutative) geometry, and Standard-Model internal structure from a common finite predictive structure. Every theorem, proposition, lemma, corollary, and definition across four companion papers is tracked in automated `statements.json` ledgers:

  | Companion Paper | Statements | Proved | Encoded | Open |
  | :--- | ---: | ---: | ---: | ---: |
  | [From Predictive Dynamics to Spectral Geometry](https://github.com/AI-MathPhys/renewal-geometry/tree/main/papers/predictive_spectral_geometry) | 88 | 77 | 11 | 0 |
  | [Renewal Geometry and the Emergence of Lorentzian Spacetime](https://github.com/AI-MathPhys/renewal-geometry/tree/main/papers/emergent_spacetime) | 198 | 157 | 14 | 27 |
  | [Variational Closure of Finite Einstein–Standard-Model Actions](https://github.com/AI-MathPhys/renewal-geometry/tree/main/papers/variational_closure_einstein_sm) | 134 | 123 | 11 | 0 |
  | [Action–Multiplicity Duality for Spacetime–Gauge Incidence](https://github.com/AI-MathPhys/renewal-geometry/tree/main/papers/action_multiplicity_duality) | 119 | 107 | 12 | 0 |
  | **Total** | **539** | **464** | **48** | **27** |

---

## Quick Install (`pip`)

```bash
pip install memdyn                 # Source-isolated adaptive memory dynamics (JAX)
pip install diff-renewal-network   # Differentiable renewal & semi-Markov networks (JAX / Diffrax)
pip install dagcert                # Joint root certification & Bayesian experimental design on DAGs
```

---

## Engineering &amp; Reproducibility Standards

- **Lean installable wheels:** Core PyPI distributions ship only library code (`src/`), keeping paper experiments (`experiments/`), manuscripts, and figures outside the wheel.
- **Cryptographic claim locking:** Experimental repositories pair `REPRODUCIBILITY.md` claim-to-script maps with SHA-256-locked design manifests and result archives (`144` verified suites/archives across `MemDyn`, `diff-renewal-network`, and `dag-cert`).
- **License-audited data provenance:** Raw third-party datasets are never blindly bundled inside MIT repos; companion Zenodo archives package processed derivatives with per-dataset `LICENSE.txt`, `ATTRIBUTION.md`, `MANIFEST.json`, and explicit `restricted_datasets_manifest.json` exclusions when upstream licenses restrict redistribution.
- **Formal verification:** Theoretical claims in `renewal-geometry` and `dag-cert` are paired with machine-checked Lean 4 / Mathlib proofs and explicit per-statement status ledgers.

---

<p align="center">
  <sub>Systems biology &amp; immunology projects live in our sister organization <a href="https://github.com/AI-SysBio"><strong>AI-SysBio</strong></a> · <a href="https://www.aurelienpelissier.com/research/">aurelienpelissier.com</a></sub>
</p>
