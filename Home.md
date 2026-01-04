
# Welcome to the gb-leakage-cmb Wiki

This wiki documents the **Gauss-Bonnet motivated phenomenological model for high‑CMB power suppression** and the reproducible pipeline built in this repository.

---

## 📖 Overview
- **Goal:** Provide a minimal, testable parametrization of high‑k suppression in the primordial power spectrum.
- **Motivation:** Inspired by ultraviolet modifications to graviton propagation in higher‑dimensional gravity (Gauss–Bonnet corrections).
- **Implementation:** Transfer function integrated into CLASS/CAMB, parameter estimation with MontePython.

---

## 🚀 Getting Started
1. Clone the repo:
   ```bash
   git clone https://github.com/GeometricCosmo/gb-leakage-cmb.git
   cd gb-leakage-cmb
   ```
2. Install dependencies (Python ≥ 3.10, CLASS, CAMB, MontePython).  
3. Run a test fit:
   ```bash
   python scripts/run_test_fit.py --config configs/test_config.yaml
   ```

---

## 📂 Wiki Sections
- [Model Description](Model-Description)
- [Implementation Guide](Implementation-Guide)
- [Results](Results)
- [Reproducibility](Reproducibility)
- [References](References)


---

## 🧑‍🤝‍🧑 Contributing
- Fork the repo and submit pull requests.
- Use issues for bug reports or feature requests.
- Follow coding style and documentation guidelines in `CONTRIBUTING.md`.

---

## 📜 Citation
Swart, A. (2026). *A Gauss–Bonnet Motivated Phenomenological Model for High‑CMB Power Suppression*. DOI: 10.5281/zenodo.18099543
```



