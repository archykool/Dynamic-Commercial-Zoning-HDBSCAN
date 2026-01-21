# Transit and Structure: Localized Income Premiums Across NYC's Micro-Agglomeration Zones

[![Python](https://img.shields.io/badge/Python-3.9%2B-blue)](https://www.python.org/)
[![GeoPandas](https://img.shields.io/badge/GeoPandas-0.9-green)](https://geopandas.org/)
[![HDBSCAN](https://img.shields.io/badge/HDBSCAN-Clustering-orange)](https://github.com/scikit-learn-contrib/hdbscan)
[![Statsmodels](https://img.shields.io/badge/Statsmodels-Econometrics-blueviolet)](https://www.statsmodels.org/)

> **Quantified transit ROI and distance decay using Gravity Models on 280k POIs.**

---

### 🏆 Instructor Feedback
> *"Really, really sound project that showcases a tremendous understanding of the methods, and a real talent for spatial analysis."*
>
> — **Prof. Paul Torrens**, NYU CUSP

---

## 📄 Abstract

**Beyond Zipcodes: Defining Functional Economic Zones**

The complex economic landscape of New York City is often oversimplified by traditional econometric models that rely on arbitrary administrative boundaries (e.g., Zipcodes), leading to the **Modifiable Areal Unit Problem (MAUP)**.

This project implements a **bottom-up GeoAI approach** by employing **HDBSCAN** (Hierarchical Density-Based Spatial Clustering) to define **Micro-Agglomeration Zones (MAZs)** based on the actual density of **280,551 commercial Points of Interest (POIs)**. We aim to quantify the localized contribution elasticity of transit accessibility and commercial structure on average income.

**Key Findings:**
* **Infrastructure ROI:** Transit investment yields the highest marginal economic return in **peripheral areas** (unsaturated zones) rather than the saturated city center.
* **Commercial Resilience:** Diversity in commercial structure significantly outweighs specialization in driving local income premiums.
* **Spatial Interaction:** Validated a **Distance-Density Decay (Gravity Model)**, revealing that "Food & Drinks" sectors exhibit the lowest distance sensitivity to transit hubs, serving as resilient anchors for development.

---

## 📽️ Project Presentation

<div align="center">
  <p><i>👀 Reading Order: Left ➡️ Right, then Down ⬇️</i></p>
</div>

<table>
  <tr>
    <td width="50%" align="center">
      <img src="Slides/Slide1.PNG" alt="Slide 1" width="100%">
    </td>
    <td width="50%" align="center">
      <img src="Slides/Slide2.PNG" alt="Slide 2" width="100%">
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="Slides/Slide3.PNG" alt="Slide 3" width="100%">
    </td>
    <td width="50%" align="center">
      <img src="Slides/Slide4.PNG" alt="Slide 4" width="100%">
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="Slides/Slide5.PNG" alt="Slide 5" width="100%">
    </td>
    <td width="50%" align="center">
      <img src="Slides/Slide6.PNG" alt="Slide 6" width="100%">
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="Slides/Slide7.PNG" alt="Slide 7" width="100%">
    </td>
    <td width="50%" align="center">
      <img src="Slides/Slide8.PNG" alt="Slide 8" width="100%">
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="Slides/Slide9.PNG" alt="Slide 9" width="100%">
    </td>
    <td width="50%" align="center">
      <br><sub>End of Presentation</sub>
    </td>
  </tr>
</table>

---

*Project conducted for CUSP-GX 8043: Advanced Spatial Analytics, NYU (Fall 2025).*
