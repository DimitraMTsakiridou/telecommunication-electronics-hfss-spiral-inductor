# HFSS Spiral Inductor Simulation

**Course:** Telecommunication Electronics  
**Department:** Electrical and Computer Engineering, Aristotle University of Thessaloniki (AUTH)  
**Semester:** 8th  
**Author:** Dimitra Maria Tsakiridou  
**Instructor:** Dr. Dimitrios Karatzidis  
**Date:** May 23, 2024  

---

## 📘 Project Overview
This project focuses on the design and simulation of a **square spiral inductor** using **ANSYS HFSS**.  
The objective was to model a 1-turn copper inductor on a silicon substrate, analyze its electromagnetic behavior across a wide frequency range, and extract its key performance parameters (S-parameters, inductance, resistance, and quality factor).

---

## 🧠 Simulation Setup

**Design Parameters:**
- Geometry: 1-turn square spiral  
- Outer diameter: 180 μm  
- Line width: 13 μm  
- Substrate: Silicon (700 μm thick)  
- Oxide: SiO₂ (14 μm thick)  
- Metal layers:  
  - Metal 8 (underpass): 0.7 μm Cu  
  - Metal 9 (spiral): 3.3 μm Cu  
- Via: Cu (square cross-section, 13 μm)  
- Simulation Frequency Range: 1 GHz – 150 GHz  

**Boundary conditions:**
- Perfect conductor (PEC) for the ground plane  
- Radiation boundary around the air box  

The entire 3D structure includes the substrate, oxide layer, passivation, spiral, vias, and ground ring. The simulation was performed using the **Driven Terminal** setup in HFSS.

---

## 📈 Results Summary

### S-Parameters
- **S11** shows the reflection characteristics of the inductor and indicates good impedance matching over most of the frequency range.  
- **S12** represents power transmission between the ports, remaining low (below -20 dB), which confirms stable coupling behavior.

### Derived Parameters
- **L (Inductance):** Changes sign around 40 GHz, corresponding to a phase inversion of the induced current.  
- **R (Resistance):** Remains low except for a peak near 40 GHz, where losses temporarily increase.  
- **Q (Quality Factor):** Increases up to 40 GHz, then decreases slightly and stabilizes beyond 90 GHz.

---

## 🧩 Conclusions
The HFSS simulation confirms that the designed spiral inductor performs effectively at high frequencies with minimal reflective losses and stable inductive response.  
This study demonstrates the importance of accurate modeling in RF integrated circuit design and provides a solid basis for further optimization of on-chip inductors.

---

## 📎 Files Included
- `HFSS_Spiral_Inductor_B.pdf` – Full report with geometry, setup steps, and simulation results.
- (Optional) `.hfss` design file (if included)

---

## 💬 Notes
This project was part of the **8th semester course "Telecommunication Electronics"** at the **School of Electrical and Computer Engineering, Aristotle University of Thessaloniki (AUTH)**.

