# Implementation Guide

This page explains how to implement and run the **gb-leakage-cmb** phenomenological model for high‑k suppression in the primordial power spectrum.

---

## ⚙️ Prerequisites

- **Python** ≥ 3.10  
- **CLASS** (Cosmic Linear Anisotropy Solving System)  
- **CAMB** (Code for Anisotropies in the Microwave Background)  
- **MontePython** (MCMC sampler for cosmology)  
- Standard scientific Python libraries: `numpy`, `scipy`, `matplotlib`  

Optional: `emcee` for alternative sampling.

---

## 📥 Installation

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

4. **Build CAMB** (if using CAMB for cross‑validation)
   ```bash
   cd external/CAMB
   python setup.py install
   cd ../../
   ```

---

## 🧮 Model Integration

The suppression transfer function is defined as:

\[
T(k) = \exp\left[-\left(\frac{k}{k_c}\right)^p\right].
\]

- Implemented in CLASS by modifying the primordial power spectrum module.  
- Parameters:
  - `kc` (suppression scale, in Mpc\(^{-1}\))  
  - `p` (sharpness of cutoff)  

Both parameters are added to the cosmological parameter file and passed through the likelihood interface.

---

## 🔄 Running MontePython

1. **Prepare a configuration file** (example: `configs/joint_planck_act_spt.yaml`):
   ```yaml
   data_sets:
     - planck2018_highl_TTTEEE
     - planck2018_lowl_TT
     - planck2018_lowl_EE
     - act_dr6
     - spt3g_y3

   parameters:
     kc: [0.1, 5.0]   # prior range
     p:  [0.5, 5.0]   # prior range
   ```

2. **Run the sampler**
   ```bash
   montepython run --config configs/joint_planck_act_spt.yaml --nsteps 200000 --seed 12345
   ```

3. **Monitor convergence**
   - Use Gelman–Rubin statistic \(R < 1.1\).  
   - Inspect chain traces and posterior distributions.

---

## 📊 Plotting Results

1. **Generate posterior plots**
   ```bash
   python scripts/plot_posteriors.py --chains output/chains/joint_planck_act_spt
   ```

2. **Plot residuals vs. ΛCDM**
   ```bash
   python scripts/plot_residuals.py --chains output/chains/joint_planck_act_spt
   ```

3. **Corner plots** for parameters (`kc`, `p`, `n_s`, `S8`).

---

## 🔒 Reproducibility

- All chains and scripts are archived at DOI: **10.5281/zenodo.18099543**.  
- Random seeds and sampler settings are included in `REPRODUCE.md`.  
- Short test runs are provided for verification before running full chains.

---

## ✅ Checklist

- [ ] Clone repo and install dependencies  
- [ ] Build CLASS and CAMB  
- [ ] Configure MontePython with suppression parameters  
- [ ] Run chains with Planck, ACT, SPT likelihoods  
- [ ] Verify convergence and generate plots  
- [ ] Archive results and update release notes  

---
```

---

This page gives a **step‑by‑step implementation roadmap**: install, integrate the transfer function, run MCMC, and plot results.  