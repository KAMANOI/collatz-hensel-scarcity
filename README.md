# Hensel Conditional Scarcity and the Telescoping Contradiction

**Paper T — Transfer of Conditional Density to Record Prefix Counting**

Establishes the Hensel Conditional Lemma (HCL) and derives an exact telescoping bound showing that the set of orbits achieving an infinite increasing sequence of height records has measure zero — conditional on a mixing assumption.

> This repository does not claim a proof of the Collatz conjecture.

---

## Overview

The Hensel target nesting r_{K₂} ≡ r_{K₁} (mod 2^{K₁}) for K₂ > K₁ implies that the K₂-level target class is a subclass of the K₁-level class with conditional density exactly 2^{−(K₂−K₁)}. This algebraically exact scarcity, combined with a mixing assumption, gives a telescoping contradiction for infinite record chains.

The central results are:

- **Lemma HCL** (Hensel Conditional Lemma): Among orbits achieving a height-K₁ record, the fraction achieving a height-K₂ > K₁ record next is at most 2^{−(K₂−K₁)} — proved exactly
- **Theorem T** (Telescoping, conditional on mixing): |S_{i+1}(N)| ≤ 2^{−(K_{i+1}−Kᵢ)} · |Sᵢ(N)|; telescoping gives |S_∞(N)| = 0 for sufficiently large i
- **Numerical evidence**: Measured C values from orbits n₀ ≤ 10⁵ all satisfy C < 1 and decrease with K₁

---

## Main Results

### Proved (Rigorous)

| Result | Method | Status |
|--------|--------|--------|
| Lemma HCL: conditional density = 2^{−(K₂−K₁)} | Hensel nesting | ✓ proved (exact) |

### Conditional

| Result | Condition | Status |
|--------|-----------|--------|
| Theorem T: telescoping → |S_∞(N)| = 0 | Mixing assumption | conditional |

### Numerical

| Result | Evidence |
|--------|----------|
| C < 1 and decreasing with K₁ | Orbits n₀ ≤ 10⁵ |

---

## Structure

```
§1   Introduction
§2   Record prefix space
§3   The Hensel Conditional Lemma (HCL)     ✓ proved
§4   Theorem T: telescoping contradiction    conditional
§5   The remaining gap: proving mixing
§6   Summary
```

---

## Open Problems

- **Open Problem 5.1** (Paper U): Prove rigorously that among orbits in Sᵢ(N), the residue q_{τᵢ} mod 2^{K_{i+1}} is approximately equidistributed over the 2^{K_{i+1}−Kᵢ} extensions of r_{Kᵢ}

---

## Repository Structure

```
collatz-hensel-scarcity/
├── README.md
├── paper/
│   └── paper_t_hensel_conditional_scarcity.pdf
└── LICENSE
```

---

## Related Work

This paper is part of a series on Collatz dynamics:

- [collatz-act1](https://github.com/KAMANOI/collatz-act1) — Foundational paper: prime survival dynamics and Chen-type theorem (v11)
- [collatz-renewal-structure](https://github.com/KAMANOI/collatz-renewal-structure) — Paper A: exact operator structure and finite information memory
- [collatz-finite-mixing-geometry](https://github.com/KAMANOI/collatz-finite-mixing-geometry) — Paper B: finite-level mixing geometry
- [collatz-spectral-amplification](https://github.com/KAMANOI/collatz-spectral-amplification) — Paper C: spectral amplification
- [collatz-scale-coherence](https://github.com/KAMANOI/collatz-scale-coherence) — Paper D: scale-coherence rigidity
- [collatz-valuation-renewal](https://github.com/KAMANOI/collatz-valuation-renewal) — Valuation renewal, finite residue connectivity, and orbitwise gap
- [collatz-residual-core](https://github.com/KAMANOI/collatz-residual-core) — The residual core: structural decomposition
- [collatz-congruence-synchronization](https://github.com/KAMANOI/collatz-congruence-synchronization) — Paper H: nested congruence constraints on synchronization
- [collatz-record-renewal](https://github.com/KAMANOI/collatz-record-renewal) — Paper N: record renewal compatibility
- [collatz-hensel-escape](https://github.com/KAMANOI/collatz-hensel-escape) — Paper O: Hensel memory and 2-adic escape target
- [collatz-hensel-scarcity](https://github.com/KAMANOI/collatz-hensel-scarcity) — Paper T: Hensel conditional scarcity and telescoping contradiction
- [collatz-prefix-counting](https://github.com/KAMANOI/collatz-prefix-counting) — Paper V: direct prefix counting and synchronization collapse
- [collatz-first-passage](https://github.com/KAMANOI/collatz-first-passage) — Paper W: first-passage obstruction (closes series A–V)
- [collatz-series-summary](https://github.com/KAMANOI/collatz-series-summary) — Series summary: research program on Collatz synchronization dynamics
- [collatz-prime-survival](https://github.com/KAMANOI/collatz-prime-survival) — Paper X v20: prime survival in affine Collatz dynamics

---

## Author

Hiroki Kamanoi
hirokikamanoi@gmail.com
2026

---
Related research and services by HDR (Human Driven Reality): https://hdr-ai.com/#research
