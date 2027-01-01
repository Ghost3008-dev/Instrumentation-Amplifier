# Analog Front-End (AFE) Signal Conditioner for ECG Sensors

## 🎯 Project Objective
Designed and simulated a complete Analog Front-End (AFE) in LTspice to condition weak biological signals. The objective is to amplify a low-voltage differential signal (10mV) to a readable logic level (~1V) while rejecting environmental Common-Mode Noise (e.g., 50Hz/60Hz AC mains) and filtering out high-frequency artifacts.

## 🛠️ Circuit Architecture (3-Stage Design)
1. **High-Impedance Input Buffer:** Prevents loading of the sensitive biological sensor.
2. **Difference Amplifier:** Rejects common-mode noise (CMRR) and provides a clean single-ended output. 
3. **Passive RC Low-Pass Filter:** Eliminates high-frequency noise and stabilizes the final signal.

---

## 🧮 Design Mathematics 

**1. Instrumentation Amplifier Gain:**
* Formula: Gain = [1 + (2 * R_feedback / Rgain)] * [R2 / R1]
* Component Values: R_feedback = 50kΩ, Rgain = 1kΩ, R1 = 10kΩ, R2 = 10kΩ
* Calculation: Gain = [1 + (100k / 1k)] * 1 = 101
* **Expected Output:** 10mV Input * 101 Gain = 1.01V

**2. Low-Pass Filter Cutoff Frequency (fc):**
* Formula: fc = 1 / (2 * π * R * C)
* Component Values: R = 10kΩ, C = 100nF
* Calculation: fc = 1 / (2 * 3.1415 * 10000 * 0.0000001) = ~160 Hz

---

## 📊 Simulation Test Benches & Results

### Test 1: Differential Signal Amplification (Transient Analysis)
* **Setup:** Applied a 10mV peak-to-peak differential biological signal at 20Hz.
* **Result:** The circuit successfully amplified the signal to ~1V peak.
* **Key Takeaway:** Proves the calculated differential gain of 101 is accurate and the op-amps are correctly biased in their linear region.
![Gain Plot](transient_gain_plot.png)

### Test 2: Common-Mode Rejection Ratio (CMRR)
* **Setup:** Applied an identical 5mV signal to both inputs simultaneously to simulate environmental noise.
* **Result:** The output flatlines in the pico-volt (pV) range.
* **Key Takeaway:** Demonstrates that the symmetrical matching of the 10kΩ resistors in the difference amplifier perfectly rejects common-mode interference.
![CMRR Plot](cmrr_plot.png)

### Test 3: Frequency Response (AC Sweep / Bode Plot)
* **Setup:** Ran an AC sweep from 1Hz to 10kHz to test the RC filter behavior.
* **Result:** The magnitude plot remains flat (0dB) in the passband and exhibits a -20dB/decade roll-off.
* **Key Takeaway:** Validates that the filter cutoff frequency is exactly ~160Hz, effectively blocking high-frequency artifacts while allowing the 20Hz ECG signal to pass.
![Bode Plot](bode_plot.png)
