# Quick reference: life actuarial formulas in Python

Key formulas from *Practical Introduction to Life Actuarial Mathematics*, each with a short snippet that checks it with this repo's `src` modules (TGH05 and TGF05 tables). Run the snippets from the repo root, or paste them into the [browser notebooks](https://fxcarttanneur.github.io/life-actuarial-math-code/). The outputs shown were produced by running each snippet.

Full derivations and worked examples: **[Practical Introduction to Life Actuarial Mathematics on Amazon](https://www.amazon.com/dp/B0HRKQ1HJD)**. The exam labels are a guide; Appendix E of the book maps every chapter to the SOA FAM and ALTAM and IFoA CM1 syllabi.

| Formula | Chapter | Exam topic |
|---|---|---|
| [Annuity-certain due](#1-annuity-certain-due) | 1 | IFoA CM1 |
| [Loan level payment](#2-loan-level-payment) | 1 | IFoA CM1 |
| [Makeham survival](#3-makeham-survival) | 2 | SOA FAM (long-term); IFoA CM1 |
| [Commutation columns](#4-commutation-columns) | 3 | SOA FAM (long-term); IFoA CM1 |
| [Pure endowment](#5-pure-endowment) | 3 | SOA FAM (long-term); IFoA CM1 |
| [Whole life annuity due](#6-whole-life-annuity-due) | 3 | SOA FAM (long-term); IFoA CM1 |
| [Whole life insurance](#7-whole-life-insurance) | 4 | SOA FAM (long-term); IFoA CM1 |
| [Endowment insurance](#8-endowment-insurance) | 4 | SOA FAM (long-term); IFoA CM1 |
| [Net level premium](#9-net-level-premium) | 7 | SOA FAM (long-term); IFoA CM1 |
| [Joint-life annuity](#10-joint-life-annuity) | 5 | SOA ALTAM; IFoA CM1 |
| [Last-survivor annuity](#11-last-survivor-annuity) | 5 | SOA ALTAM; IFoA CM1 |
| [Prospective reserve](#12-prospective-reserve) | 8 | SOA FAM (long-term); IFoA CM1 |

## 1. Annuity-certain due

Chapter 1 · IFoA CM1

$\ddot a_{\overline{n}|}=\dfrac{1-v^n}{d},\qquad d=\dfrac{i}{1+i}$

```python
import sys; sys.path.insert(0, 'src')
from finmath import annuity_due
print(round(annuity_due(10, 0.05), 6))
```

Output:

```
8.107822
```

## 2. Loan level payment

Chapter 1 · IFoA CM1

$P=\dfrac{L}{a_{\overline{n}|}}$

```python
import sys; sys.path.insert(0, 'src')
from finmath import level_payment
print(round(level_payment(200_000, 0.03, 20), 2))
```

Output:

```
13443.14
```

## 3. Makeham survival

Chapter 2 · SOA FAM (long-term); IFoA CM1

$\mu_x=A+Bc^x,\qquad {}_tp_x=\exp\!\Big(-At-\dfrac{B c^x(c^t-1)}{\ln c}\Big)$

```python
import sys; sys.path.insert(0, 'src')
from mortality import makeham_tpx
print(round(makeham_tpx(10, 60, A=0.0002, B=0.00003, c=1.1), 6))
```

Output:

```
0.856635
```

## 4. Commutation columns

Chapter 3 · SOA FAM (long-term); IFoA CM1

$D_x=v^x l_x,\qquad N_x=\sum_{k\ge0} D_{x+k},\qquad M_x=\sum_{k\ge0} v^{x+k+1}d_{x+k}$

```python
import sys; sys.path.insert(0, 'src')
from lifecon import standard_basis
B = standard_basis('tgh05', 0.02)   # TGH05 table, 2% interest
print(round(B.D(65), 4), round(B.N(65), 4), round(B.M(65), 4))
```

Output:

```
26816.6681 627775.0641 14507.3532
```

## 5. Pure endowment

Chapter 3 · SOA FAM (long-term); IFoA CM1

${}_nE_x=\dfrac{D_{x+n}}{D_x}$

```python
import sys; sys.path.insert(0, 'src')
from lifecon import standard_basis
B = standard_basis('tgh05', 0.02)   # TGH05 table, 2% interest
print(round(B.nEx(20, 45), 6))
```

Output:

```
0.661618
```

## 6. Whole life annuity due

Chapter 3 · SOA FAM (long-term); IFoA CM1

$\ddot a_x=\dfrac{N_x}{D_x}$

```python
import sys; sys.path.insert(0, 'src')
from lifecon import standard_basis
B = standard_basis('tgh05', 0.02)   # TGH05 table, 2% interest
print(round(B.annuity_due(65), 6))
```

Output:

```
23.409883
```

## 7. Whole life insurance

Chapter 4 · SOA FAM (long-term); IFoA CM1

$A_x=\dfrac{M_x}{D_x},\qquad A_x=1-d\,\ddot a_x$

```python
import sys; sys.path.insert(0, 'src')
from lifecon import standard_basis
B = standard_basis('tgh05', 0.02)   # TGH05 table, 2% interest
print(round(B.whole_life(65), 6))
```

Output:

```
0.540983
```

## 8. Endowment insurance

Chapter 4 · SOA FAM (long-term); IFoA CM1

$A_{x:\overline{n}|}=\dfrac{M_x-M_{x+n}+D_{x+n}}{D_x}$

```python
import sys; sys.path.insert(0, 'src')
from lifecon import standard_basis
B = standard_basis('tgh05', 0.02)   # TGH05 table, 2% interest
print(round(B.endowment(40, 20), 6))
```

Output:

```
0.674228
```

## 9. Net level premium

Chapter 7 · SOA FAM (long-term); IFoA CM1

$P=\dfrac{\text{NSP}}{\ddot a_{x:\overline{m}|}}$

```python
import sys; sys.path.insert(0, 'src')
from lifecon import standard_basis
B = standard_basis('tgh05', 0.02)   # TGH05 table, 2% interest
from pricing import net_level_premium
nsp = 100_000 * B.endowment(40, 20)
print(round(net_level_premium(nsp, B, 40, 20), 2))
```

Output:

```
4058.1
```

## 10. Joint-life annuity

Chapter 5 · SOA ALTAM; IFoA CM1

$\ddot a_{xy}=\sum_{k\ge0} v^k\,{}_kp_x\,{}_kp_y$

```python
import sys; sys.path.insert(0, 'src')
from mortality import LifeTable
from multilife import JointLife
J = JointLife(LifeTable.builtin('tgh05'), LifeTable.builtin('tgf05'), 0.02)
print(round(J.annuity_due_joint(65, 62), 6))
```

Output:

```
22.030075
```

## 11. Last-survivor annuity

Chapter 5 · SOA ALTAM; IFoA CM1

$\ddot a_{\overline{xy}}=\ddot a_x+\ddot a_y-\ddot a_{xy}$

```python
import sys; sys.path.insert(0, 'src')
from mortality import LifeTable
from multilife import JointLife
J = JointLife(LifeTable.builtin('tgh05'), LifeTable.builtin('tgf05'), 0.02)
print(round(J.annuity_due_last(65, 62), 6))
```

Output:

```
28.178777
```

## 12. Prospective reserve

Chapter 8 · SOA FAM (long-term); IFoA CM1

${}_tV=\mathrm{PVFB}_t-\mathrm{PVFP}_t$

```python
import sys; sys.path.insert(0, 'src')
from lifecon import standard_basis
B = standard_basis('tgh05', 0.02)   # TGH05 table, 2% interest
from reserves import Contract
E = Contract.level_premium(B, 40, 20, death=100_000, survival=100_000)
print(round(E.prospective_reserve(10), 2), round(E.retrospective_reserve(10), 2))
```

Output:

```
45021.96 45021.96
```

---

Companion book: [Practical Introduction to Non-Life Actuarial Mathematics](https://www.amazon.com/dp/B0HVFQHHZG), code at [non-life-actuarial-math-code](https://github.com/fxcarttanneur/non-life-actuarial-math-code).
