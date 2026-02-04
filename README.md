<h1 align="center">📈 CMOS Differential Amplifier Design</h1>

<p align="center">
Analog Circuit Design • LTSpice • PCB • Hardware Validation
</p>

---

## 🔍 Project Overview

This project presents the **design, simulation, and hardware implementation** of a two-stage differential amplifier with current mirror biasing and push-pull output stage.

Developed as part of the **ELE313 Electronics II Laboratory**, the project demonstrates a complete analog design workflow:

✔️ Theory  
✔️ Simulation  
✔️ Breadboard Testing  
✔️ PCB Fabrication  
✔️ Lab Validation  

📄 A full detailed report is included in this repository.

---

## 🎯 Design Objectives

- Voltage Gain ≥ 100 V/V  
- Bandwidth > 100 kHz  
- High CMRR and PSRR  
- Stable biasing using current mirrors  
- Load-driving capable output stage  

---

## ⚙️ Circuit Architecture
<p align="center">
<img width="1251" height="679" alt="image" src="https://github.com/user-attachments/assets/fc7fd609-6f43-4b9b-a6bc-bbefa6db12f1" />
</p>

### 1️⃣ Current Mirror
Provides a stable ~1 mA reference current for biasing.

### 2️⃣ Differential Pair
Matched BJTs ensure symmetrical operation and strong differential gain.

### 3️⃣ Push-Pull Output Stage
Improves load driving and minimizes distortion.

---

## 📊 Key Performance Metrics

| Parameter | Measured Result |
|--------|--------|
| Voltage Gain | 114–120 V/V |
| Bandwidth (-3 dB) | ~1.5–1.7 MHz |
| CMRR | ~97 dB |
| PSRR | ~5.2 dB |
| Power Consumption | ~67 mW |

---

## 🧪 Simulation

Performed in **LTSpice**:

- DC Operating Point  
- Gain Analysis  
- Frequency Response  
- CMRR & PSRR  
- Load Testing  

Simulation closely matched hardware results.

---

## 🛠️ PCB Design

Designed in **KiCad** with focus on:

- Compact layout  
- Low noise routing  
- Proper grounding  
- Clean signal paths  

### 📷 PCB Preview

<p align="center">
<img width="378" height="379" alt="image" src="https://github.com/user-attachments/assets/ee355e38-e819-4dac-889a-15f768df4a9b" />
<img width="426" height="292" alt="image" src="https://github.com/user-attachments/assets/edbfe1b6-6aaf-4f27-962f-a29a284b0828" />

</p>

---

## 🧪 Laboratory Validation

Tested using:

- Signal Generator  
- Oscilloscope  
- Breadboard Prototyping  

Measured gain aligned closely with simulation, confirming design reliability.

---


## 📚 References

Sedra/Smith, Razavi, and multiple analog design resources.  
See full report for citations.

---

## 👩‍💻 Author

**Betül Atalay**  
Electrical & Electronics Engineering  
Hacettepe University

---

⭐ If you find this project interesting, consider starring the repo!

