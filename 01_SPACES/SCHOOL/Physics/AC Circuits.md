### Idea
In [[Direct-Current Circuits|DC Circuits]], a battery pushes charge steadily in **one direction**. In **Alternating-Current (AC) Circuits**, the source voltage and current flip back and forth sinusoidally (like the 60 Hz power coming out of a wall outlet, produced by AC generators from [[Faraday-Lenz Law]]).

Why do power grids use AC instead of DC? Because **transformers** only work with AC. They let power plants step voltage way up to send electricity long distances with low current (which slashes $I^2R$ heat loss in the power lines), and then step it back down to a safe voltage at your house.

The big twist in AC circuits is that **[[Inductance|inductors]] and [[Capacitors|capacitors]] no longer just settle down into steady state**. Because the current is constantly changing:
- Their opposition to current depends on the **frequency** of the AC source.
- They shift the **timing (phase)** so that voltage and current no longer peak at the same instant.

### Formally: Sinusoidal AC, Phasors, and RMS Values
An AC voltage source drives a sinusoidal voltage and current at angular frequency $\omega = 2\pi f$:
$$ v(t) = V \cos(\omega t) \qquad i(t) = I \cos(\omega t - \phi) $$
- **$V$ and $I$**: the **peak** (amplitude) voltage and current.
- **$\phi$**: the **phase angle** (how much the voltage leads the current).

**Phasors (The Geometry Shortcut):**
Adding sine waves that peak at different times is messy with trig identities. Instead, we represent each oscillating voltage or current as a rotating arrow called a **phasor** spinning counterclockwise at angular speed $\omega$ (its length is the peak amplitude, and its horizontal projection is the instantaneous value). That turns AC circuit math into simple 2D [[Vectors In Physics|vector addition]] (Pythagorean theorem and $\tan\phi$).

**Root-Mean-Square (RMS) Values:**
Over a full cycle, the average of AC current or voltage is **zero** (it spends equal time positive and negative), even though it obviously delivers energy! To measure effective strength, we use **rms** values—the DC voltage or current that would produce the exact same heating power in a resistor:
$$ I_{\text{rms}} = \frac{I}{\sqrt{2}} \qquad V_{\text{rms}} = \frac{V}{\sqrt{2}} $$
*(Fun fact: A "120 V" household outlet means $V_{\text{rms}} = 120\text{ V}$. The actual peak voltage swings between $+170\text{ V}$ and $-170\text{ V}$!)*

### Resistors, Inductors, and Capacitors in AC (Reactance)
Each component resists AC current in its own way, measured in **Ohms ($\Omega$)**:

**1. Resistor ($R$):**
- Voltage and current peak together (**in phase**, $\phi = 0$).
- $V_R = I R$ *(resistance doesn't depend on frequency).*

**2. Inductor ($L$) — Inductive Reactance ($X_L$):**
$$ X_L = \omega L = 2\pi f L \qquad V_L = I X_L $$
- Voltage **leads** current by $90^\circ$ ($\phi = +\frac{\pi}{2}$).
- *Intuition:* Inductors fight changes in current ($\mathcal{E} = -L\frac{di}{dt}$). At low frequency (DC, $\omega \to 0$), $X_L \to 0$ (acts like a plain wire). At high frequency, $X_L \to \infty$ (blocks rapid changes).

**3. Capacitor ($C$) — Capacitive Reactance ($X_C$):**
$$ X_C = \frac{1}{\omega C} = \frac{1}{2\pi f C} \qquad V_C = I X_C $$
- Voltage **lags** current by $90^\circ$ ($\phi = -\frac{\pi}{2}$, meaning current leads voltage by $90^\circ$).
- *Intuition:* At DC ($\omega \to 0$), $X_C \to \infty$ (acts like a broken wire). At high frequency, current flips back and forth before charge has time to build up, so $X_C \to 0$ (passes high frequencies easily).

| Component | Opposition ($\Omega$) | Peak Voltage | Phase Relationship | Low $\omega$ (DC) | High $\omega$ |
|---|---|---|---|---|---|
| **Resistor ($R$)** | $R$ | $V_R = IR$ | $v$ and $i$ **in phase** ($\phi = 0$) | $R$ | $R$ |
| **Inductor ($L$)** | $X_L = \omega L$ | $V_L = IX_L$ | $v$ **leads** $i$ by $90^\circ$ | Short (wire) | Open (blocks) |
| **Capacitor ($C$)** | $X_C = \dfrac{1}{\omega C}$ | $V_C = IX_C$ | $v$ **lags** $i$ by $90^\circ$ | Open (blocks) | Short (wire) |

**Memory Trick — "ELI the ICE man":**
- **ELI**: In an inductor (**L**), **E** (voltage) comes *before* **I** (current).
- **ICE**: In a capacitor (**C**), **I** (current) comes *before* **E** (voltage).

### Series L-R-C AC Circuit (Impedance)
When a resistor, inductor, and capacitor are wired in **series** with an AC source, all three carry the **same current** $i(t)$. Putting the current phasor along the horizontal axis:
- $V_R$ points **right** ($0^\circ$),
- $V_L$ points **up** ($+90^\circ$),
- $V_C$ points **down** ($-90^\circ$).

Because $V_L$ and $V_C$ point in exact opposite directions, they partially cancel each other out! Adding the phasors with the Pythagorean theorem gives:
$$ V = \sqrt{V_R^2 + (V_L - V_C)^2} $$

**Impedance ($Z$):**
Impedance is the total combined opposition of the circuit to AC current (measured in **Ohms, $\Omega$**):
$$ Z = \sqrt{R^2 + (X_L - X_C)^2} = \sqrt{R^2 + \left(\omega L - \frac{1}{\omega C}\right)^2} $$

**AC Ohm's Law:**
$$ V = I Z \qquad \text{and} \qquad V_{\text{rms}} = I_{\text{rms}} Z $$

**Phase Angle ($\phi$):**
$$ \tan\phi = \frac{V_L - V_C}{V_R} = \frac{X_L - X_C}{R} \qquad \cos\phi = \frac{R}{Z} $$
- **$X_L > X_C$ ($\phi > 0$):** Circuit is more **inductive** (source voltage leads current).
- **$X_C > X_L$ ($\phi < 0$):** Circuit is more **capacitive** (source voltage lags current).

*Watch out:* At any single instant, Kirchhoff's loop rule still holds ($v = v_R + v_L + v_C$), **but** peak amplitudes do **not** add linearly ($V \neq V_R + V_L + V_C$). In fact, $V_L$ or $V_C$ individually can be **bigger** than the source voltage $V$, since they cancel each other out!

### Power in AC Circuits
Ideal inductors and capacitors consume **zero average power**. They just absorb energy from the source for a quarter-cycle (storing it in their magnetic or electric fields) and hand it right back on the next quarter-cycle. **Only the resistor** permanently dissipates energy as heat!

**Average Power ($P_{\text{av}}$):**
$$ P_{\text{av}} = V_{\text{rms}} I_{\text{rms}} \cos\phi = \frac{1}{2} V I \cos\phi = I_{\text{rms}}^2 R $$
- **Power Factor ($\cos\phi = R/Z$):** Tells you what fraction of the apparent power ($V_{\text{rms}}I_{\text{rms}}$) actually does useful work.
  - Pure resistor: $\phi = 0 \implies \cos\phi = 1$ (all power is useful).
  - Pure inductor or capacitor: $\phi = \pm 90^\circ \implies \cos\phi = 0$ (zero average power).
  - Power companies want $\cos\phi$ close to $1$: a low power factor requires higher current in the wires to deliver the same power, wasting extra energy as $I^2R$ heat in the transmission lines.

### Resonance in AC Circuits
Just like pushing a swing at its natural frequency (see [[Oscillatory Motion]]), driving a series L-R-C circuit at the exact frequency where the inductive and capacitive reactances cancel out produces **Resonance**:
$$ X_L = X_C \quad \Rightarrow \quad \omega_0 L = \frac{1}{\omega_0 C} $$

**Resonant Frequency:**
$$ \omega_0 = \frac{1}{\sqrt{LC}} \qquad f_0 = \frac{1}{2\pi\sqrt{LC}} $$
*(Notice this is the exact same natural frequency as an undamped L-C oscillator in [[Inductance]]!)*

**At Resonance:**
1. $X_L - X_C = 0$, so **impedance is at its minimum**: $Z = R$.
2. **Current is at its maximum**: $I_{\max} = V/R$.
3. **Phase angle is zero** ($\phi = 0$, power factor $\cos\phi = 1$), so voltage and current are completely in phase and average power is maximized.

**Application (Radio Tuning):**
Tuning a radio adjusts $C$ (or $L$) so that $f_0$ matches the frequency of one station. That station drives a large current at resonance while all other frequencies face huge impedance and get ignored. A smaller $R$ makes the resonance peak taller and narrower (sharper tuning).

### Transformers
A **transformer** uses [[Inductance|mutual inductance]] (and [[Faraday-Lenz Law]]) to change an AC voltage up or down. It consists of two coils—a **primary** ($N_1$ turns) and a **secondary** ($N_2$ turns)—wrapped around a shared iron core so the same changing magnetic flux passes through both.

Because $\mathcal{E} = -N\frac{d\Phi_B}{dt}$ with the same $\frac{d\Phi_B}{dt}$ in both coils:
$$ \frac{V_2}{V_1} = \frac{N_2}{N_1} $$
- **Step-up transformer** ($N_2 > N_1$): raises voltage ($V_2 > V_1$) and lowers current ($I_2 < I_1$).
- **Step-down transformer** ($N_2 < N_1$): lowers voltage ($V_2 < V_1$) and raises current ($I_2 > I_1$).

**Ideal Transformer ([[Conservation of Energy]]):**
Assuming negligible heat loss, power in equals power out ($P_1 = P_2$):
$$ V_1 I_1 = V_2 I_2 \quad \Rightarrow \quad \frac{I_2}{I_1} = \frac{N_1}{N_2} $$
*(Note: Transformers **do not work on DC**. A steady DC current creates a constant magnetic flux with $\frac{d\Phi_B}{dt} = 0$, inducing zero voltage in the secondary coil.)*

### Related
- [[Electromagnetic Waves]]
- [[Direct-Current Circuits]]
- [[Inductance]]
- [[Faraday-Lenz Law]]
- [[Capacitors]]
- [[Current, Resistance, and Electromotive Force]]
- [[Oscillatory Motion]]
- [[Conservation of Energy]]
- [[Vectors In Physics]]

#physics #electromagnetism #circuits #fall2026
