# 3-Op-Amp Instrumentation Amplifier: Design and LTspice Simulation

## 🎯 Project Objective

Design and simulate an instrumentation amplifier in LTspice to condition weak differential signals such as ECG. The circuit amplifies a low-voltage differential input (10 mV) to a readable level (~1 V) while rejecting common-mode noise like 50/60 Hz AC mains interference, and is followed by filtering to remove high-frequency artifacts.

The design is evaluated through three simulations: transient gain, CMRR (common-mode rejection ratio) and an AC frequency sweep.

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
