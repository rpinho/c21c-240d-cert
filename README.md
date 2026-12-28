# Certified 240-Decimal-Place Lower Bound for $C_{21c}$ (de Bruijn-Newman Constant of the Davenport-Heilbronn Function)

Certified strict rational lower bound for constant `21c` on Terence Tao's Table of Constants (`teorth/optimizationproblems`), doubling the denominator precision of the prior 120-decimal-place record (`[Tir2026-21c-v2]`) to **240 decimal places**:

$$C_{21c} > \frac{230607361896454609860659507485535027597918436770159633845891238585085722604652798531080245854305543741662285472855001218141782180005804588917640053950866952927465641087049782723425185885871518797481794539379430544458524062098479668147788649}{10^{240}}$$

## Contents
- `PROOF.md`: Self-contained analytic proof (odd-character mod 5 self-dual Poisson summation, explicit error lemmas, complex Rouche certification of a simple nonreal zero in $D(z_0, 10^{-124})$ with $> 24{,}406.2\times$ margin, de Bruijn monotonicity and Hurwitz strictness).
- `cert_c21c_240d.json`: Pure integer/rational-string certificate (0 floats, strict duplicate-key rejection).
- `verify_c21c_arb.py`: Hardened 480-dps `python-flint` Arb/Acb verifier (`ast.Assert == 0`, provably directed decimal output, 11/11 targeted negative controls rejected).
- `verify_c21c_intiv.py`: Separate zero-dependency pure Python 3 stdlib 1660-bit outward-rounded fixed-point integer interval verifier (`ast.Assert == 0`, 0 floats, provably directed decimal output, 12/12 targeted negative controls rejected).
- `generate_c21c_cert.py` & `run_logs.txt`: Numerical candidate generator (not part of the proof) and verbatim `python3 -O` verifier logs.

## Reproduce
```bash
uv run --with python-flint python3 -O verify_c21c_arb.py
python3 -O verify_c21c_intiv.py
```

## Original reference

- D. J. Raymond, *The exact de Bruijn–Newman constant of the Davenport–Heilbronn function* (2026). [DOI: 10.5281/zenodo.24765246](https://doi.org/10.5281/zenodo.24765246). Original two-sided enclosure in the heat normalisation used here.
