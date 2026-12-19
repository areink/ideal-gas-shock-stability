# Spectral stability of viscous ideal-gas shocks of arbitrary strength

**An AI-generated candidate proof**  
Project initiated by **Zizhuo Wang** · Preprint v1.0.0 · December 2026

[Paper and appendices](manuscript.pdf) · [Download verification ZIP](https://github.com/areink/ideal-gas-shock-stability/releases/download/v1.0.0/verification-v1.0.0.zip) · [Release v1.0.0](https://github.com/areink/ideal-gas-shock-stability/releases/tag/v1.0.0) · [Checksums](SHA256SUMS.txt)

> **Correction notice for [v1.0.0](https://github.com/areink/ideal-gas-shock-stability/releases/tag/v1.0.0).** Both sufficiency tests in Proposition 20.3 fail for finite shocks with positive endstates. The v1.0.0 proofs of Theorems 20.1 and 20.2 require replacement, and Lemma B.3 needs a restriction on its input. The spectral argument uses the restricted form of B.3 and does not rely on §20. See the [errata](ERRATA.md), [exact counterexamples and replacement proofs](Proposition-20.3.pdf) and [reproduction files](errata-v1.0.0.zip). The manuscript remains a candidate proof open to review.

This draft is open for independent review. It proposes a computer-assisted proof of one-dimensional spectral stability for a single smooth, nonconstant Lax shock of family 1 or 3 in the Navier–Stokes–Fourier equations for a calorically perfect ideal gas. The shock can have any finite strength. The material coefficients are positive constants, and both endstates have positive specific volume and temperature.

For the linearized operator $L_S$ about the profile $S$ on $L^2(\mathbb R;\mathbb C^3)$ with domain $H^1\times H^2\times H^2$, the proposed spectral conclusions are

$$
\sigma(L_S)\cap\{\lambda\in\mathbb C:\operatorname{Re}\lambda\geq 0\}=\{0\},
\qquad
\ker L_S = \mathbb C S',
\qquad
S'\notin\operatorname{Ran}L_S .
$$

Zero is a nonisolated spectral point. The paper concerns longitudinal perturbations. Nonlinear stability, transverse perturbations and zero-temperature limiting states lie outside its scope.

## Contributions and provenance

Zizhuo Wang selected the problem, set the scope to include shocks of arbitrary finite strength and requested reproducible checks. Danus contributed to the reduction and the energy estimates in Sections 1 and 3. OpenAI’s GPT models, working through Codex, developed the main argument, implemented the checks and drafted the paper and appendices. The initiator has not yet independently verified the full argument.

See **Contributions and provenance** on p. 4 and **Acknowledgments** on p. 128 of the [paper](manuscript.pdf).

## Reading guide

The preprint and mathematical appendices form one PDF with continuous page numbers.

| Pages | Contents |
| --- | --- |
| 1–5 | Main theorem, proof outline, parameter ranges, contributions and contents |
| 6–127 | Sections 1–20. The proof is assembled in Section 17, starting on p. 100. |
| 127–128 | Computational index, acknowledgments and references |
| 129 | Appendix contents, download link and SHA-256 digest |
| 130–145 | Mathematical Appendices A–G |
| 145–153 | Verification guide and index of the files |

## Reproduce the checks

Extract the [verification archive](verification-v1.0.0.zip) without changing its internal directory structure.
The programs, inputs, recorded calculations, supporting notes, correction history and single LaTeX project are included.
The following SHA-256 digest applies to the ZIP as distributed on the release page.

~~~text
a36974eb140c14175b259dbe0c321947a8faa1015c39cdfc67ce5801e262aaf9  verification-v1.0.0.zip
~~~

Open a terminal inside the extracted **ideal-gas-shocks** directory. The short checks use Python 3.10 or later with assertions enabled, PowerShell 7.4 or later and .NET. The recorded runs used Python 3.12, PowerShell 7.6 and .NET 10.

~~~powershell
python -B inspect_files.py
python -B audit/quick.py
~~~

The first command checks the file manifest and local links. The second includes this check, compares the archived records and runs 20 auxiliary checks. For a small computation from scratch, use a new directory name.

~~~powershell
python -B checks/replay.py new-smoke --smoke --jobs 2
~~~

For a full replay, read **verification.md** inside the archive first. The complete run takes substantially more computation. **status.md** records the scope of the result and the corrections included in this version.

## Acknowledgments

The initiator gratefully acknowledges the generations of mathematicians who developed the theory of viscous shocks. Particularly relevant are the small-amplitude analysis of Humpherys and Zumbrun, the high-frequency bounds and Evans function computations of Humpherys, Lyng and Zumbrun, and Humpherys’s work on the strong-shock limit. The paper gives the precise references and the scope of each result. The initiator also thanks the people who developed Danus, the GPT models and Codex.

## Research status

The paper is circulated for independent mathematical review. The finite calculations have been replayed. Agreement of the records leaves the analytical reductions and their implementation to be checked independently. The complete argument has not been verified by Danus, formalized in Lean or peer reviewed.

When reporting a possible error, please include the version, section or equation number and, for computational issues, the input row and command used.
