# Series RLC Transient & Resonance Analysis Notes

## Circuit & Governing Relationships
For a series RLC circuit with resistance $R$, inductance $L$, capacitance $C$, and input voltage $V_s$:

* **Resonant Frequency ($f_0$):** The frequency where inductive reactance ($X_L = 2\pi f L$) equals capacitive reactance ($X_C = \frac{1}{2\pi f C}$), minimizing impedance and peaking AC current:
  $$f_0 = \frac{1}{2\pi\sqrt{LC}}$$

* **Damping Ratio ($\zeta$):** Determines whether the step response oscillates or settles smoothly:
  $$\zeta = \frac{R}{2}\sqrt{\frac{C}{L}}$$
  * $\zeta < 1$: **Underdamped** (oscillatory overshoot before settling)
  * $\zeta = 1$: **Critically damped** (fastest non-oscillatory response)
  * $\zeta > 1$: **Overdamped** (slower rise with no oscillation)

* **Discrete-Time Transient Stepping:** Capacitor voltage $v_C$ and inductor current $i_L$ are updated in small time steps (`dt = 1e-5 s`) via Euler integration using `dvc_dt = il(k-1) / C` and `dil_dt = (Vs - R * il(k-1) - vc(k-1)) / L`.

## Measured Case (`R = 10 Ohm`, `L = 0.1 H`, `C = 100 uF`, `Vs = 12 V`)
* **Resonant Frequency ($f_0$):** `50.33 Hz`
* **Damping Ratio ($\zeta$):** `0.1581` (`Underdamped`)
* **Peak Capacitor Voltage:** `19.29 V` (above the `12 V` step input due to underdamped ringing)
