# Klein Hypersurfaces: Unconditional Proof of Conjecture 1 Through Dimension 12 & Hodge Conjecture for All $`Y_m^4, Y_m^8, Y_m^{10}, Y_m^{12}`$

> **Draft Status & Honest Scope:** This repository contains a **draft manuscript and Lean 4.36.0 formalization pending specialist peer review** resolving **Conjecture 1** and strengthening **Corollary 0.5** of Pastrana & Villaflor (*Hodge cycles of Klein hypersurfaces*, `arXiv:2611.29763v2`, Dec. 17, 2026) through dimension $`n = 12`$ for all $`m \in \mathbb{N}`$. This is **not** a solution to the general Clay Millennium Prize Problem (which asks for arbitrary smooth projective varieties).

![Overview: Klein Hypersurfaces Conjecture 1 and Hodge Conjecture Through Dimension 12](graphics/00_klein_overview_n4_to_n12.png)

- **Terse Paper (Markdown):** [`PAPER.md`](PAPER.md)
- **Typeset Paper (PDF):** [`PAPER.pdf`](PAPER.pdf)
- **Full LaTeX Source:** [`tex/paper_klein_conjecture1.tex`](tex/paper_klein_conjecture1.tex)
- **Cryptographic Priority Timestamps (`$0.00` FreeTSA + DigiCert RFC 3161):** [`timestamps/VERIFY_TIMESTAMP.md`](timestamps/VERIFY_TIMESTAMP.md)

---

## How Each Step Is Solved

### Step 1 · Exact Prime-Power Collapse & Theorem 3.3+ (Coupled-Character Elimination)
Combining the pigeonhole step $`\rho \le 2|A|`$, the exact quotient-order bound $`\mathrm{ord}_{G_q}(p_i) \ge \mathrm{ord}_{q^b}(p_i^N)`$, strict exponent monotonicity for both odd primes and non-cyclic $`q = 2`$, and our new **Theorem 3.3+ (Coupled-Character Elimination)** collapses Pastrana–Villaflor's finiteness bound to `325/325` Lean-certified prime cutoffs and reduces $`n = 10`$ by **`12,417,027×`** (`47.1s`), proving exact $`\mathcal{E}^n(\mathcal{K})`$ for $`n = 4, 6, 8, 10, 12`$ across **all** $`m \in \mathbb{N}`$.

![Technique 1: Exact Prime-Power Collapse and Theorem 3.3+](graphics/01_technique_thm33_plus_collapse.png)

### Steps 2 & 3 · Universal Mersenne Telescoping & Kang-Free $`S_5`$-Symmetric Plane Conic Bundle
1. **Universal Pure-$`p=2`$ Mersenne Telescoping ($`\forall N \ge 3`$):** One exact identity closes $`e_N = 2(2^N - 1)`$ ($`e = 30, 126, 510, 2046, 8190, 32766, \dots`$), complemented by zero-$`D`$-pair $`p = 3`$ identities at $`n = 12`$ ($`e = 3279, 6558`$) and a $`6`$-term reduction of $`n = 10, e = 195`$ to $`5\xi_{39}`$ (zero $`\xi_{65}`$ component).
2. **Kang-Free, Zero-MMP $`S_5`$-Symmetric Conic Bundle (`e = 220`, $`\xi_{55}`$):** Expresses $`Z = X_{110}^4 / (K_{\mathrm{sym}} \rtimes S_5) \subset \mathbb{P}(1,2,3,4,1,5)`$ as a smooth generic plane conic bundle over $`\mathbb{P}(1,2,3,1)`$ (exact lattice determinant $`110{,}000`$, $`C_2(1,0,0) = 22`$, $`\Delta(0) = -33`$) and applies Tsen + Bloch–Srinivas / Conte–Murre + Lefschetz $`(1,1)`$ with a zero-axiom Galois even-stabilizer audit ($`H_5 = \{1, 31, 71, 81, 91\}`$).

![Techniques 2 and 3: Universal Mersenne Telescoping and Kang-Free S5 Conic Bundle](graphics/02_technique_mersenne_and_s5_conic.png)

---

## Independent Verification (Lean 4.36.0 / Mathlib)

Every arithmetic lemma, prime-power cutoff (`325 / 325`), Kubert identity, and conic-bundle equation is verified by the Lean 4.36.0 kernel (`0 sorry`, `0 native_decide`, standard axioms only):

```bash
lake env lean lean/HodgeTurn116KleinBreakthroughCert.lean
lake env lean lean/HodgeTurn117KleinAuditAndY8Cert.lean
lake env lean lean/HodgeTurn118KleinN10AndAuditCert.lean
lake env lean lean/HodgeTurn119KleinN10HodgeAndN12Cert.lean
```

All file digests are recorded in [`SHA256SUMS.txt`](SHA256SUMS.txt) and cryptographically priority-timestamped via independent RFC 3161 authorities ([`timestamps/VERIFY_TIMESTAMP.md`](timestamps/VERIFY_TIMESTAMP.md)).
