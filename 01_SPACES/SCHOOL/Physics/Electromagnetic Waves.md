### Idea
Electromagnetic waves are the direct mathematical consequence of coupling [[Faraday-Lenz Law]] with the [[Sources of Magnetic Field|Ampère-Maxwell Law]]. In free space (no charges, no conduction currents), Maxwell's equations link time derivatives of $\vec{E}$ and $\vec{B}$ to their spatial derivatives:
- A time-varying $\vec{B}$ induces a circulating $\vec{E}$ ($\nabla \times \vec{E} = -\frac{\partial\vec{B}}{\partial t}$).
- A time-varying $\vec{E}$ (displacement current) induces a circulating $\vec{B}$ ($\nabla \times \vec{B} = \mu_0\varepsilon_0\frac{\partial\vec{E}}{\partial t}$).

When an electric charge **accelerates**, it launches a coupled disturbance of $\vec{E}$ and $\vec{B}$ that continuously regenerates itself as it propagates through vacuum at speed $c = 1/\sqrt{\varepsilon_0\mu_0} \approx 3.00 \times 10^8\text{ m/s}$. Because $\varepsilon_0$ and $\mu_0$ come purely from electrostatic and magnetostatic measurements, Maxwell's calculation unified electricity, magnetism, and optics—proving light is an **electromagnetic (EM) wave**.

### Formally: Deriving the Wave Equation from Maxwell's Equations
In vacuum ($\rho = 0$, $\vec{J} = 0$), Maxwell's equations are:

| Law | Integral Form | Differential Form |
|---|---|---|
| **Gauss's Law ($\vec{E}$)** | $\oint \vec{E}\cdot d\vec{A} = 0$ | $\nabla \cdot \vec{E} = 0$ |
| **Gauss's Law ($\vec{B}$)** | $\oint \vec{B}\cdot d\vec{A} = 0$ | $\nabla \cdot \vec{B} = 0$ |
| **Faraday-Lenz Law** | $\oint \vec{E}\cdot d\vec{l} = -\dfrac{d\Phi_B}{dt}$ | $\nabla \times \vec{E} = -\dfrac{\partial \vec{B}}{\partial t}$ |
| **Ampère-Maxwell Law** | $\oint \vec{B}\cdot d\vec{l} = \mu_0\varepsilon_0\dfrac{d\Phi_E}{dt}$ | $\nabla \times \vec{B} = \mu_0\varepsilon_0\dfrac{\partial \vec{E}}{\partial t}$ |

**1D Plane-Wave Derivation (Standard Physics 2 Method):**
Consider a plane wave propagating along the $x$-axis with $\vec{E} = E_y(x,t)\hat{j}$ and $\vec{B} = B_z(x,t)\hat{k}$ (uniform across any $yz$-plane).
1. Applying Faraday's Law to an infinitesimal rectangular loop of width $dx$ in the $xy$-plane (or taking the $z$-component of $\nabla\times\vec{E} = -\partial\vec{B}/\partial t$) yields:
$$ \frac{\partial E_y}{\partial x} = -\frac{\partial B_z}{\partial t} $$
2. Applying the Ampère-Maxwell Law to an infinitesimal rectangular loop of width $dx$ in the $xz$-plane (or taking the $y$-component of $\nabla\times\vec{B} = \mu_0\varepsilon_0\partial\vec{E}/\partial t$) yields:
$$ -\frac{\partial B_z}{\partial x} = \mu_0\varepsilon_0 \frac{\partial E_y}{\partial t} $$
3. Differentiate equation (1) with respect to $x$ and equation (2) with respect to $t$. Since mixed [[Partial Derivative|partial derivatives]] commute ($\frac{\partial^2 B_z}{\partial x\,\partial t} = \frac{\partial^2 B_z}{\partial t\,\partial x}$), $B_z$ cancels out:
$$ \frac{\partial^2 E_y}{\partial x^2} = \mu_0\varepsilon_0 \frac{\partial^2 E_y}{\partial t^2} \qquad \text{and similarly} \qquad \frac{\partial^2 B_z}{\partial x^2} = \mu_0\varepsilon_0 \frac{\partial^2 B_z}{\partial t^2} $$
4. Comparing directly to the canonical 1D wave equation $\dfrac{\partial^2 f}{\partial x^2} = \dfrac{1}{v^2}\dfrac{\partial^2 f}{\partial t^2}$ gives the vacuum wave speed:
$$ c = \frac{1}{\sqrt{\varepsilon_0\mu_0}} \approx 2.998 \times 10^8\text{ m/s} $$

**3D Vector-Calculus Form:**
Taking the [[Divergence and Curl|curl]] of Faraday's Law and using the identity $\nabla\times(\nabla\times\vec{E}) = \nabla(\nabla\cdot\vec{E}) - \nabla^2\vec{E}$ with $\nabla\cdot\vec{E} = 0$:
$$ \nabla^2 \vec{E} = \mu_0\varepsilon_0 \frac{\partial^2 \vec{E}}{\partial t^2} \qquad \nabla^2 \vec{B} = \mu_0\varepsilon_0 \frac{\partial^2 \vec{B}}{\partial t^2} $$

### Sinusoidal Plane Waves & Field Relations
A sinusoidal plane wave traveling in the $+x$-direction with $\vec{E}$ polarized along $\hat{j}$ and $\vec{B}$ along $\hat{k}$ has the form:
$$ \vec{E}(x,t) = E_{\max}\cos(kx - \omega t)\,\hat{j} $$
$$ \vec{B}(x,t) = B_{\max}\cos(kx - \omega t)\,\hat{k} $$
where the wave number is $k = \frac{2\pi}{\lambda}$, angular frequency is $\omega = 2\pi f$, and dispersion relation in vacuum is $c = \lambda f = \frac{\omega}{k}$.

**Calculus Proof of $E = cB$ and Phase Lock:**
Substitute $E_y$ and $B_z$ directly into $\dfrac{\partial E_y}{\partial x} = -\dfrac{\partial B_z}{\partial t}$:
$$ -k E_{\max}\sin(kx - \omega t) = -\omega B_{\max}\sin(kx - \omega t) \implies \frac{E_{\max}}{B_{\max}} = \frac{\omega}{k} = c $$
Thus at every point and instant in vacuum, $\vec{E}$ and $\vec{B}$ are **in phase** and locked by:
$$ E(x,t) = cB(x,t) \qquad E_{\max} = cB_{\max} \qquad E_{\text{rms}} = cB_{\text{rms}} $$

**General 3D Plane Wave (Wave Vector $\vec{k}$):**
For propagation along unit vector $\hat{k}$ ($\vec{k} = k\hat{k}$):
$$ \vec{E}(\vec{r},t) = \vec{E}_{\max}\cos(\vec{k}\cdot\vec{r} - \omega t) \qquad \vec{B}(\vec{r},t) = \vec{B}_{\max}\cos(\vec{k}\cdot\vec{r} - \omega t) $$
- **Transverse Proof:** Applying $\nabla\cdot\vec{E} = 0$ and $\nabla\cdot\vec{B} = 0$ immediately yields $\vec{k}\cdot\vec{E} = 0$ and $\vec{k}\cdot\vec{B} = 0$ — both fields are strictly perpendicular to the direction of propagation.
- **Right-Hand Rule (Orientation):** The fields and propagation vector always satisfy:
$$ \vec{B} = \frac{1}{c}(\hat{k} \times \vec{E}) \qquad \text{and} \qquad \hat{k} = \frac{\vec{E} \times \vec{B}}{|\vec{E} \times \vec{B}|} $$
*(Watch the signs on exams! If a wave travels in $-x$ with argument $kx + \omega t$ and $\vec{E}$ along $+\hat{j}$, then $\vec{B}$ must point along $-\hat{k}$ so that $\vec{E}\times\vec{B}$ points along $-\hat{i}$.)*

### Electromagnetic Waves in Linear Dielectric Matter
In a homogeneous, isotropic linear dielectric with permittivity $\varepsilon = \kappa\varepsilon_0$ and permeability $\mu = K_m\mu_0$ (see [[Capacitance and Dielectrics]] and [[Sources of Magnetic Field]]), replacing $\varepsilon_0 \to \varepsilon$ and $\mu_0 \to \mu$ in Maxwell's equations gives:
$$ v = \frac{1}{\sqrt{\varepsilon\mu}} = \frac{c}{\sqrt{\kappa K_m}} = \frac{c}{n} $$
- **Index of Refraction:** $n = \dfrac{c}{v} = \sqrt{\kappa K_m} \approx \sqrt{\kappa}$ *(for non-magnetic dielectrics where $K_m \approx 1$)*.
- **Field Ratio in Matter:** $E = vB = \dfrac{c}{n}B$.
- **Boundary Behavior:** Crossing into a medium leaves the **frequency $f$** (and $\omega$) **unchanged** (set by the source), while speed and wavelength scale down by $n$:
$$ \lambda = \frac{\lambda_0}{n} \qquad k = n k_0 $$

### Energy Density, Poynting Vector, and Intensity
From [[Capacitors]] and [[Inductance]], the instantaneous electric and magnetic energy densities in vacuum are:
$$ u_E = \frac{1}{2}\varepsilon_0 E^2 \qquad u_B = \frac{B^2}{2\mu_0} $$
Substituting $B = E/c$ and $c^2 = 1/(\varepsilon_0\mu_0)$ proves that **energy is always split equally** between $\vec{E}$ and $\vec{B}$:
$$ u_B = \frac{E^2}{2\mu_0 c^2} = \frac{1}{2}\varepsilon_0 E^2 = u_E \implies u_{\text{total}} = u_E + u_B = \varepsilon_0 E^2 = \frac{B^2}{\mu_0} $$

**The Poynting Vector ($\vec{S}$):**
Gives the instantaneous energy flux (power per unit area, in $\text{W/m}^2$) and points in the direction of energy transport:
$$ \vec{S} = \frac{1}{\mu_0}\left(\vec{E} \times \vec{B}\right) $$
For a plane wave in vacuum, $S(x,t) = \frac{EB}{\mu_0} = c\varepsilon_0 E^2 = c\,u_{\text{total}}(x,t)$. The total instantaneous power crossing any open surface $A$ is the [[Surface Integrals|surface integral]]:
$$ P = \iint_A \vec{S} \cdot d\vec{A} $$

**Intensity ($I$) via Time Averaging:**
For a sinusoidal wave, $S(x,t) = \frac{E_{\max}B_{\max}}{\mu_0}\cos^2(kx - \omega t)$. Integrating over one full period $T = 2\pi/\omega$:
$$ \langle \cos^2(kx - \omega t) \rangle = \frac{1}{T}\int_0^T \cos^2(kx - \omega t)\,dt = \frac{1}{2} $$
This defines the **intensity** $I = S_{\text{av}}$ (and links directly to rms amplitudes $E_{\text{rms}} = E_{\max}/\sqrt{2}$, $B_{\text{rms}} = B_{\max}/\sqrt{2}$):
$$ I = S_{\text{av}} = \frac{E_{\max}B_{\max}}{2\mu_0} = \frac{E_{\max}^2}{2\mu_0 c} = \frac{1}{2}\varepsilon_0 c E_{\max}^2 = \frac{E_{\text{rms}}B_{\text{rms}}}{\mu_0} = \varepsilon_0 c E_{\text{rms}}^2 = c\,u_{\text{av}} $$

**Isotropic Point Source (Inverse-Square Law):**
Integrating $\vec{S}_{\text{av}}$ over a concentric sphere of radius $r$ around a source of average power $P$:
$$ P = \oint \vec{S}_{\text{av}}\cdot d\vec{A} = I(4\pi r^2) \implies I = \frac{P}{4\pi r^2} $$
*(Since $I \propto E_{\max}^2$, the field amplitudes of a spherical wave fall off as $E_{\max} \propto 1/r$ and $B_{\max} \propto 1/r$.)*

### Momentum Flux and Radiation Pressure
Electromagnetic waves carry linear [[Momentum]] in the direction of $\vec{S}$. Energy $dU$ transported at speed $c$ carries momentum $dp = dU/c$, giving:
- **Momentum density** (momentum per unit volume): $g = \dfrac{u}{c} = \dfrac{S}{c^2} = \varepsilon_0|\vec{E}\times\vec{B}|$
- **Momentum flux** (momentum flow per unit area per unit time): $\dfrac{1}{A}\dfrac{dp}{dt} = \dfrac{S}{c}$

Applying Newton's 2nd Law ($F = dp/dt$) to a beam of average intensity $I$ hitting a flat surface of area $A$ at normal incidence:
- **Complete absorption:** The wave loses all momentum $dp = dU/c$:
$$ F_{\text{rad}} = \frac{dp}{dt} = \frac{1}{c}\frac{dU}{dt} = \frac{IA}{c} \implies p_{\text{rad}} = \frac{F_{\text{rad}}}{A} = \frac{I}{c} $$
- **Complete reflection:** Momentum reverses ($\Delta p = 2\,dU/c$), doubling the impulse:
$$ F_{\text{rad}} = \frac{2IA}{c} \implies p_{\text{rad}} = \frac{2I}{c} $$
- **Partial reflection** (fraction $R$ reflected, $1 - R$ absorbed):
$$ p_{\text{rad}} = (1 + R)\frac{I}{c} $$

### Standing Electromagnetic Waves
When a plane wave propagating in $-x$ reflects off a perfect conducting plane at $x = 0$, the boundary condition $E_{\parallel}(0,t) = 0$ forces a $180^\circ$ phase flip in $\vec{E}$ (while $\vec{B}$ does *not* flip so that $\vec{E}_{\text{ref}}\times\vec{B}_{\text{ref}}$ points along $+\hat{x}$):
$$ E_y(x,t) = E_{\max}\cos(kx - \omega t) - E_{\max}\cos(kx + \omega t) = 2E_{\max}\sin(kx)\sin(\omega t) $$
$$ B_z(x,t) = B_{\max}\cos(kx - \omega t) + B_{\max}\cos(kx + \omega t) = 2B_{\max}\cos(kx)\cos(\omega t) $$
*(Using $\cos(\alpha \mp \beta)$ sum-to-product identities. Verify by differentiation that these still satisfy $\frac{\partial E_y}{\partial x} = -\frac{\partial B_z}{\partial t}$!)*

**Key Consequences:**
- **$E$-nodal planes:** $\sin(kx) = 0 \implies x = n\dfrac{\lambda}{2}$ ($n = 0, 1, 2, \dots$), spaced by $\lambda/2$.
- **$B$-nodal planes:** $\cos(kx) = 0 \implies x = \left(n + \frac{1}{2}\right)\dfrac{\lambda}{2}$ — shifted by **$\lambda/4$** from the $E$-nodes.
- **Zero Net Energy Flow:** $S_x \propto \sin(2kx)\sin(2\omega t) \implies S_{\text{av}} = 0$. Energy just sloshes back and forth between electric and magnetic fields locally.
- **Resonant Cavity** (conducting planes at $x = 0$ and $x = L$): Requiring an $E$-node at $x = L$ imposes $kL = n\pi$, quantizing the allowed modes:
$$ L = n\frac{\lambda_n}{2} \qquad f_n = n\frac{c}{2L} \quad (n = 1, 2, 3, \dots) $$

### Polarization & Malus's Law
Because EM waves are transverse, the orientation of $\vec{E}$ defines the wave's **polarization**.
- **Unpolarized light** ($\vec{E}$ randomly oriented in the plane perpendicular to $\hat{k}$) passing through an ideal linear polarizer transmits exactly **half** its intensity (since $\langle\cos^2\theta\rangle = \frac{1}{2}$):
$$ I_1 = \frac{1}{2} I_0 $$
- **Malus's Law:** Linearly polarized light of intensity $I_{\max}$ hitting a polarizer whose transmission axis is at angle $\phi$ to $\vec{E}$ transmits component $E = E_{\max}\cos\phi$. Since $I \propto E^2$:
$$ I = I_{\max}\cos^2\phi $$

### The Electromagnetic Spectrum
All EM waves obey $c = \lambda f$ in vacuum and differ only in frequency/wavelength:

| Region | Typical Wavelength $\lambda$ | Typical Frequency $f$ | Sources / Applications |
|---|---|---|---|
| **Radio Waves** | $> 0.1\text{ m}$ | $< 3 \times 10^9\text{ Hz}$ | Oscillating LC/antenna circuits, AM/FM, Wi-Fi |
| **Microwaves** | $1\text{ mm} - 0.1\text{ m}$ | $3 \times 10^9 - 3 \times 10^{11}\text{ Hz}$ | Radar, resonant cavities, CMB |
| **Infrared (IR)** | $700\text{ nm} - 1\text{ mm}$ | $3 \times 10^{11} - 4.3 \times 10^{14}\text{ Hz}$ | Molecular vibrations, thermal radiation |
| **Visible Light** | $380\text{ nm} - 700\text{ nm}$ | $4.3 \times 10^{14} - 7.9 \times 10^{14}\text{ Hz}$ | Atomic electron transitions (violet $\sim 400$ nm to red $\sim 700$ nm) |
| **Ultraviolet (UV)** | $10\text{ nm} - 380\text{ nm}$ | $7.9 \times 10^{14} - 3 \times 10^{16}\text{ Hz}$ | High-energy atomic transitions, solar UV |
| **X-Rays** | $0.01\text{ nm} - 10\text{ nm}$ | $3 \times 10^{16} - 3 \times 10^{19}\text{ Hz}$ | Rapidly decelerated electrons (bremsstrahlung), medical imaging |
| **Gamma Rays** | $< 0.01\text{ nm}$ | $> 3 \times 10^{19}\text{ Hz}$ | Nuclear decay, particle accelerators |

### Exam Problem-Solving Checklist
1. **Reading a wave equation** (e.g., $\vec{E} = E_{\max}\cos(kx \pm \omega t)\,\hat{j}$):
   - Sign inside cosine: $kx - \omega t \implies +\hat{i}$; $kx + \omega t \implies -\hat{i}$.
   - Extract $\lambda = 2\pi/k$, $f = \omega/2\pi$, verify $v = \omega/k$ (if $v < c$, the wave is in a medium with $n = c/v$!).
   - Find $\vec{B}$: magnitude $B_{\max} = E_{\max}/v$, direction via $\hat{k} \times \hat{E}$ (double-check $\vec{E}\times\vec{B}$ points along $\hat{k}$!).
2. **Power $\to$ Fields $\to$ Force pipeline:**
   - Point source: $I = \frac{P}{4\pi r^2}$. Collimated laser beam of radius $R$: $I = \frac{P}{\pi R^2}$.
   - Get fields from $I = \frac{1}{2}\varepsilon_0 c E_{\max}^2 \implies E_{\max} = \sqrt{\frac{2I}{\varepsilon_0 c}}$, $B_{\max} = \frac{E_{\max}}{c}$, and divide by $\sqrt{2}$ for rms values.
   - Get force on area $A$: $F = p_{\text{rad}}A$ (check whether the problem says *absorbed* $\frac{I}{c}$ or *reflected* $\frac{2I}{c}$!).
3. **Radiation source rule:** Constant velocity charges produce steady $\vec{E}$ and $\vec{B}$ fields but **do not radiate** EM waves; radiation requires **acceleration**.

### Related
- [[Faraday-Lenz Law]]
- [[Sources of Magnetic Field]]
- [[Gauss's Law]]
- [[Electric Fields]]
- [[Magnetic Field and Magnetic Forces]]
- [[Capacitors]]
- [[Capacitance and Dielectrics]]
- [[Inductance]]
- [[AC Circuits]]
- [[Oscillatory Motion]]
- [[Momentum]]
- [[Conservation of Energy]]
- [[Vectors In Physics]]
- [[Partial Derivative]]
- [[Surface Integrals]]
- [[Line Integrals]]
- [[Divergence and Curl]]
- [[Stokes' Theorem]]
- [[The Divergence Theorem]]
- [[Thursday November 2nd|Chapter 29 Lecture Notes]]

#physics #electromagnetism #waves
