### Idea
An **Electron Configuration** is a shorthand map showing how an atom's electrons are arranged across its energy levels (shells) and orbitals (subshells).

Knowing an element's electron configuration tells you its **valence electrons** (the outermost electrons), which directly determines how it bonds, what ions it forms, and whether it is magnetic.

### Formally
Each filled or partially filled subshell is written in the form **$n\ell^x$** (for example, $2p^6$):
- **$n$**: Principal energy level / shell ($1, 2, 3, \dots$).
- **$\ell$**: Subshell / orbital shape ($s, p, d, f$).
- **$x$**: Number of electrons in that subshell.

| Subshell | $\ell$ | Number of Orbitals | Max Electrons |
| :--- | :--- | :--- | :--- |
| **$s$** | $0$ | $1$ | $2$ |
| **$p$** | $1$ | $3$ | $6$ |
| **$d$** | $2$ | $5$ | $10$ |
| **$f$** | $3$ | $7$ | $14$ |

*(Each individual orbital can hold at most **2 electrons**, and they must have opposite spins.)*

### The Three Filling Rules
1. **Aufbau Principle (Lowest Energy First):** Electrons fill orbitals starting from the lowest available energy level and work upward:
   $$
   1s \rightarrow 2s \rightarrow 2p \rightarrow 3s \rightarrow 3p \rightarrow 4s \rightarrow 3d \rightarrow 4p \rightarrow 5s \rightarrow 4d \rightarrow 5p \rightarrow 6s \rightarrow 4f \rightarrow 5d \rightarrow 6p \rightarrow 7s \rightarrow 5f \rightarrow 6d \rightarrow 7p
   $$
   *(Tip: You don't have to memorize this order. Just read the periodic table left to right, top to bottom by blocks: Groups 1-2 are $ns$, Groups 13-18 are $np$, transition metals are $(n-1)d$, and lanthanides/actinides are $(n-2)f$.)*
2. **Pauli Exclusion Principle:** No two electrons in the same atom can have the exact same set of four quantum numbers ($n, \ell, m_\ell, m_s$). That means any single orbital holds at most **2 electrons**, which must have **opposite spins** ($\uparrow\downarrow$).
3. **Hund's Rule:** When filling orbitals of equal energy (degenerate orbitals, like the three $2p$ orbitals), electrons go into **empty orbitals singly with parallel spins** ($\uparrow$) before pairing up. *(This minimizes electron-electron repulsion.)*

### Noble Gas Shorthand & Valence Electrons
For larger atoms, you don't need to write out every inner orbital. Put the **previous noble gas** in brackets to represent the inner **core electrons**, then write only the remaining electrons after it.

- **Core electrons:** Filled inner shells (the noble gas core, plus completely filled $d$ and $f$ subshells for main-group elements).
- **Valence electrons:** Outermost electrons that take part in chemical bonding. For main-group ($s$ and $p$ block) elements, these are all electrons in the highest $n$ shell. For transition metals, both the $ns$ and partially filled $(n-1)d$ electrons act as valence electrons.

### Electron Configurations of Ions
- **Anions (negative ions):** Add electrons into the next available lowest-energy orbital following the normal filling order.
  - *Example:* $\ce{O}$ ($Z = 8$) is $1s^2\,2s^2\,2p^4 \implies \ce{O^{2-}}$ is $1s^2\,2s^2\,2p^6$ *(isoelectronic with $\ce{Ne}$)*.
- **Cations (positive ions):** Remove electrons from the **highest principal energy level ($n$) first**, not the last subshell filled.
  - *(Note: This is the #1 trap with transition metals! Even though $4s$ fills before $3d$, electrons are always removed from **$4s$ before $3d$** because $n = 4 > n = 3$.)*
  - *Example:* $\ce{Fe}$ ($Z = 26$) is $[\text{Ar}]\,4s^2\,3d^6 \implies \ce{Fe^{2+}}$ is $[\text{Ar}]\,3d^6$, and $\ce{Fe^{3+}}$ is $[\text{Ar}]\,3d^5$.

### Common Exceptions
Half-filled ($d^5$) and completely filled ($d^{10}$) subshells have extra stability. Because of this, a few transition metals pull one electron from the $s$ subshell into the $d$ subshell:
- **Chromium ($\ce{Cr}$, $Z = 24$):** Expected $[\text{Ar}]\,4s^2\,3d^4 \implies$ **Actual:** $[\text{Ar}]\,4s^1\,3d^5$
- **Copper ($\ce{Cu}$, $Z = 29$):** Expected $[\text{Ar}]\,4s^2\,3d^9 \implies$ **Actual:** $[\text{Ar}]\,4s^1\,3d^{10}$

*(The same pattern applies to $\ce{Mo}$ ($[\text{Kr}]\,5s^1\,4d^5$), $\ce{Ag}$ ($[\text{Kr}]\,5s^1\,4d^{10}$), and $\ce{Au}$ ($[\text{Xe}]\,6s^1\,4f^{14}\,5d^{10}$).)*

### Paramagnetism vs. Diamagnetism
- **Paramagnetic:** Has **one or more unpaired electrons** (weakly attracted to an external magnetic field).
- **Diamagnetic:** **All electrons are paired** (weakly repelled by a magnetic field).

*(Connects directly to magnetic materials in [[Sources of Magnetic Field]].)*

### Example
**Write the full electron configuration and noble gas shorthand for Iron ($\ce{Fe}$, $Z = 26$). Then find the configuration of $\ce{Fe^{3+}}$ and determine whether it is paramagnetic or diamagnetic.**

1. Write the full configuration for neutral $\ce{Fe}$ ($26$ electrons):
   $$
   1s^2\,2s^2\,2p^6\,3s^2\,3p^6\,4s^2\,3d^6
   $$
   *(Quick check: $2 + 2 + 6 + 2 + 6 + 2 + 6 = 26$.)*
2. Write the noble gas shorthand using Argon ($\ce{Ar}$, $Z = 18$, which covers $1s^2\,2s^2\,2p^6\,3s^2\,3p^6$):
   $$
   [\text{Ar}]\,4s^2\,3d^6
   $$
3. Find $\ce{Fe^{3+}}$ by removing 3 electrons (remove the two $4s$ electrons first, then one $3d$ electron):
   $$
   [\text{Ar}]\,3d^5
   $$
4. Check magnetism using Hund's Rule: The five $3d$ electrons occupy each of the five $3d$ orbitals singly ($\uparrow\;\uparrow\;\uparrow\;\uparrow\;\uparrow$). Because there are **5 unpaired electrons**, $\ce{Fe^{3+}}$ is **paramagnetic**.

### Related
- [[Chemistry MOC]]
- [[Nuclear Reactions]]
- [[Sources of Magnetic Field]]
- [[Atomic Structure]]

#chemistry/electron-configuration #chemistry/atomic-structure #fall2026
