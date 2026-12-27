# wct-sympy

**Executable symbolic audit infrastructure for Wave Confinement Theory**

[![WCT symbolic audit](https://github.com/rickyjreyes/wct-sympy/actions/workflows/sympy.yml/badge.svg)](https://github.com/rickyjreyes/wct-sympy/actions/workflows/sympy.yml)
[![Full SymPy audit](https://github.com/rickyjreyes/wct-sympy/actions/workflows/full-audit.yml/badge.svg)](https://github.com/rickyjreyes/wct-sympy/actions/workflows/full-audit.yml)

`wct-sympy` converts the WCT equation corpus into executable checks for:

- symbolic identities and variational derivatives;
- physical dimensions;
- spectral extrema and sign conventions;
- limiting behavior and denominator safety;
- numerical residuals and explicit counterexamples;
- consistency between equations describing the same quantity.

It is an **audit and regression system** providing executable symbolic evidence, explicit assumptions, residual checks, and counterexamples across the registered WCT equation corpus.

## Start with the equations

The SymPy repository audits canonical equation IDs. Canonical equation text is maintained in the linked WCT equation registry.

- **All 142 effective SymPy classifications:** [`VERIFICATION_INDEX.md`](VERIFICATION_INDEX.md)
- **Full corrected WCT equation registry:** [`WCT_FULL_EQUATION_LIST_CORRECTED.md`](https://github.com/rickyjreyes/geometry_of_resonance/blob/main/WCT_FULL_EQUATION_LIST_CORRECTED.md)
- **Audited master equation architecture:** [`WCT_MASTER_EQUATIONS_UPDATED.md`](https://github.com/rickyjreyes/geometry_of_resonance/blob/main/WCT_MASTER_EQUATIONS_UPDATED.md)
- **Lean kernel-checked support:** [`rickyjreyes/wct-lean`](https://github.com/rickyjreyes/wct-lean)
- **Public cross-repository corpus map:** [WCT Research Corpus](https://rickyjreyes.github.io/research-corpus/)

Use the canonical registry for the equation text, symbols, assumptions, and claim scope. Use this repository for executable classification and checking.

## Current audit state

The registry contains **142 stable equation objects**:

- 9 master systems: `M1`-`M8`, with `M6A` and `M6B` separated;
- 83 canonical equations: `E1A`, `E1B`, `E2`-`E82`;
- 10 curvature-locked electron equations: `CLE1`-`CLE10`;
- 20 curvature-acoustic cosmology equations: `CM1`-`CM20`;
- 5 logarithmic or auxiliary equations: `G1`, `EX`, `EY`, `EZ`, `FA`;
- 15 topology and correction objects: `TOP1`-`TOP9`, `CORR1`-`CORR6`.

| Status | Count | Meaning |
|---|---:|---|
| `PASS` | **68** | The encoded implication follows under its declared assumptions. |
| `FAIL` | **0** | No current encoded statement is contradicted by its assigned checker. |
| `CONDITIONAL` | **18** | Additional mathematical or model assumptions remain required. |
| `DEFINITION` | **26** | The object is a definition or ansatz rather than a theorem. |
| `OPEN` | **30** | Analysis, formal proof, calibrated simulation, or experiment remains unresolved. |
| **Total** | **142** | Complete registry coverage. |

The current encoded registry contains zero `FAIL` classifications. The 18 conditional and 30 open obligations remain explicitly tracked as separate statuses.

Lean equation-specific formal coverage is **92 / 142** canonical IDs (64.8%). This coverage includes theorem support, definitions, analytic contracts, counterexamples, and explicit constraints, with proof strength tracked object by object. The latest additions are nine scoped kernel-checked results for TOP6, CM3, CM4, CM10, CM15, CM20, E44, E60 and E82 in `WCTLean/Models/RegistryOnlyClosures.lean`, beyond the existing E15, CLE6 and CLE7 reductions. See the [Lean scope report](https://github.com/rickyjreyes/wct-lean/blob/main/docs/REGISTRY_ONLY_CLOSURES_2026-10-30.md). Full PDE, cosmological and physical claims remain separate.

## Derivation batch 1

The first explicit derivation pass promotes eight equation objects to `PASS`:

1. `E5`: exact loop closure plus constant positive weight proves the effective-wavenumber chain.
2. `E9`: polar decomposition gives the normalized phase current.
3. `E13` and `E14`: the band-pass functional generates the amplitude equation under negative gradient flow.
4. `E18`: nonnegative coefficients give a nonnegative functional, and exact negative gradient flow gives monotone descent.
5. `E58`: positive spectral offset bounds the Green kernel.
6. `CM9`: the first-order velocity system is equivalent to the second-order oscillator system.
7. `CM11`: curvature diffusion integrates to the Gaussian damping envelope.

Four cosmology entries are reclassified from `OPEN` to `DEFINITION`:

- `CM12`: dimensionless power-spectrum definition;
- `CM13`: peak-ratio definitions;
- `CM16`: horizon-scale definitions;
- `CM18`: closure-set definition.

The historical baseline remains in `equations/full_registry.yaml`. Additive theorem and classification changes are isolated in `equations/derived_overrides.yaml`.

See [`DERIVATIONS_BATCH_1.md`](DERIVATIONS_BATCH_1.md) for the assumptions, derivations, and numerical examples.

## Representative derived identities

### Phase current

For

$$
\psi=\sqrt{u}\,e^{i\theta},
$$

one obtains

$$
\operatorname{Im}(\overline\psi\,\nabla\psi)=u\nabla\theta.
$$

### Band-pass gradient flow

From

$$
\mathcal E[A]
=
\int\left(-r|A|^2-a|\nabla A|^2+b|\Delta A|^2+\frac{\beta}{2}|A|^4\right)dx,
$$

negative gradient flow gives

$$
\partial_tA=rA-a\Delta A-b\Delta^2A-\beta|A|^2A.
$$

### Lyapunov descent

For exact negative gradient flow,

$$
\partial_t\psi=-\frac{\delta\mathcal E}{\delta\overline\psi},
$$

one has

$$
\frac{d\mathcal E}{dt}
=-\left\|\frac{\delta\mathcal E}{\delta\overline\psi}\right\|_2^2
\le0.
$$

### Green-kernel bound

For `r>0` and `a>0`,

$$
G(k)=\frac{1}{r+a(k^2-k_*^2)^2}
$$

satisfies

$$
0<G(k)\le\frac1r.
$$

## Repository roles

| Component | Responsibility |
|---|---|
| `wct-sympy` | Algebra, dimensions, limits, residuals, consistency checks, and executable counterexamples. |
| `wct-lean` | Kernel-checked definitions, assumptions, lemmas, and theorems. |
| `WCT_FULL_EQUATION_LIST_CORRECTED.md` | Canonical equation text, IDs, assumptions, and statuses. |
| `WCT_MASTER_EQUATIONS_UPDATED.md` | Canonical master architecture. |
| `VERIFICATION_INDEX.md` | Visible effective classification of all 142 registered objects. |
| `equations/full_registry.yaml` | Historical baseline registry and checker assignment. |
| `equations/derived_overrides.yaml` | Additive derivation and reclassification results. |
| `interoperability/lean_map.yaml` | SymPy-to-Lean relationship metadata. |

A SymPy `PASS` records executable symbolic support under its declared assumptions. `PROVED` is reserved for declarations accepted by the Lean kernel.

## Reproduce the audit

```bash
git clone https://github.com/rickyjreyes/wct-sympy.git
cd wct-sympy
python -m pip install -r requirements.txt
pytest -q
python scripts/check_all.py
python scripts/check_full_coverage.py
python scripts/check_full_coverage.py --strict-theory
python scripts/check_lean_coverage.py
```

The CI matrix runs the full audit on Python 3.10, 3.11, and 3.12.

## Primary documentation

- [`VERIFICATION_INDEX.md`](VERIFICATION_INDEX.md) — all 142 effective classifications
- [Canonical full equation registry](https://github.com/rickyjreyes/geometry_of_resonance/blob/main/WCT_FULL_EQUATION_LIST_CORRECTED.md)
- [`MASTER_EQUATIONS.md`](MASTER_EQUATIONS.md)
- [`EQUATIONS.md`](EQUATIONS.md)
- [`DERIVATIONS_BATCH_1.md`](DERIVATIONS_BATCH_1.md)
- [`FULL_COVERAGE.md`](FULL_COVERAGE.md)
- [`WCT_GAP_ANALYSIS.md`](WCT_GAP_ANALYSIS.md)

## Result scope

The repository establishes executable symbolic consequences of the corrected encoded equation set. Global PDE analysis, physical interpretation, and empirical testing are maintained as separate evidence layers across the WCT research program.

## Licence

**All rights reserved.** You may run this repository for non-commercial scientific review,
verification and replication, and publish what you find, including criticism. Any other use,
including commercial use and redistribution, needs the author's written permission, and no patent
licence is granted. The [LICENSE](LICENSE) has the full terms. It is a custom licence that legal
counsel has not yet reviewed.

Third-party material and works published elsewhere keep their own licences.
