# Revision history

## v1.1.0 · Corrected preprint

[Paper](manuscript.pdf) · [Verification package](verification-v1.1.0.zip) · [Checksums](SHA256SUMS.txt)

The main spectral statement is unchanged. The paper remains an AI-generated candidate proof for independent review.

### Corrections

- **§2, Lemma B.3.** The initial lower bound in (B6) must be nonnegative. Raise a negative lower estimate to zero first. The revision checks the initial bounds in all four relevant profile kernels.
- **§§17.3.2 and 17.7.** A direct graph-norm estimate proves closedness independently of the spectral conclusion. The high-frequency estimate leading to (17.19) now bounds a derivative pairing by Young’s inequality and absorbs the small derivative term.
- **§18.2 and §18.5.** The variational argument uses truncations on the open pieces. The error formula specifies the regularity it requires, including a Lipschitz hypothesis for an essentially bounded margin. Section 18.4 checks the endpoint conditions for the specific weights of §§7–11.
- **§20.** The differentiation before (20.8) in v1.0.0 lost a factor of $q$. This changes the comparison inequality, the equation used at the right endpoint and the polynomial criterion. The statements of Theorems 20.1 and 20.2 are retained with new proofs. Proposition 20.3 is replaced. Its new test uses a quartic and, when needed, a comparison at its smaller interior root. Section 20.7 shows how the revised test detects both finite-shock counterexamples to the original tests. The [errata](ERRATA.md) retain the original errors and counterexamples. Section 20 is independent of the proof assembled in §17.

### Clarifications and checks

- **§§1 and 17.3.1.** The slow columns at zero are limits of analytically continued bases. The paper relates the integrated and unintegrated Evans determinants and distinguishes a simple determinant zero from an isolated eigenvalue.
- **§§3–11.** The revision details weight bounds, interface terms, and the role of the subdivision threshold. A new check reconstructs the parameter cover from the 3,830 parallel initial boxes.
- **§16.** Proposition 16.4 and Theorem 16.6 use both one-sided traces at each interior junction. The root comparison applies to those two traces.
- **Appendices and verification files.** The profile check starts at the differential equations. Rational interpolation separately recovers 308 coefficients in the proof of Theorem 20.1. The three arithmetic modes have been run again. A new checker compares the revision record by initial-box coordinates and verifies the end summaries. The 59 files under `checks/` and 314 historical files under `logs/` are unchanged.

The reproduction commands are in the [reading guide](README.md) and in `verification.md` inside the package. Numerical agreement alone cannot settle the mathematical correctness of the proof.

## v1.0.0 · Original preprint and subsequent errata

[Original release](https://github.com/areink/ideal-gas-shock-stability/releases/tag/v1.0.0) · [Original paper](https://github.com/areink/ideal-gas-shock-stability/blob/e3e5d383e13dd4700854999e52c8c0b471596992/manuscript.pdf) · [Original checksums](https://github.com/areink/ideal-gas-shock-stability/blob/e3e5d383e13dd4700854999e52c8c0b471596992/SHA256SUMS.txt) · [Errata commit](https://github.com/areink/ideal-gas-shock-stability/commit/97bf79362b504eec915168222a39c002b70503f4)

Both sufficiency tests in the original Proposition 20.3 are false. The upper-bound proofs of Theorems 20.1 and 20.2 in that edition have gaps. The [seven-page note](Proposition-20.3.pdf) gives exact counterexamples and separate replacement arguments. The [reproduction instructions](CHECKS.md) apply to that note. The original tag and release are preserved.
