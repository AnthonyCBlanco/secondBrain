### Idea
An **electromagnetic (EM) wave** is a wave made of changing [[Electric Fields|electric]] and [[Magnetic Field and Magnetic Forces|magnetic]] fields moving together through space.

A changing magnetic field creates an electric field ([[Faraday-Lenz Law]]), and a changing electric field creates a magnetic field (displacement current from the [[Sources of Magnetic Field|Ampère-Maxwell Law]]). Because they keep creating each other, EM waves do not need a medium and travel through a vacuum at the speed of light.

> Only **accelerating** charges create EM waves. A charge sitting still or moving at constant velocity does not radiate.

### Formally

##### Maxwell's Equations in Empty Space
With no charges and no currents ($\rho = 0$, $\vec{J} = 0$), Maxwell's equations become:
$$
\begin{gather}
\nabla \cdot \vec{E} = 0 \qquad \nabla \cdot \vec{B} = 0 \\
\nabla \times \vec{E} = -\frac{\partial \vec{B}}{\partial t} \qquad \nabla \times \vec{B} = \mu_0 \varepsilon_0 \frac{\partial \vec{E}}{\partial t}
\end{gather}
$$

##### Deriving the 1D Wave Equation
For a plane wave moving along the $x$-axis with $\vec{E} = E_y(x,t)\hat{j}$ and $\vec{B} = B_z(x,t)\hat{k}$, Faraday's Law and the Ampère-Maxwell Law give two [[Partial Derivative|partial derivative]] equations:
$$
\begin{gather}
\frac{\partial E_y}{\partial x} = -\frac{\partial B_z}{\partial t} \\
-\frac{\partial B_z}{\partial x} = \mu_0 \varepsilon_0 \frac{\partial E_y}{\partial t}
\end{gather}
$$

Take the partial derivative of the first equation with respect to $x$ and the second with respect to $t$. The mixed partials of $B_z$ cancel out and we get the **1D wave equation**:
$$
\begin{gather}
\frac{\partial^2 E_y}{\partial x^2} = \mu_0 \varepsilon_0 \frac{\partial^2 E_y}{\partial t^2} \\
\frac{\partial^2 B_z}{\partial x^2} = \mu_0 \varepsilon_0 \frac{\partial^2 B_z}{\partial t^2}
\end{gather}
$$

Compare this to the general wave equation $\frac{\partial^2 f}{\partial x^2} = \frac{1}{v^2}\frac{\partial^2 f}{\partial t^2}$ to get the speed of light in a vacuum:
$$
c = \frac{1}{\sqrt{\varepsilon_0 \mu_0}} \approx 3.00 \times 10^8 \text{ m/s}
$$

##### Sinusoidal Plane Waves
For a wave moving in the $+x$ direction:
$$
\begin{gather}
E_y(x, t) = E_{\max}\cos(kx - \omega t) \\
B_z(x, t) = B_{\max}\cos(kx - \omega t)
\end{gather}
$$
$k = \frac{2\pi}{\lambda}$ = wave number
$\omega = 2\pi f$ = angular frequency
$c = \lambda f = \frac{\omega}{k}$ = wave speed

- $\vec{E}$ and $\vec{B}$ are perpendicular to each other and perpendicular to the direction the wave moves (transverse wave)
- $\vec{E}$ and $\vec{B}$ are always in phase
- Plugging the cosine equations into $\frac{\partial E_y}{\partial x} = -\frac{\partial B_z}{\partial t}$ gives $-k E_{\max} = -\omega B_{\max}$, so at any point in a vacuum:
$$
E = cB \qquad E_{\max} = c B_{\max}
$$

> Use the right-hand rule on $\vec{E} \times \vec{B}$ to find which way the wave is moving. If the inside of the cosine is $kx - \omega t$ it moves in $+x$, and if it is $kx + \omega t$ it moves in $-x$.

##### Waves in Matter
When an EM wave enters a material (glass, water, etc.), $\varepsilon_0$ becomes $\varepsilon = \kappa \varepsilon_0$ and $\mu_0$ becomes $\mu = K_m \mu_0$ (see [[Capacitance and Dielectrics]]). The wave slows down:
$$
\begin{gather}
v = \frac{1}{\sqrt{\varepsilon \mu}} = \frac{c}{n} \\
n = \frac{c}{v} = \sqrt{\kappa K_m} \approx \sqrt{\kappa} \\
\lambda = \frac{\lambda_0}{n} \qquad E = vB
\end{gather}
$$

> When light enters a material, the **frequency $f$ stays the same**. Only the speed $v$ and wavelength $\lambda$ shrink by $n$.

##### Energy Density, Poynting Vector, and Intensity
From [[Capacitors]] and [[Inductance]], electric and magnetic fields both store energy. Plugging in $B = E/c$ shows the wave splits its energy 50/50 between $\vec{E}$ and $\vec{B}$:
$$
u_E = \frac{1}{2}\varepsilon_0 E^2 = \frac{B^2}{2\mu_0} = u_B \implies u_{\text{total}} = \varepsilon_0 E^2 = \frac{B^2}{\mu_0}
$$

The **Poynting vector** $\vec{S}$ gives the power per unit area ($\text{W/m}^2$) and points in the direction the wave is moving:
$$
\vec{S} = \frac{1}{\mu_0}(\vec{E} \times \vec{B})
$$

**Intensity** $I$ is the time average of $S$ over one full period $T$. Since the average of $\cos^2(kx - \omega t)$ over one period is $\frac{1}{2}$:
$$
I = S_{\text{av}} = \frac{E_{\max} B_{\max}}{2\mu_0} = \frac{E_{\max}^2}{2\mu_0 c} = \frac{1}{2}\varepsilon_0 c E_{\max}^2 = \varepsilon_0 c E_{\text{rms}}^2 = c u_{\text{av}}
$$
Where $E_{\text{rms}} = \frac{E_{\max}}{\sqrt{2}}$ and $B_{\text{rms}} = \frac{B_{\max}}{\sqrt{2}}$

For a point source radiating power $P$ equally in all directions (sphere area $4\pi r^2$):
$$
I = \frac{P}{4\pi r^2}
$$

##### Momentum and Radiation Pressure
EM waves carry [[Momentum]] ($dp = \frac{dU}{c}$), so light exerts a force and pressure when it hits a surface. Using $F = \frac{dp}{dt}$ for a beam of intensity $I$ hitting area $A$:
$$
\begin{gather}
\text{Total absorption: } F = \frac{IA}{c}, \quad p_{\text{rad}} = \frac{I}{c} \\
\text{Total reflection: } F = \frac{2IA}{c}, \quad p_{\text{rad}} = \frac{2I}{c}
\end{gather}
$$

> Reflecting gives twice the pressure because the wave's momentum flips direction instead of just stopping.

##### Standing EM Waves
When a plane wave reflects off a conducting wall at $x = 0$, the incoming and reflected waves add together to make a standing wave:
$$
\begin{gather}
E_y(x, t) = 2E_{\max}\sin(kx)\sin(\omega t) \\
B_z(x, t) = 2B_{\max}\cos(kx)\cos(\omega t)
\end{gather}
$$
- $E$-nodes are at $x = 0, \frac{\lambda}{2}, \lambda, \dots$ and $B$-nodes are shifted by $\frac{\lambda}{4}$
- Between two conducting walls distance $L$ apart, the allowed wavelengths satisfy $L = n\frac{\lambda}{2}$ ($n = 1, 2, 3, \dots$)

##### Example
A $5.0\text{ mW}$ laser has a circular beam with radius $1.0\text{ mm}$ ($1.0 \times 10^{-3}\text{ m}$). Find $I$, $E_{\max}$, and $B_{\max}$.

Area of beam: $A = \pi r^2 = \pi(1.0 \times 10^{-3})^2 \approx 3.14 \times 10^{-6}\text{ m}^2$

$$
\begin{gather}
I = \frac{P}{A} = \frac{5.0 \times 10^{-3}}{3.14 \times 10^{-6}} \approx 1.59 \times 10^3\text{ W/m}^2 \\
E_{\max} = \sqrt{\frac{2I}{\varepsilon_0 c}} = \sqrt{\frac{2(1.59 \times 10^3)}{(8.85 \times 10^{-12})(3.00 \times 10^8)}} \approx 1.10 \times 10^3\text{ V/m} \\
B_{\max} = \frac{E_{\max}}{c} = \frac{1.10 \times 10^3}{3.00 \times 10^8} \approx 3.65 \times 10^{-6}\text{ T}
\end{gather}
$$

[[Faraday-Lenz Law]] | [[Sources of Magnetic Field]] | [[Gauss's Law]] | [[Divergence and Curl]] | [[Partial Derivative]] | [[Thursday November 2nd|Chapter 29 Lecture Notes]]

#physics #electromagnetism #fall2026
