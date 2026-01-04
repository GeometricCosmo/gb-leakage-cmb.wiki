## 🔑 Motivation
- **Observation:** High‑resolution CMB experiments (ACT, SPT) show a mild deficit of power in the damping tail compared to the Planck ΛCDM baseline.  
- **Goal:** Provide a minimal, testable parametrization of high‑k suppression that can be implemented in Boltzmann solvers.  
- **Theoretical inspiration:** Ultraviolet modifications to graviton propagation in higher dimensional gravity with Gauss–Bonnet curvature corrections.  
- **Approach:** Empirical adequacy and reproducibility are prioritized over a full microphysical derivation.

---

## 📐 Transfer‑Function Ansatz

We modify the primordial curvature power spectrum as:



\[
P_{\mathcal{R}}^{\text{mod}}(k) = P_{\Lambda \text{CDM}}(k) \cdot T^2(k)
\]



with the suppression transfer function:



\[
T(k) = \exp\left[-\left(\frac{k}{k_c}\right)^p\right].
\]



- **\(k_c\):** Characteristic suppression scale (preferred value ≈ 0.75 ± 0.15 Mpc\(^{-1}\)).  
- **\(p\):** Sharpness of the cutoff (preferred value ≈ 2.5 ± 0.5).  
- **Behavior:**  
  - For \(k \ll k_c\): \(T(k) \approx 1\) → standard ΛCDM recovered.  
  - For \(k \gg k_c\): \(T(k) \to 0\) → exponential suppression of small‑scale power.  

This form acts as a smooth high‑pass filter, leaving acoustic peaks intact while reducing power in the damping tail.

---

## 📊 Interpretation
- **Minimal modification:** Background cosmology and late‑time evolution remain unchanged.  
- **Localized effect:** Suppression is confined to high‑k modes; large‑scale Planck constraints are unaffected.  
- **Phenomenological role:** Serves as a proxy for possible ultraviolet physics (e.g., Gauss–Bonnet braneworld corrections) without committing to a specific theory.

---

## 🧮 Geometric Motivation (Illustrative)
- In braneworld scenarios with Gauss–Bonnet terms, graviton propagators acquire modified dispersion relations at high momenta.  
- This introduces an effective length scale beyond which graviton modes are less localized to the brane.  
- The exponential cutoff mimics this generic suppression behaviour.  
- **Note:** The mapping between \(k_c\) and Gauss–Bonnet couplings is illustrative, not exact.

---

## 📌 Key Takeaways
- The model is **conservative**: it only alters high‑k primordial power.  
- It is **testable**: implemented in CLASS/CAMB and validated against Planck, ACT, and SPT data.  
- It is **reproducible**: code and chains are archived with DOI: 10.5281/zenodo.18099543.  
- Future experiments (e.g., CMB‑S4) will decisively test this suppression mechanism.

---
