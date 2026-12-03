### Idea
Putting [[Faraday-Lenz Law]] and the [[Sources of Magnetic Field|Ampère-Maxwell Law]] together leads to one of the biggest results in physics: a changing magnetic field creates an [[Electric Fields|electric field]], and a changing electric field (displacement current) creates a [[Magnetic Field and Magnetic Forces|magnetic field]].

If you accelerate an electric charge, it sets off a chain reaction where the changing $\vec{E}$ and $\vec{B}$ fields keep generating each other and travel outward through empty space. That self-sustaining wave is an **Electromagnetic (EM) Wave**. When Maxwell calculated its speed using only $\varepsilon_0$ and $\mu_0$, he got the exact speed of light ($3.00 \times 10^8\text{ m/s}$), proving that visible light, radio waves, microwaves, X-rays, and gamma rays are all the same thing at different frequencies.

*(Note: A stationary charge or a charge moving at constant velocity does not radiate EM waves. The charge has to be **accelerating**.)*

### Formally (From Maxwell's Equations to the Wave Equation)
In empty space (no charges, no conduction currents), Maxwell's equations reduce to:
$$
\nabla \cdot \vec{E} = 0 \qquad \nabla \cdot \vec{B} = 0
$$
$$
\nabla \times \vec{E} = -\frac{\partial \vec{B}}{\partial t} \qquad \nabla \times \vec{B} = \mu_0 \varepsilon_0 \frac{\partial \vec{E}}{\partial t}
$$

For a plane wave moving along the $x$-axis with $\vec{E} = E_y(x,t)\hat{j}$ and $\vec{B} = B_z(x,t)\hat{k}$, Faraday's Law and the Ampère-Maxwell Law simplify to two coupled [[Partial Derivative|partial differential]] equations:
$$
\frac{\partial E_y}{\partial x} = -\frac{\partial B_z}{\partial t} \qquad \text{and} \qquad -\frac{\partial B_z}{\partial x} = \mu_0 \varepsilon_0 \frac{\partial E_y}{\partial t}
$$

If you differentiate the first equation with respect to $x$ and the second with respect to $t$, the mixed partial derivatives of $B_z$ cancel out and you get the **1D wave equation**:
$$
\frac{\partial^2 E_y}{\partial x^2} = \mu_0 \varepsilon_0 \frac{\partial^2 E_y}{\partial t^2} \qquad \text{and} \qquad \frac{\partial^2 B_z}{\partial x^2} = \mu_0 \varepsilon_0 \frac{\partial^2 B_z}{\partial t^2}
$$
*(Comparing this to the general wave equation $\frac{\partial^2 f}{\partial x^2} = \frac{1}{v^2}\frac{\partial^2 f}{\partial t^2}$ immediately gives the speed of light in a vacuum):*
$$
c = \frac{1}{\sqrt{\varepsilon_0 \mu_0}} \approx 3.00 \times 10^8\text{ m/s}
$$

### Sinusoidal Plane Waves
The standard solution for a plane wave traveling in the $+x$-direction is:
$$
E_y(x, t) = E_{\max} \cos(kx - \omega t)
$$
$$
B_z(x, t) = B_{\max} \cos(kx - \omega t)
$$

**Variables:**
- **$k$**: Wave number, $k = \frac{2\pi}{\lambda}$ (measured in $\text{rad/m}$).
- **$\omega$**: Angular frequency, $\omega = 2\pi f$ (measured in $\text{rad/s}$).
- **$c$**: Wave speed in vacuum, $c = \lambda f = \frac{\omega}{k}$.
- *(If the wave travels in the $-x$-direction, the argument becomes $kx + \omega t$ instead).*

**Key Properties of EM Waves:**
1. **Transverse**: $\vec{E}$ and $\vec{B}$ are always perpendicular to each other and perpendicular to the direction the wave is moving.
2. **Direction (Right-Hand Rule)**: The wave always travels in the direction of **$\vec{E} \times \vec{B}$**.
3. **In Phase & Locked Ratio**: Plugging the cosine solutions directly into $\frac{\partial E_y}{\partial x} = -\frac{\partial B_z}{\partial t}$ gives $-k E_{\max} = -\omega B_{\max}$, so at every point and instant in vacuum:
   $$ E = cB \qquad \text{and} \qquad E_{\max} = c B_{\max} $$

### Waves in Matter
When an EM wave enters a material (like glass or water), $\varepsilon_0$ and $\mu_0$ get replaced by $\varepsilon = \kappa \varepsilon_0$ and $\mu = K_m \mu_0$ (see [[Capacitance and Dielectrics]] and [[Sources of Magnetic Field]]). That slows the wave down:
$$
v = \frac{1}{\sqrt{\varepsilon \mu}} = \frac{c}{n} \qquad \text{where} \qquad n = \frac{c}{v} = \sqrt{\kappa K_m} \approx \sqrt{\kappa}
$$
*(Note: When light enters a medium, its **frequency $f$ stays the same**, while its speed $v$ and wavelength $\lambda = \lambda_0 / n$ both shrink by a factor of $n$. Inside the material, $E = vB$.)*

### Energy, Poynting Vector, and Intensity
Both the electric and magnetic fields store energy (from [[Capacitors]] and [[Inductance]]). Using $B = E/c$ and $c^2 = 1/(\varepsilon_0 \mu_0)$ shows that the energy density is split 50/50 between them at all times:
$$
u_E = \frac{1}{2}\varepsilon_0 E^2 = \frac{B^2}{2\mu_0} = u_B \implies u_{\text{total}} = \varepsilon_0 E^2 = \frac{B^2}{\mu_0}
$$

**The Poynting Vector ($\vec{S}$):**
Measures the energy flow per unit area per unit time (power per unit area, in $\text{W/m}^2$) and points in the direction of wave propagation:
$$
\vec{S} = \frac{1}{\mu_0}(\vec{E} \times \vec{B})
$$

**Intensity ($I$):**
Intensity is the time-averaged magnitude of $\vec{S}$ over one full cycle. Since the average of $\cos^2(kx - \omega t)$ over one period $T$ is $\frac{1}{2}$:
$$
I = S_{\text{av}} = \frac{E_{\max} B_{\max}}{2\mu_0} = \frac{E_{\max}^2}{2\mu_0 c} = \frac{1}{2}\varepsilon_0 c E_{\max}^2 = c u_{\text{av}}
$$
*(In terms of rms values $E_{\text{rms}} = E_{\max}/\sqrt{2}$ and $B_{\text{rms}} = B_{\max}/\sqrt{2}$, this is just $I = \varepsilon_0 c E_{\text{rms}}^2$.)*

For a point source radiating total power $P$ equally in all directions, the energy spreads out over a sphere of surface area $4\pi r^2$:
$$
I = \frac{P}{4\pi r^2}
$$

### Momentum and Radiation Pressure
EM waves also carry [[Momentum]] ($dp = dU / c$), which means light actually pushes on surfaces it hits! Using Newton's 2nd Law ($F = dp/dt$) for a beam of intensity $I$ hitting an area $A$ head-on:
- **Total absorption**: $F = \dfrac{IA}{c} \implies p_{\text{rad}} = \dfrac{I}{c}$
- **Total reflection**: $F = \dfrac{2IA}{c} \implies p_{\text{rad}} = \dfrac{2I}{c}$
*(Reflecting doubles the pressure because the momentum reverses direction instead of just stopping.)*

### Standing EM Waves
When a plane wave reflects off a conducting wall at $x = 0$, the incoming and reflected waves interfere to form a standing wave:
$$
E_y(x, t) = 2E_{\max}\sin(kx)\sin(\omega t) \qquad B_z(x, t) = 2B_{\max}\cos(kx)\cos(\omega t)
$$
- $E$-nodes sit at $x = 0, \frac{\lambda}{2}, \lambda, \dots$ and $B$-nodes are shifted by $\frac{\lambda}{4}$.
- Between two conducting walls a distance $L$ apart, only wavelengths that satisfy $L = n\frac{\lambda}{2}$ ($n = 1, 2, 3, \dots$) can exist.

### Example
**A $5.0\text{ mW}$ laser pointer has a circular beam with a radius of $1.0\text{ mm}$ ($1.0 \times 10^{-3}\text{ m}$). Find the average intensity $I$, the maximum electric field $E_{\max}$, and the maximum magnetic field $B_{\max}$ of the beam.**

1. Find the cross-sectional area of the beam:
   $$ A = \pi r^2 = \pi (1.0 \times 10^{-3})^2 \approx 3.14 \times 10^{-6}\text{ m}^2 $$
2. Calculate the average intensity:
   $$ I = \frac{P}{A} = \frac{5.0 \times 10^{-3}\text{ W}}{3.14 \times 10^{-6}\text{ m}^2} \approx 1.59 \times 10^3\text{ W/m}^2 $$
3. Solve $I = \frac{1}{2}\varepsilon_0 c E_{\max}^2$ for $E_{\max}$:
   $$ E_{\max} = \sqrt{\frac{2I}{\varepsilon_0 c}} = \sqrt{\frac{2(1.59 \times 10^3)}{(8.85 \times 10^{-12})(3.00 \times 10^8)}} \approx 1.10 \times 10^3\text{ V/m} $$
4. Use $E_{\max} = c B_{\max}$ to find $B_{\max}$:
   $$ B_{\max} = \frac{E_{\max}}{c} = \frac{1.10 \times 10^3}{3.00 \times 10^8} \approx 3.65 \times 10^{-6}\text{ T} = 3.65\ \mu\text{T} $$

### Related
- [[Faraday-Lenz Law]]
- [[Sources of Magnetic Field]]
- [[Gauss's Law]]
- [[Electric Fields]]
- [[Magnetic Field and Magnetic Forces]]
- [[Divergence and Curl]]
- [[Partial Derivative]]
- [[Thursday November 2nd|Chapter 29 Lecture Notes]]

#physics #electromagnetism #fall2026
