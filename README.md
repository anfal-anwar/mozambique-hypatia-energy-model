# Mozambique Power-Sector Least-Cost Model (Hypatia / Python)

Two-region least-cost **reference energy system model (2026–2035)** for **Mozambique**, built with **Hypatia (Python)** at **Politecnico di Milano** (*Thermoeconomics and Energy Modelling*, 2025–26).

---

## Project Overview

As **technical lead and main decision-maker** for Group 20, I designed and executed a two-region optimization model evaluating capacity expansion, dispatch, cost, emissions, and reliability across five scenarios:

1. **Operation Mode** — Short-term operational dispatch check on existing capacity
2. **BAU (Business as Usual)** — Baseline trajectory under historical assumptions
3. **Planned Infrastructure + Renewable Freedom** — Committed projects paired with unconstrained solar/wind expansion
4. **+20% Demand Growth** — Stress test under elevated load growth
5. **Drought Resilience** — Hydro capacity-factor (CF) degradation & commissioning-year sensitivity analysis

The study delivers **five actionable policy recommendations** balancing affordability, system adequacy, hydro drought exposure, and regional grid expansion.

---

## Repository Structure

```text
mozambique-hypatia-energy-model/
├── docs/
│   ├── Group 20 Mozambique Report.pdf        # Full modelling report & policy recommendations
│   └── Group 20 Mozambique Presentation.pdf  # Final presentation slides
├── data/
│   └── Demand.xlsx                           # Regional electricity demand inputs
├── results/
│   └── plan_base/                            # Plan Base config & structured CSV model outputs
├── .gitignore
├── LICENSE                                   # MIT License
└── README.md
```

---

## Attribution & Notes

- Built using the open-source [**Hypatia**](https://github.com/SESAM-Polimi/Hypatia) energy modelling framework developed at **Politecnico di Milano (SESAM)**. The upstream library source code and large archived `.zip` working folders are intentionally excluded to keep this repository lightweight and properly attributed.

## Author

**Muhammed Anfal Anwarudeen** — MSc Energy Engineering, Politecnico di Milano  
LinkedIn: [linkedin.com/in/a-muhd-anfal](https://www.linkedin.com/in/a-muhd-anfal)
