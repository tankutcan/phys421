---
title: "Additional Problems 3"
---

# Chapters 1 - 7


### Problem 1

Consider a gas of $N$ non-interacting electrons in one dimension, restricted to an interval of length $L$. The potential energy is zero inside this interval, and infinite outside the interval.

**(a)** In quantum mechanics, the single particle energies are given by

$$
E_{n} = \frac{h^{2} n^{2}}{8 m L^{2}}, \quad n = 1, 2, \ldots,
$$

where $h$ is Planck's constant, $m$ is the electron mass, and $L$ is the length of the interval (the "volume" of the 1D box). Use this to calculate the Fermi energy for $N = 2$ electrons. Recall that each electron has two spin states which have the same energy in the absence of a magnetic field.

**(b)** Sketch the Fermi energy as a function of $N$ for up to $N = 6$ electrons, plotting $E_{F}/E_{1}$ on the vertical axis and $N$ on the horizontal axis. Note that $E_{1} = h^{2}/8mL^{2}$.

**(c)** Now assume $N$ is very large. Find an expression for the Fermi energy in terms of the density of electrons $\rho = N/L$ and the mass $m$.

**(d)** What is the mean total energy at $T = 0$? Express the result in terms of the Fermi energy and total number of electrons. Why is it not zero?

**(e)** What is the pressure at $T = 0$, i.e. what is the degeneracy pressure?

**(f)** Now suppose the electrons are replaced with neutrons. How will the degeneracy pressure change? Use the fact that the neutron mass is about a thousand times the electron mass, i.e. $m_{n}/m_{e} \approx 10^{3}$.

***

### Problem 2

Consider an ideal gas of $N$ bosons whose density of states is given by $g(\epsilon) = C \epsilon^{\alpha - 1}$, for some constants $C$ and $\alpha > 1$, for $0 \le \epsilon < \infty$.

**(a)** Explain in words what Bose-Einstein condensation is.

**(b)** Derive an expression for the critical temperature below which the gas experiences Bose-Einstein condensation. Your answer should be expressed in terms of the integral

$$
F(\alpha) = \int dx\, \frac{x^{\alpha - 1}}{e^{x} - 1}.
$$

**(c)** As a function of $\alpha$, the integral $F(\alpha)$ diverges to positive infinity as $\alpha \to 1$, has a minimum at $\alpha \approx 2.1$, and grows again for larger $\alpha$. Sketch the critical temperature as a function of $\alpha$, assuming $C$ is independent of $\alpha$.

**(d)** The density of states in a 1-dimensional harmonic potential trap has $\alpha = 1$. Will Bose-Einstein condensation be observed in this system? Explain your reasoning.

**(e)** For free particles confined to a box in $D$ dimensions, $\alpha = D/2$. What is the minimal spatial dimension for Bose-Einstein condensation to occur at finite temperature? Explain your reasoning.

***

### Problem 3

Two finite reservoirs with heat capacities $C_{a}$ and $C_{b}$ are initially at temperatures $T_{a}$ and $T_{b}$, with $T_{a} > T_{b}$.

**(a)** If they are placed in thermal contact, what will the final temperature be after they reach equilibrium?

**(b)** Now assume they are brought to the same temperature using a Carnot engine, which treats $T_{a}$ as the hot reservoir and $T_{b}$ as the cold one. Every cycle of the engine will reduce the temperature of the hot reservoir, and increase that of the cold reservoir. What will the final temperature of the reservoirs be?

**(c)** Comparing the two processes in (a) and (b), which one should have the higher final temperature? Explain your reasoning. Do your results in (a) and (b) confirm this? You might need to make use of the weighted arithmetic mean-geometric mean inequality $w_{1} x_{1} + w_{2} x_{2} \ge x_{1}^{w_{1}} x_{2}^{w_{2}}$, for $w_{1}, w_{2} > 0$, $w_{1} + w_{2} = 1$, and with equality holding only for $x_{1} = x_{2}$.

***

### Problem 4

An ideal gas with adiabatic exponent $\gamma$ is the working substance in a *refrigerator* which undergoes the following cycle: first an isothermal (constant temperature) $a$-fold volume expansion, then a constant volume cooling down, and finally an adiabatic volume compression back to its initial state. Draw this cycle on a PV diagram (including arrows), and calculate the coefficient of performance. The final answer can be written in terms of $a$ and $\gamma$.

Recall that the coefficient of performance for a refrigerator is

$$
\text{COP} = \frac{Q_{in}}{W^{\text{on sys}}} = \frac{Q_{in}}{Q_{out} - Q_{in}},
$$

where $W^{\text{on sys}}$ is the net work done on the system, and $Q_{in}$ is the heat absorbed by the system.

***

### Problem 5

Suppose you have $N$ particles with spin $1/2$, mass $m$, and energy $E(\mathbf{p}) = \gamma |\mathbf{p}|^{3}$. The momentum takes on values $\mathbf{p} = \frac{h}{2L}\left( n_{x} \hat{x} + n_{y} \hat{y} + n_{z} \hat{z} \right)$, where $n_{x}, n_{y}, n_{z}$ are positive integers, $L$ is the linear dimension of the region in which the particles are contained, and $h$ is Planck's constant.

**(a)** Prove that the density of states is $g(\varepsilon) = \frac{8 \pi V}{3 \gamma h^{2}}$. (Remember spin degeneracy.)

**(b)** Find the Fermi energy as a function of the particle density $\rho = N/V$.

**(c)** Calculate the internal energy $U$ and the degeneracy pressure $P$ at $T = 0$. What is $PV/U$?

**(d)** How much work is required to compress the degenerate gas to half its volume?

***

### Problem 6

Consider a gas of $N$ non-interacting classical particles in $D$ dimensions with energy $E(\mathbf{p}) = A |\mathbf{p}|^{\alpha}$, confined to a volume $V$. Calculate the pressure $P$, internal energy $U$, and check the ratio $PV/U$. This should match your result for Problem 5(c) with appropriately chosen $D$ and $\alpha$. For this problem, you must start with the **classical partition function**: for a single particle with energy $E(\mathbf{x}, \mathbf{p})$ in $D$ dimensions,

$$
Z_{1} = \int \frac{d^{D}\mathbf{x}\, d^{D}\mathbf{p}}{h^{D}}\, e^{-\beta E(\mathbf{x}, \mathbf{p})},
$$

and for many indistinguishable and non-interacting particles, $Z_{N} = Z_{1}^{N}/N!$.

***

### Problem 7

A classical particle of mass $m$ lives in one dimension, and moves inside a quartic potential energy $V(x) = \lambda x^{4}$. The total energy is kinetic plus potential energy, $E(x, p) = \frac{p^{2}}{2m} + \lambda x^{4}$.

**(a)** Calculate the heat capacity of a non-interacting gas of $N$ such particles. Compare to what you expect from the equipartition theorem $C_{V} = (f/2) N k T$. Use the **classical partition function** (given in Problem 6) for this.

**(b)** Calculate both the average velocity $\langle v \rangle$ and the root-mean-squared $v_{RMS} = \sqrt{\langle v^{2} \rangle}$. How does it depend on the confining potential? Recall that the momentum is related to the velocity $p = mv$, and that it can take positive and negative real values.

***

### Problem 8

The partition function for a van der Waals gas has the form

$$
Z(N, V, T) = f(N, V)\, T^{C_{V}/k}\, e^{aN^{2}/V k T},
$$

where $f(N, V)$ is a function of $N$ and $V$, but not temperature. $C_{V}$ is the heat capacity at constant volume, and the constant $a$ represents an attractive force between particles.

**(a)** What is the internal energy of the gas? Comment on the influence of the attractive force. Does the limit $a \to 0$ make sense?

**(b)** Consider such a gas confined by a partition to occupy half of the volume of a box. The partition is quickly removed, and the gas is allowed to freely expand to fill the volume. What thermodynamic state variable is conserved during this process, i.e. what variable stays constant? What is the final temperature?

***

### Problem 9

Consider a system with only two single particle states with energies $E_{0} = 0$ and $E_{1} = \epsilon$.

**(a)** If $N = 3$ indistinguishable bosons are placed into this system, enumerate all of the possible energies of the multi-particle states, as well as their degeneracies. Extend this to general $N$.

**(b)** Use the result in (a) to write the *canonical* partition function for general $N$ and $\beta = 1/kT$. From this, calculate the average occupation of the excited state $\langle n_{1} \rangle$ in the limit $N \to \infty$.

**(c)** Now instead do the usual thing with bosons and write the *grand partition function*, in which both $\beta$ and chemical potential $\mu$ are parameters. The total number is no longer fixed. Calculate the average excited state occupation in the limit $\mu \to 0$.

**(d)** Compare your results for the average occupation in parts (b) and (c). Comment on their relationship.

***

### Problem 10 

Note your results for Problems 5 and 6. Is it just a coincidence that the formula for $PV/U$ in the classical setting agrees with the quantum degenerate Fermi gas? Show that it is generally true for homogeneous energy (i.e. that only depends on the norm of the momentum), by deriving it at finite temperature from the grand partition function. Does it depend on the quantum statistics?
