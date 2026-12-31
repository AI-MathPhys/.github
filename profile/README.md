<p align="center">
  <img src="https://raw.githubusercontent.com/AI-MathPhys/.github/main/profile/banner.svg" width="100%" alt="AI-MathPhys — Solving Maths and Theoretical Physics with AI"/>
</p>

<p align="center">
  <a href="https://github.com/AI-SysBio"><img src="https://img.shields.io/badge/Sister%20Org-AI--SysBio-1e293b?style=flat&logo=github&logoColor=white" alt="AI-SysBio"/></a>
  <img src="https://img.shields.io/badge/PyPI%20Packages-3-3775A9?style=flat&logo=pypi&logoColor=white" alt="PyPI Packages: 3"/>
  <img src="https://img.shields.io/badge/Formalization-Lean%204%20%2F%20Mathlib-7c3aed?style=flat" alt="Lean 4 / Mathlib"/>
</p>

An open-source research organization developing mathematically grounded AI libraries, reproducible scientific benchmarks, and machine-checked **Lean 4 / Mathlib** formalizations across **temporal network dynamics**, **non-Markovian dynamical systems**, **differentiable renewal theory**, **quantum error correction**, **decision-aware Bayesian experimental design**, and **emergent geometry**.

---

## Research Software and Reproducibility

A central goal of AI-MathPhys is to make the evidence underlying AI-assisted scientific research traceable and independently inspectable, from computational results to manuscript claims and formal statements.

| Resource | What to inspect |
| :--- | :--- |
| **[Paper Writer Orchestrator](https://github.com/AI-MathPhys/paper-writer-orchestrator)** | An active research prototype for evidence-first scientific workflows, with versioned evidence, deterministic checks and independent review. Start with the [offline example](https://github.com/AI-MathPhys/paper-writer-orchestrator#quick-start-no-model-account-required) and [verification workflow](https://github.com/AI-MathPhys/paper-writer-orchestrator#evidence-and-verification). |
| **[DAG-Cert](https://github.com/AI-MathPhys/dag-cert)** | A concrete example of traceability from manuscript claims to executable experiments, checked result archives and formal proofs. See the [reproducibility map](https://github.com/AI-MathPhys/dag-cert/blob/main/REPRODUCIBILITY.md). |
| **[Temporal Network Curvature](https://github.com/AI-MathPhys/temporal-network-curvature)** | A multi-domain computational research project with data provenance, figure-level evidence and formal statements. The [reproducibility guide](https://github.com/AI-MathPhys/temporal-network-curvature/blob/main/docs/REPRODUCIBILITY.md) links the paper's figures to their inputs, validation checks and scripts. |

These examples illustrate concrete reproducibility practices; passing checks establishes the declared relationships tested, not the scientific validity of every claim. Our sister organization [AI-SysBio](https://github.com/AI-SysBio) documents related practices in computational biology.

---

## Selected Public Repositories at a Glance

[Browse all AI-MathPhys public repositories](https://github.com/orgs/AI-MathPhys/repositories).

| Repository | Focus | Package / Archive | Stack | Paper &amp; License |
| :--- | :--- | :--- | :--- | :--- |
| **[`paper-writer-orchestrator`](https://github.com/AI-MathPhys/paper-writer-orchestrator)** | Evidence-first AI-assisted research orchestration, evidence tracking, deterministic checks &amp; independent review | [Offline quick start](https://github.com/AI-MathPhys/paper-writer-orchestrator#quick-start-no-model-account-required) | Python · LaTeX · Git | [Documentation](https://github.com/AI-MathPhys/paper-writer-orchestrator#documentation) |
| **[`temporal-network-curvature`](https://github.com/AI-MathPhys/temporal-network-curvature)** | Curvature principle &amp; multiplicity ordering for temporal-network spreading, 7.4B-event Atlas, live testbeds &amp; certified bounds | [![Zenodo](https://zenodo.org/badge/DOI/10.5281/zenodo.25033850.svg)](https://doi.org/10.5281/zenodo.25033850) [![Lean 4](https://img.shields.io/badge/Lean%204-52%20theorems%20%2F%200%20sorry-7c3aed.svg)](https://github.com/AI-MathPhys/temporal-network-curvature/tree/main/lean) | Python · Numba · Go · Lean 4 | [PDF](https://github.com/AI-MathPhys/temporal-network-curvature/blob/main/manuscript/Temporal_Network_Curvature_manuscript.pdf) · MIT |
| **[`MemDyn`](https://github.com/AI-MathPhys/MemDyn)** | Source-isolated adaptive memory ODEs for interacting networks, causal attribution &amp; orthogonal residualization | [![PyPI](https://img.shields.io/pypi/v/memdyn.svg)](https://pypi.org/project/memdyn/) [![Zenodo](https://zenodo.org/badge/DOI/10.5281/zenodo.24874726.svg)](https://doi.org/10.5281/zenodo.24874726) | Python · JAX · SciPy | [PDF](https://github.com/AI-MathPhys/MemDyn/blob/main/manuscript/MemDyn_manuscript.pdf) · MIT |
| **[`diff-renewal-network`](https://github.com/AI-MathPhys/diff-renewal-network)** | End-to-end differentiable renewal &amp; semi-Markov networks, neural clocks, Talbot Laplace solvers &amp; sensitivity-aware compression | [![PyPI](https://img.shields.io/pypi/v/diff-renewal-network.svg)](https://pypi.org/project/diff-renewal-network/) [![Zenodo](https://zenodo.org/badge/DOI/10.5281/zenodo.25034852.svg)](https://doi.org/10.5281/zenodo.25034852) | Python · JAX · Diffrax | [PDF](https://github.com/AI-MathPhys/diff-renewal-network/blob/main/manuscript/Diff_Renewal_Network_manuscript.pdf) · MIT |
| **[`dag-cert`](https://github.com/AI-MathPhys/dag-cert)** | Joint root certification &amp; decision-aware Bayesian experimental design on correlated search DAGs | [![PyPI](https://img.shields.io/pypi/v/dagcert.svg)](https://pypi.org/project/dagcert/) [![arXiv](https://img.shields.io/badge/arXiv-2612.02877-b31b1b.svg)](https://arxiv.org/abs/2612.02877) | Python · Lean 4 | [PDF](https://github.com/AI-MathPhys/dag-cert/blob/main/manuscript/dag_cert_manuscript.pdf) · MIT |
| **[`renewal-qec`](https://github.com/AI-MathPhys/renewal-qec)** | Exact renewal fault-memory identification, logical recovery reversals &amp; hardware replay in QEC | — | Python · PyMatching | [PDF](https://github.com/AI-MathPhys/renewal-qec/blob/main/manuscript/Renewal_QEC_manuscript.pdf) · MIT |
| **[`renewal-geometry`](https://github.com/AI-MathPhys/renewal-geometry)** | Machine-checked Lean 4 / Mathlib formalization reconstructing spacetime, spectral geometry &amp; SM actions | ![Lean 4](https://img.shields.io/badge/Proved-464%20%2F%20539%20statements-7c3aed.svg) | Lean 4 · Mathlib | [4 Papers](https://github.com/AI-MathPhys/renewal-geometry/tree/main/papers) · Apache-2.0 |

---

## Visual Overview

<table>
  <tr>
    <td width="50%" valign="top" align="center">
      <a href="https://github.com/AI-MathPhys/temporal-network-curvature">
        <img src="https://raw.githubusercontent.com/AI-MathPhys/temporal-network-curvature/main/figures/fig1_temporal_atlas.png" width="100%" alt="Temporal Network Atlas overview"/>
      </a>
      <br/>
      <sub><strong><a href="https://github.com/AI-MathPhys/temporal-network-curvature">temporal-network-curvature</a> (Atlas)</strong> — 7.4B timestamped events across 477 source families &amp; 12 domains, cross-domain structural manifold, and response-curvature intuition (<a href="https://doi.org/10.5281/zenodo.25033850">Zenodo v1.0</a>).</sub>
    </td>
    <td width="50%" valign="top" align="center">
      <a href="https://github.com/AI-MathPhys/temporal-network-curvature">
        <img src="https://raw.githubusercontent.com/AI-MathPhys/temporal-network-curvature/main/figures/fig2_curvature_principle.png" width="100%" alt="Temporal network curvature principle"/>
      </a>
      <br/>
      <sub><strong><a href="https://github.com/AI-MathPhys/temporal-network-curvature">temporal-network-curvature</a> (Theory)</strong> — Exact summation-by-parts separation of interaction concentration and response curvature, universal rank-tail ordering, and threshold reversals.</sub>
    </td>
  </tr>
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
        <img src="https://raw.githubusercontent.com/AI-MathPhys/diff-renewal-network/main/figures/Figure_1_DRN_vector.png" width="100%" alt="Differentiable Renewal Networks Figure 1"/>
      </a>
      <br/>
      <sub><strong><a href="https://github.com/AI-MathPhys/diff-renewal-network">diff-renewal-network</a></strong> — Shared neural renewal clocks and phase-type master equations fitted from population snapshots (<code>pip install diff-renewal-network</code>).</sub>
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

### 1. Temporal Network Dynamics &amp; Cross-Domain Atlas

- **[`AI-MathPhys/temporal-network-curvature`](https://github.com/AI-MathPhys/temporal-network-curvature)** — *A Curvature Principle Governs Spreading in Temporal Networks*  
  Establishes an exact discrete summation-by-parts decomposition separating interaction concentration (the pooled partner-tie rank-tail spectrum $L_X(m;D)=\mathbb{P}(R_X>m)$) from local dynamical response curvature ($\Delta^2\Psi$), proving first-order stochastic dominance on interaction ranks as necessary and sufficient for process-independent concave ordering (`~71%` empirical dominance across the Atlas), alongside graph-exact two-hop reachability and Boole-monotone certified multi-hop spreading bounds (`58/58` certified directions, `0/482` violations). Validated across the **Temporal Network Atlas v1.0** (`7.4B` timestamped events, `1,537` catalogued records, `477` source families, `12` domains; reproducible UMAP fuzzy-graph Leiden consensus geometry; [Zenodo `10.5281/zenodo.25033850`](https://doi.org/10.5281/zenodo.25033850)), independent experimental ant-colony qPCR pathogen transmission (`22` colonies, `2,061` workers), controlled live communication testbeds (`64`-node Go UDP loopback and `32`-host unmodified `go-libp2p` GossipSub v1.1), and protocol-anchored prospective public streams (`31.3M` events). Accompanied by a standalone **Lean 4.30.0 / Mathlib** formalization (`12` modules, `212` declarations, `52/52` axiom-audited theorems, `0 sorry`).

### 2. Non-Markovian &amp; Memory-Augmented Network Dynamics

- **[`AI-MathPhys/MemDyn`](https://github.com/AI-MathPhys/MemDyn)** — *MemDyn: Learning Interacting Dynamical Systems with Source-Isolated Adaptive Memory*  
  Isolates nonlinear loading and recovery kinetics inside private, unit-DC-gain two-stage memory channels $(z_{ir}, h_{ir})$ while confining cross-source integration to explicit direct ($D$), delayed ($B$), and diagonal-free sparse pairwise ($\Gamma$) interaction weights. Ships `MemDynModel` (open-loop), `ClosedLoopMemDyn` (autonomous interventions), `MemDynOrtho` (exact `0.0%` Stage-1 attribution drift under partial observability), gauge-invariant hysteresis diagnostics, `22` SHA-256-locked archives across 6 domains, and a multi-license processed dataset archive on [Zenodo (`10.5281/zenodo.24874726`)](https://doi.org/10.5281/zenodo.24874726).

- **[`AI-MathPhys/diff-renewal-network`](https://github.com/AI-MathPhys/diff-renewal-network)** — *Differentiable Renewal Networks for Learning Interpretable Non-Markovian Dynamics*  
  Compiles non-exponential renewal and semi-Markov networks into strictly mass-conserving, end-to-end differentiable JAX operators: exact marked-race compilation (up to `1,074×` local state reduction), matrix-free `SparseDRN`, stiffness-free contour-inverted `Talbot-DRN`, strictly Metzler sensitivity-aware positive compression (`Pos-Sens` / `Hyper-Pos-Sens`), conditional neural clocks learning nonlinear multivariate contextual interactions with exact analytical age conditioning, and convex Fisher experimental design. Backed by `61` SHA-256-verified result archives (`48` scripts, `14` figures, `27` tables) and [Zenodo (`10.5281/zenodo.25034852`)](https://doi.org/10.5281/zenodo.25034852).

### 3. Quantum Error Correction with Fault Memory

- **[`AI-MathPhys/renewal-qec`](https://github.com/AI-MathPhys/renewal-qec)** — *When Renewal Fault Memory Reverses the Optimal Logical Correction in Quantum Error Correction*  
  Establishes exact syndrome-difference moment identification for stationary renewal Pauli-$X$ fault processes, constructs an explicit three-round logical ambiguity witness (with minimax excess risk floor `3809/469476 ≈ 0.81 pp` for two-round-calibrated decoders), evaluates matched four-arm rotated surface-code replays under identical 2-pass Exchange + PyMatching inference (`+5.08`–`+5.27 pp` logical error drop from temporal memory at $d=11$), and transfers causal elapsed-time detector hazards to Google Quantum AI's public distance-29 repetition-code hardware dataset (`229M` detector decisions).

### 4. Decision-Aware Bayesian Experimental Design &amp; Certification

- **[`AI-MathPhys/dag-cert`](https://github.com/AI-MathPhys/dag-cert)** — *Certify the Decision, Not the Outcome: Bayesian Experimental Design on Search Graphs* ([arXiv:2612.02877](https://arxiv.org/abs/2612.02877))  
  Unifies exact conic minimax decision geometry, witness-mixture acquisition (**CD-Joint** / **Adaptive LMA-CD**), shared-frontier DAG expansion ($O(1)$ vs. $\Omega(2^D)$ discovery separation), and decision-local stopping (**Summed Tails** / **DF-LCV-SE**) across synthetic graphs, protein engineering, agentic workflows, and SameGame—accompanied by `76` SHA-256-verified experimental suites, a research monograph, and complete **Lean 4 / Mathlib** proofs (`146` manuscript results, `141` modules, `459/459` axiom-audited theorems, `0 sorry`).

### 5. Formalized Mathematical Physics in Lean 4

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

# From GitHub
pip install "git+https://github.com/AI-MathPhys/temporal-network-curvature.git"
```

---

## Engineering &amp; Reproducibility Standards

- **Lean installable wheels:** Core PyPI distributions ship only library code (`src/`), keeping paper experiments (`experiments/`), manuscripts, and figures outside the wheel.
- **Cryptographic claim locking:** Experimental repositories pair `REPRODUCIBILITY.md` claim-to-script maps with SHA-256-locked design manifests and result archives (`159` verified suites/archives across `MemDyn`, `diff-renewal-network`, and `dag-cert`, plus the `46`-check SHA-256 provenance audit in `temporal-network-curvature`).
- **License-audited data provenance:** Raw third-party datasets are never blindly bundled inside MIT repos; companion Zenodo archives package processed derivatives with per-dataset `LICENSE.txt`, `ATTRIBUTION.md`, `MANIFEST.json`, and explicit `restricted_datasets_manifest.json` exclusions when upstream licenses restrict redistribution.
- **Formal verification:** Theoretical claims in `temporal-network-curvature`, `dag-cert`, and `renewal-geometry` are paired with machine-checked Lean 4 / Mathlib proofs, automated axiom audits, and explicit per-statement status ledgers.

---

<p align="center">
  <sub>Systems biology &amp; immunology projects live in our sister organization <a href="https://github.com/AI-SysBio"><strong>AI-SysBio</strong></a> · Initiated by <a href="https://www.aurelienpelissier.com/research/">Aurélien Pélissier</a></sub>
</p>
