# Semiconductor-Device-Characterization-and-Modeling-using-Cadence-and-MATLAB

# ⚡ GM/Id Methodology for Advanced MOSFET Characterization 🔬

<div align="center">

![MOSFET](https://img.shields.io/badge/Technology-MOSFET_Characterization-blue?style=for-the-badge)
![Cadence](https://img.shields.io/badge/Tools-Cadence_Virtuoso-red?style=for-the-badge)
![MATLAB](https://img.shields.io/badge/Analysis-MATLAB-orange?style=for-the-badge)

**Rahul Kumar**  
B.Tech - Electronics & Communication Engineering  
Puducherry Technological University

</div>

---

## 📋 Overview

This project presents the **GM/Id methodology** for accurate MOSFET characterization and analog circuit design. As MOSFET sizes scale down, traditional square law equations fail due to short channel effects. The GM/Id technique provides a unified approach where **hand calculations match simulation results**.

---

## ⚠️ The Problem: Square Law Limitations

As we advance to **smaller MOSFET sizes**, new phenomena emerge:
- **Short Channel Effects**
- **Drain Induced Barrier Lowering (DIBL)**  
- **Channel Length Modulation**
- **Length/Width effects on threshold voltage**
- **Reverse Drain Induced Barrier Lowering**

**❌ Traditional Design Flow**: Specifications & results **don't match**

**✅ GM/Id Design Flow**: Both hand calculations and simulator use **same model** → Specifications **match** with results

---

## 📊 GM/Id Methodology Implementation

### Required Plots for GM/Id Technique:
- **GM/Id vs VGS** - Transconductance efficiency
- **fT vs GM/Id** - Transit frequency analysis  
- **fT(GM/Id) vs GM/Id** - Frequency optimization
- **VGS vs GM/Id** - Bias point selection

### 🔬 MOSFET Characterization Process

**Challenge**: Direct GM/Id plotting in Cadence is **not straightforward**  
**Solution**: Plot against VGS first, then transform using MATLAB

---

## 🔵 NMOS Characterization

### Circuit Setup & Data Extraction
- Used **`.scs method`** to save all MOSFET parameters
- VGS sweep analysis across full range
- **Parametric Analysis**: Length sweep with **80nm linear steps**

### Key Analysis Plots Generated:
- **Id vs VGS**: Current characteristics
- **CGG vs VGS**: Gate capacitance analysis
- **Multiple parameters**: Comprehensive extraction
- **Parametric sweeps**: Different device lengths

---

## 🔴 PMOS Characterization  

### Implementation
- **Circuit Diagram**: PMOS characterization setup
- **Negative VGS sweeps** for proper PMOS operation
- **Complementary analysis** to NMOS data
- **GM/Id plots**: Optimization curves generated

---

## 💻 Cadence & MATLAB Integration

### 🌊 Ocean Scripting Workflow

**Step 1**: Save ADE as Ocean Script (`.ocn` extension)

**Step 2**: Add data extraction command:
```
ocnPrint(?output "/Directory/for/saving/file_name.dat"
?numberNotation 'scientific
getData("NM0:id"), getData("NM0:gm"))
```

**Step 3**: Use created `.dat` file for MATLAB plotting and analysis

### 🔢 MATLAB Code Integration
``` % Import Cadence data
data = importdata('characterization_data.dat');
id = data(:,1); % Drain current
gm = data(:,2); % Transconductance
gmid = gm ./ id; % Calculate GM/Id

% Generate optimization plots
plot(gmid, ft); title('fT vs GM/Id');
plot(vgs, gmid); title('VGS vs GM/Id');
```

---

## 📈 Results & Benefits

| Aspect | Traditional Method | GM/Id Method |
|--------|-------------------|--------------|
| **Accuracy** | Poor in advanced nodes | Excellent across all nodes |
| **Design Flow** | Specifications mismatch | Perfect specification match |
| **Node Compatibility** | Limited | Works for all technologies |
| **Optimization** | Manual | Systematic data-driven |

### Key Achievements:
✅ Unified design model  
✅ Hand calculation accuracy  
✅ Advanced node compatibility  
✅ Systematic optimization  
✅ Reduced design iterations  

---

## 🎥 Complete Presentation

<div align="center">
  <a href="https://docs.google.com/presentation/d/1-0jhx-U3N6cgNTzoLPHJ-ClEuwOa9run/edit?usp=drive_link&ouid=113667438602278727654&rtpof=true&sd=true">
    <img src="https://img.shields.io/badge/📥_Download_Complete_Presentation-PowerPoint-D83B01?style=for-the-badge&logo=microsoftpowerpoint&logoColor=white" alt="GM/Id Presentation" />
  </a>
  <p><strong>Click above to download the complete presentation with detailed analysis and plots</strong></p>
</div>

---

## 📞 Contact & Collaboration

- 📧 Email: rsdsrahul45665@gmail.com  
- 🐙 Linkedin: https://www.linkedin.com/in/rahulkumar4566
<div align="center">
  <h3>Project Chetna Presentation</h3>
  <a href="https://www.linkedin.com/in/rahulkumar4566">
    <img src="https://img.shields.io/badge/LinkedIN URL-blue?style=for-the-badge&logo=googledocs&logoColor=white" alt="" />
  </a>

</div>
---
