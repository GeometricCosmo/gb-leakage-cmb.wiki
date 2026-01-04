
# Reproducibility

Ensuring reproducibility is a central goal of the **gb-leakage-cmb** project.  
This page provides step by step instructions, software versions, and archived resources so that anyone can replicate the analysis.

---

## 📦 Archived Resources

- **Code and chains:** DOI [10.5281/zenodo.18099543](https://doi.org/10.5281/zenodo.18099543)  
- Includes:
  - Modified CLASS and CAMB wrappers
  - MontePython configuration files
  - MCMC chains (short test and full runs)
  - Plotting scripts
  - README with reproduction steps

---

## ⚙️ Software Versions

- **Python:** 3.10  
- **CLASS:** 2.9.x  
- **CAMB:** 1.3.x  
- **MontePython:** 3.5  
- **emcee:** 3.1.4  
- **NumPy:** 1.26  
- **SciPy:** 1.12  
- **Matplotlib:** 3.8  

Exact commit hashes and environment files are included in the Zenodo archive.

---

## 🚀 Step by Step Reproduction

1. **Clone the repository**
   ```bash
   git clone https://github.com/GeometricCosmo/gb-leakage-cmb.git
   cd gb-leakage-cmb
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Build CLASS**
   ```bash
   cd external/CLASS
   make
   cd ../../
   ```

4. **Run a short test chain**
   ```bash
   montepython run --config configs/test_config.yaml --nsteps 5000 --seed 12345
   ```

5. **Verify outputs**
   - Check that the suppression parameters (`kc`, `p`) are sampled.  
   - Inspect posterior distributions with provided plotting scripts.  

6. **Run full analysis**
   ```bash
   montepython run --config configs/joint_planck_act_spt.yaml --nsteps 200000 --seed 12345
   ```

---

## 📊 Validation

- **Convergence:** Gelman Rubin statistic \(R < 1.1\).  
- **Cross‑validation:** Results reproduced with both CLASS and CAMB.  
- **Dataset splits:** Planck only, ACT only, SPT only runs included in archive.  
- **Figures:** Residuals and posterior plots generated with scripts in `/scripts`.

---

## 🧑‍🤝‍🧑 Collaboration

- Fork the repo and submit pull requests for improvements.  
- Use issues to report reproducibility problems.  
- Cite the DOI in publications or presentations.

---

## 📜 Citation

Swart, A. (2026). *A Gauss–Bonnet Motivated Phenomenological Model for High‑CMB Power Suppression*.  
DOI: [[10.5281/zenodo.18099543](https://doi.org/10.5281/zenodo.18099543)](https://doi.org/10.5281/zenodo.18099543)

---
```

---