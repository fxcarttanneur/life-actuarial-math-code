# Practical Introduction to Life Actuarial Mathematics

### Interest, Mortality, Annuities, Insurance and Reserves with Python

**Companion repository for the book**

**[Run the notebooks in your browser](https://fxcarttanneur.github.io/life-actuarial-math-code)**: free, no installation, no account.

[**Get the book on Amazon**](https://www.amazon.com/dp/B0HRKQ1HJD)

📄 **[Formula quick reference](QUICK_REFERENCE.md)** ([PDF](QUICK_REFERENCE.pdf)): twelve key interest, mortality, annuity, insurance, premium and reserve formulas, each with a Python snippet that checks it.

This repository provides the Python code, Jupyter notebooks and accompanying resources for *Practical Introduction to Life Actuarial Mathematics* by F.-X. Cart-Tanneur.

The purpose of the book and its companion resources is to connect the mathematical foundations of life actuarial science with practical applications. Each topic is introduced intuitively, developed mathematically and illustrated through worked examples that can be reproduced, explored and modified using Python.

The repository is designed to support independent study, university coursework, examination preparation and practical exploration of life actuarial mathematics. It covers the life contingencies material of SOA FAM (long-term) and ALTAM and of IFoA CM1: commutation functions, life tables, life annuities, life insurance, joint-life and last-survivor benefits, premiums and policy reserves.

---

## What the book covers

The book develops the principal mathematical concepts and techniques used in life insurance and actuarial calculations.

Topics include:

- **Interest theory:** compound interest, annuities, present values and accumulated values.
- **Mortality mathematics:** life tables, survival probabilities, the force of mortality and Gompertz–Makeham laws.
- **Life insurance:** whole life and endowment insurance, with actuarial commutation functions.
- **Annuities and pensions:** pure endowments, term annuities, joint-life and survivor pensions.
- **Premium calculations:** net premiums and commercial tariffs incorporating acquisition, management and collection expenses.
- **Actuarial reserves:** prospective and retrospective reserves, savings and risk premiums, and Zillmerized reserves.
- **Policy applications:** surrenders, paid-up policies, policy loans and borrower's insurance.

## Python and Jupyter resources

The accompanying code is an integral part of the learning approach.

It allows readers to:

- Reproduce the numerical examples developed in the book.
- Explore actuarial calculations through Python.
- Experiment with different interest and mortality assumptions.
- Modify parameters and investigate their impact on premiums and reserves.
- Develop a practical understanding of the mathematical relationships underlying life insurance products.

The resources are intended to complement the theoretical explanations, not replace them.

## Who is this resource for?

This book and repository are intended for:

- **University students** studying actuarial science, mathematics, finance or insurance.
- **Lecturers and academics** looking for practical examples to complement actuarial mathematics courses.
- **Self-learners** developing their understanding of life actuarial mathematics.
- **Actuarial examination candidates** wishing to reinforce theoretical concepts through numerical applications.
- **Junior actuaries and insurance professionals** seeking a clearer understanding of the calculations underlying life insurance products.

A background in mathematics and basic familiarity with Python will be helpful.

## How to use this repository

1. **Run in your browser, nothing to install.** Open **https://fxcarttanneur.github.io/life-actuarial-math-code**: the *Start Here* notebook links to all the others. Your changes stay in your browser only.
2. **Download.** Use *Code > Download ZIP* on this page.
3. **Clone.** `git clone https://github.com/fxcarttanneur/life-actuarial-math-code.git`

| Book chapters | Notebook | Module |
|---|---|---|
| 1 | [Financial Mathematics](https://fxcarttanneur.github.io/life-actuarial-math-code/lab/index.html?path=01_Financial_Mathematics.ipynb) | [`finmath.py`](src/finmath.py) |
| 2 | [Mortality](https://fxcarttanneur.github.io/life-actuarial-math-code/lab/index.html?path=02_Mortality.ipynb) | [`mortality.py`](src/mortality.py) |
| 3 and 4 | [Annuities and Insurances](https://fxcarttanneur.github.io/life-actuarial-math-code/lab/index.html?path=03_Annuities_and_Insurances.ipynb) | [`lifecon.py`](src/lifecon.py) |
| 5 and 6 | [Multiple Lives](https://fxcarttanneur.github.io/life-actuarial-math-code/lab/index.html?path=04_Multiple_Lives.ipynb) | [`multilife.py`](src/multilife.py) |
| 7 | [Pricing](https://fxcarttanneur.github.io/life-actuarial-math-code/lab/index.html?path=05_Pricing.ipynb) | [`pricing.py`](src/pricing.py) |
| 8 and 9 | [Reserves and Alterations](https://fxcarttanneur.github.io/life-actuarial-math-code/lab/index.html?path=06_Reserves_and_Alterations.ipynb) | [`reserves.py`](src/reserves.py) |
| 10 | [Toolbox](https://fxcarttanneur.github.io/life-actuarial-math-code/lab/index.html?path=07_Toolbox.ipynb) | [`toolbox.py`](src/toolbox.py) |

The mortality tables in `data/` are illustrative. They are not the SOA Standard Ultimate Life Table or AM92.

## The series

**Practical Introduction to Actuarial Mathematics with Python** is a series of hands-on guides to the mathematics behind insurance, written for students, exam candidates and early-career actuaries. Each book develops the methods step by step, with worked examples and Python code that reproduces every figure. Free notebooks run in your web browser, with nothing to install. *Life Actuarial Mathematics* covers interest, mortality, annuities, premiums and reserves. Its companion, [*Non-Life Actuarial Mathematics*](https://www.amazon.com/dp/B0HVFQHHZG), covers claims, reserving, pricing and reinsurance.

## About the author

**F.-X. Cart-Tanneur** holds an MSc in Finance from Paris II University and is an alumnus of IMD Business School.

With more than two decades of experience in the insurance industry, particularly in capital, risk management and finance, he brings practical industry experience to the mathematical principles underlying life insurance products.

His objective in writing this book is to provide students and young professionals with a solid mathematical foundation, combining theoretical rigour with practical applications.

---

## Book and resources

📖 **Book:** [Practical Introduction to Life Actuarial Mathematics – Amazon](https://www.amazon.com/dp/B0HRKQ1HJD)

💻 **Code and notebooks:** [Life Actuarial Mathematics – GitHub](https://github.com/fxcarttanneur/life-actuarial-math-code)

📘 **Companion book:** [Practical Introduction to Non-Life Actuarial Mathematics – Amazon](https://www.amazon.com/dp/B0HVFQHHZG)

## License

The code is released under the MIT License (see `LICENSE`). The text of the book is copyright F.-X. Cart-Tanneur, all rights reserved.

---

*The book and its accompanying computational resources aim to make life actuarial mathematics more accessible, practical and reproducible for students, academics and professionals.*
