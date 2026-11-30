<div align="center">

# E U C L I D S

**Formal Assurance for Solana, L1s & DeFi · Pure Lean 4 Research**

[`@Euclid_proof` on X](https://x.com/Euclid_proof) · [`github.com/EuclidProofs`](https://github.com/EuclidProofs)

| Toolchain | Verified Suite | Proof Integrity |
| :---: | :---: | :---: |
| **Lean `4.36.0`** (Pure Core, Zero External Dependencies) | **106 Kernel-Verified Theorems · 4,646+ Lines** | **0 `sorry` · 0 Custom Axioms · 0 `native_decide`** |

</div>

---

## Euclids Formal Assurance (EFA)

Manual audits and randomized fuzzers inspect finite execution samples — leaving multi-step economic exploits (funding-index drift, bad-debt socialization races, unchecked vault withdrawals, cross-instruction invariant breaks) and subtle consensus corner cases undiscovered until mainnet.

**Euclids Formal Assurance** applies AI-accelerated pure **Lean 4** theorem proving to mathematically verify protocol solvency, conservation, liquidation safety, and L1 consensus thresholds across **every reachable state and instruction sequence** — paired with executable Lean 4 differential oracles against production Rust/Anchor programs in **2–4 week engagements**.

---

## Public Verified Portfolio

Every repository below compiles from scratch in seconds via `lake clean && lake build` with zero Mathlib dependencies and passes a full `#print axioms` audit:

| Repository | Theorems | Lines | Verified Scope & Highlights |
| :--- | :---: | :---: | :--- |
| [**`solana-alpenglow-safety-lean4`**](https://github.com/EuclidProofs/solana-alpenglow-safety-lean4) | **25** | 600 | **Solana Alpenglow (Votor / SIMD-0326) Consensus:** 20+20 resilience liveness thresholds (`80%`/`60%`), Master Dual-Path Safety (`votor_dual_path_safety` across Fast–Fast, Fast–Slow, Slow–Fast, Slow–Slow + skip exclusion), exact `20%` Byzantine sharpness counterexample, and 6-validator non-vacuity witnesses (22/25 constructive, no `Classical.choice`). |
| [**`solana-perp-solvency-lean4`**](https://github.com/EuclidProofs/solana-perp-solvency-lean4) | **18** | 780+ | **Perpetual DEX Clearinghouse + Rust Differential Fuzzer:** 8 simultaneous `ValidState` invariants over arbitrary traces, 9-step lifecycle witness, 3-step `unsafeWithdraw_exploit` vault-drain proof, compiled Lean 4 `perp-oracle` CLI, and zero-dependency Rust engine passing **100,000 randomized differential steps** (0 divergences in ~0.55s) while catching injected margin-guard and 1-lamport fee-leak bugs. |
| [**`gorzkowska-kwasny-lean4`**](https://github.com/EuclidProofs/gorzkowska-kwasny-lean4) | **12** | 2,079 | Complete deterministic proof resolving all remaining open cases ($r \in \{3, 4, 5\}$ and all $r \ge 3$) of the Gorzkowska–Kwaśny Sequential Orderability Conjecture (`arXiv:2609.11832`, Sept 2026). |
| [**`erdos-straus-lean4`**](https://github.com/EuclidProofs/erdos-straus-lean4) | **17** | 293 | Erdős–Straus Conjecture: Mordell's 840 reduction ($834/840 = 99.29\%$ of $\mathbb{N}$) plus kernel-certified verification for all $2 \le n \le 1000$. |
| [**`fermat-euler-lean4`**](https://github.com/EuclidProofs/fermat-euler-lean4) | **9** | 555 | Axiom-free (`[]`) disproofs of Euler's Sum of Powers Conjecture ($k = 4, 5$) and Fermat's Last Theorem ($n = 4, 4k$) via primitive Pythagorean triples and infinite descent. |
| [**`collatz-lean4`**](https://github.com/EuclidProofs/collatz-lean4) | **25** | 339 | Collatz stopping-time exclusions eliminating $28/32 = 87.5\%$ of residue classes modulo 32 for any minimal counterexample, plus kernel-certified convergence for $1 \le n \le 1000$. |

---

## Engagement Scope

| Tier | Timeline | Deliverables |
| :--- | :---: | :--- |
| **Formal Spec Sprint** | 2 Weeks | Core accounting, solvency, or consensus state machine in pure Lean 4, multi-step invariant proofs (`0 sorry`), and adversarial trace hunting. |
| **Full Protocol Assurance** | 3–4 Weeks | Full clearinghouse, lending, vault, or consensus state machine + executable differential oracle against production Rust/Anchor + public proof repo & LaTeX executive report. |
| **Continuous Verification Retainer** | Monthly | Ongoing proof maintenance, CI kernel regression checks, and invariant re-certification on every protocol upgrade or governance PR. |

---

## Zero-Trust Reproducibility Standard

Every proof repository we deliver is independently verifiable locally in seconds with no trusted black boxes:

```bash
lake clean && lake build
```

All exported theorems are audited via `#print axioms` to guarantee zero `sorryAx`, zero `Lean.ofReduceBool` (`native_decide`), and zero custom axioms — depending solely on Lean 4's standard foundational axioms.

---

<div align="center">

**Proofs, not promises.**  
Scoping & Inquiries: DM [**`@Euclid_proof`**](https://x.com/Euclid_proof) on X

</div>
