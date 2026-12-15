# Series RLC Circuit Transient & Resonance Analyzer (MATLAB)

A MATLAB simulation script for analyzing a **series RLC circuit** across both time and frequency—modeling step-response damping behavior via Euler integration and plotting AC current magnitude across frequencies to highlight the resonant peak.

## Overview
This project models a series `R-L-C` network driven by a `12 V` DC step for transient analysis and a `1 Hz` to `200 Hz` frequency sweep for AC resonance analysis. It classifies damping (`Underdamped`, `Critically Damped`, or `Overdamped`) from the damping ratio and exports a two-panel summary figure.

## Simulation Results
* **Circuit Parameters:** `R = 10 Ohm`, `L = 0.1 H`, `C = 100 uF`, `Vs = 12 V`
* **Resonant Frequency (`f0`):** `50.33 Hz`
* **Damping Ratio (`zeta`):** `0.1581`
* **Damping Regime:** `Underdamped`
* **Peak Capacitor Voltage:** `19.29 V`

## Visual Output
![Series RLC Transient and Resonance Results](images/rlc_results.png)

## Repository Structure
* `rlc_transient_resonance.m` — Main MATLAB script for transient simulation, AC sweep, and plotting.
* `docs/circuit_analysis_notes.md` — Notes on resonant frequency, damping regimes, and numerical stepping.
* `images/rlc_results.png` — Exported 300-DPI step response and AC frequency response plot.

## How to Run
1. Open `rlc_transient_resonance.m` in **MATLAB** or **MATLAB Online**.
2. Modify `R`, `L`, `C`, or `Vs` to test different damping regimes and resonant frequencies.
3. Run the script to generate the plots and export `rlc_results.png`.
