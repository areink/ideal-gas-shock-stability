# Checking the errata for v1.0.0

Read [the errata](ERRATA.md) together with [the seven-page mathematical note](Proposition-20.3.pdf). The note contains the differential comparisons. The programs check the finite algebra used in those comparisons.

[Download and extract the reproduction archive](errata-v1.0.0.zip) before running the commands below. Its SHA-256 digest is

~~~text
59510ad37bdecc2751c4f451b9bf23b36201905a75d8ed8d92b67d7be82c012d  errata-v1.0.0.zip
~~~

## Counterexamples

Run these commands in the directory containing the scripts. They use only the Python standard library. Use Python 3.10 or later with assertions enabled, without `-O` or `-OO`.

```sh
python -B -S barriers20.py
python -B -S finite20.py
```

The first command checks the two tests using the original polynomial and proves the bounds for the limiting profiles. The second checks the two finite waves from p. 7. Its exact rational lower barriers exceed the proposed thresholds by $1/90000$ and $27/10100000$. The strict inequalities for the profiles follow from the comparison argument. The interval variable in these tests is $y=\eta$, not $t$.

## Independent algebra checks and proposed replacement

The additional checks were run with Python 3.12, SymPy 1.14.0 and mpmath 1.3.0. Run in an environment with these packages installed.

```sh
python -B finite20_direct.py
python -B counter20.py
python -B sharp20.py
python -B repair20.py
```

- `finite20_direct.py` obtains the finite-wave contact derivatives by the chain rule and independently expands the Bernstein coefficients. It imports `finite20.py`.
- `counter20.py` gives a symbolic check of the first counterexample.
- `sharp20.py` differentiates the profile ratio from (20.4). The line beginning with `DEFECT` is the expected discrepancy in (20.15). The script also checks the corrected tail term and the enclosure of the sharp uniform constant.
- `repair20.py` tests the algebra of the replacement upper bound in Theorem 20.1 and all 832 coefficients of the remaining polynomial comparison. It imports the Bernstein transform from `scalar13.py`.

These checks address the profile estimates in §20. They do not run the interval computations for the spectral theorem. The B.3 example is a direct substitution in (B6). The §17 and §18 items are clarifications of analytic hypotheses and estimates.
