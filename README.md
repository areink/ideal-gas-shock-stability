# Spectral stability of viscous ideal-gas shocks of arbitrary strength

**An AI-generated candidate proof**  
Project initiated by **Zizhuo Wang** · Preprint v1.1.0 · December 2026

[Paper and appendices](manuscript.pdf) · [Verification ZIP](verification-v1.1.0.zip) · [Checksums](SHA256SUMS.txt) · [Release v1.1.0](https://github.com/areink/ideal-gas-shock-stability/releases/tag/v1.1.0) · [Changes](CHANGELOG.md)

> **Correction to v1.0.0.** Both sufficiency tests in the original Proposition 20.3 admit counterexamples at finite shock strength. Section 20 now gives a different criterion and new proofs of the upper bounds in Theorems 20.1 and 20.2. The spectral proof in Section 17 uses none of Section 20. Lemma B.3 now explicitly requires a nonnegative input lower bound.
>
> [Original release](https://github.com/areink/ideal-gas-shock-stability/releases/tag/v1.0.0) · [Original paper](https://github.com/areink/ideal-gas-shock-stability/blob/e3e5d383e13dd4700854999e52c8c0b471596992/manuscript.pdf) · [Errata](ERRATA.md) · [Exact counterexamples](Proposition-20.3.pdf) · [Errata checks](CHECKS.md)

[Hexagon preprint 2612.05829v1](https://hexagonmath.org/2612.05829v1) is based on the revised v1.1.0 release. For a worked example of how a check inherited a missing factor in v1.0.0, see [the walkthrough and contact details for project initiator Zizhuo Wang](https://areink.github.io/en.html#proof).

## Problem and scope

This preprint proposes a computer-assisted proof for a single smooth, nonconstant Lax shock of family 1 or 3 in the one-dimensional Navier–Stokes–Fourier equations for a calorically perfect ideal gas. The strength may be arbitrarily large but finite. The four material coefficients are positive constants with no restrictions on their ratios. The profile and both endstates have positive specific volume and temperature.

Let $L_S$ denote the linearization about $S$ on $L^2(\mathbb R;\mathbb C^3)$ with domain $H^1\times H^2\times H^2$. The proposed conclusions of the main theorem and Theorem 17.1 together include

$$
\sigma(L_S)\cap\{\lambda\in\mathbb{C}:\operatorname{Re}\lambda\geq 0\}=\{0\},
\qquad
\ker L_S = \mathbb C S',
\qquad
S'\notin\operatorname{Ran} L_S .
$$

Zero is a nonisolated spectral point. Section 17.3.1 explains how a simple zero of the continued unintegrated Evans function is consistent with that fact. The paper treats longitudinal perturbations. Nonlinear stability, transverse perturbations and zero-temperature limiting states lie outside its scope.

## Reading guide

The paper and mathematical appendices form one [PDF](manuscript.pdf) with continuous page numbers. Some sections start on a page shared with the preceding section.

| Pages | Contents |
| --- | --- |
| 1–5 | Main theorem, full-spectrum statement, parameter ranges, contributions and contents |
| 6–100 | Sections 1–16. Analytical reductions, estimates and parameter coverage |
| 100–111 | Section 17. Assembly of the proof, the zero-frequency problem, spectrum and resolvent |
| 111–129 | Sections 18–20. Thermal weights, restrictions of the direct energy method and profile bounds |
| 129–130 | Computational index, acknowledgments and references |
| 131 | Appendix contents, download link and verification ZIP digest |
| 132–147 | Mathematical Appendices A–G |
| 147–155 | Verification guide and index of the files |

## Reproduce the calculations

Download [verification-v1.1.0.zip](verification-v1.1.0.zip) and compare it with [SHA256SUMS.txt](SHA256SUMS.txt). The same archive digest appears on p. 131 of the [paper](manuscript.pdf). Use the named verification ZIP for this check. GitHub also provides automatically generated source archives with a different structure.

~~~text
5357c8c26f2c95729a6346b2588075288f46f90504e53214c396fdfec5f27e2d  verification-v1.1.0.zip
~~~

Extract the ZIP and open a terminal in its **ideal-gas-shocks** directory. The checks use Python 3.10 or later with assertions enabled, PowerShell 7.4 or later and .NET. The recorded checks used Python 3.12, PowerShell 7.6 and .NET 10.

~~~powershell
python -B inspect_files.py
python -B audit/quick.py
~~~

The second command includes the file check, compares archived results and runs 22 auxiliary checks plus an integer division audit. To try a small computation from scratch, use a new directory name.

~~~powershell
python -B checks/replay.py new-smoke --smoke --jobs 2
~~~

A full replay is much more expensive. Read **verification.md** in the archive before starting. The following commands recompute the three modes and compare the recorded results, including the end summaries, grid units and maximum depths.

~~~powershell
python -B checks/replay.py new-triple --modes 3 --jobs 6 --threads 2
python -B checks/compare.py new-triple --modes 3
python -B audit/revision.py new-triple
~~~

The verification archive contains the inputs, programs, historical logs, revision summary, mathematical notes and single LaTeX project. **status.md** separates the corrections in v1.1.0 from those already present in v1.0.0.

## Contributions and research status

Zizhuo Wang selected the problem, set the scope to include shocks of arbitrary finite strength and requested reproducible checks. Danus contributed to the reduction and the energy estimates in Sections 1 and 3. OpenAI’s GPT models, working through Codex, developed the main argument, implemented the checks and drafted the paper and appendices. The initiator has not yet independently verified the full argument.

GPT models through Codex also participated in the review and revision. The finite computations were rerun. Agreement of the records still leaves the analytical reduction and its implementation open to independent scrutiny. The complete proof has not been peer reviewed, formalized in Lean or verified by Danus. No claim of priority is made.

See **Contributions and provenance** on p. 4 and **Acknowledgments** on p. 130. The initiator gratefully acknowledges the work of the mathematicians who developed the theory of viscous shocks, especially Humpherys and Zumbrun on small shocks, Humpherys, Lyng and Zumbrun on high-frequency bounds and Evans computations, and Humpherys on the strong-shock limit. The initiator also thanks the people who developed Danus, the GPT models and Codex.

When reporting a possible error, please give the version, section or equation number and, for a computation, the input row and command used.
