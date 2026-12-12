---
title: "Additional Problems 3 with Solutions"
---

# Chapters 1 - 7


### Problem 1

Consider a gas of $N$ non-interacting electrons in one dimension, restricted to an interval of length $L$. The potential energy is zero inside this interval, and infinite outside the interval.

**(a)** In quantum mechanics, the single particle energies are given by

$$
E_{n} = \frac{h^{2} n^{2}}{8 m L^{2}}, \quad n = 1, 2, \ldots,
$$

where $h$ is Planck's constant, $m$ is the electron mass, and $L$ is the length of the interval (the "volume" of the 1D box). Use this to calculate the Fermi energy for $N = 2$ electrons. Recall that each electron has two spin states which have the same energy in the absence of a magnetic field.

**Solution:**
All we need to know here is that every energy level can fit two electrons, one in each orientation. And that the electrons fill the energy levels starting from the lowest energy level (the ground state). This means that if $N = 2$, both electrons can be in the lowest energy level, which is $E_{1}$ (has $n=1$). 

Therefore, the Fermi energy for $N = 2$ is $E_{F} = E_{1}$. 


**(b)** Sketch the Fermi energy as a function of $N$ for up to $N = 6$ electrons, plotting $E_{F}/E_{1}$ on the vertical axis and $N$ on the horizontal axis. Note that $E_{1} = h^{2}/8mL^{2}$.

![](images/fig1-soln.png)

**(c)** Now assume $N$ is very large. Find an expression for the Fermi energy in terms of the density of electrons $\rho = N/L$ and the mass $m$.

**Solution**: When $N$ is very large, we can ignore the step-like behavior seen above, and simply say that the highest filled energy level will be $n_{max} \approx N/2$. The error we incur by saying this is order one, and much smaller than the leader term. Using this, we get

$$
E_{F} = \frac{h^{2} n_{max}^{2}}{8 m L^{2}} = \frac{h^{2} N^{2}}{32 m L^{2}} = \frac{h^{2} \rho^{2}}{32 m}
$$





**(d)** What is the mean total energy at $T = 0$? Express the result in terms of the Fermi energy and total number of electrons. Why is it not zero?

**Solution:** 
The mean total energy is

$$
U =g \sum_{n = 1}^{n_{max}} E_{n} = g\frac{h^{2}}{8 m L^{2}} \sum_{n = 1}^{n_{max}} n^{2} \approx g\frac{h^{2}}{8 m L^{2}} \int^{n_{max}} dn \, n^{2} = g\frac{h^{2}}{8 m L^{2}}  \frac{1}{3} n_{max}^{3} = \frac{1}{3}\left( g \, n_{max} \right) \left(\frac{ h^{2} n_{max}^{2}}{8 m L^{2}}\right) 
$$
The first term in parentheses is $N$, and the second term is $E_{F}$. So we get together

$$
U = \frac{1}{3} N E_{F}
$$

It is not zero because of the pauli exclusion principle, which states that two indistinguishable fermions cannot occupy the same state. 

**(e)** What is the pressure at $T = 0$, i.e. what is the degeneracy pressure?

**Solution**: One route to the pressure is the grand potential

$$
\Phi = U - TS - \mu N
$$

The Euler identity implies $\Phi = - P V$. From the definition above, at zero temperature, $\mu = E_{F}$, and 

$$
\Phi(T  = 0) = U(T = 0) - E_{F} N = - \frac{1}{3} N E_{F} = - P V \Rightarrow P = \frac{1}{3} \rho E_{F}
$$

**(f)** Now suppose the electrons are replaced with neutrons. How will the degeneracy pressure change? Use the fact that the neutron mass is about a thousand times the electron mass, i.e. $m_{n}/m_{e} \approx 10^{3}$.

**Solution**: The pressure depends on the mass through the fermi energy, which scales inversely with the mass. Therefore

$$
P_{e}/P_{n} = m_{n}/m_{e} = 10^{3}
$$

So a degenerate neutron gas will have a pressure reduced by a factor of $10^{-3}$ relative to the degenerate electron gas.

***
### Problem 2

Consider an ideal gas of $N$ bosons whose density of states is given by $g(\epsilon) = C \epsilon^{\alpha - 1}$, for some constants $C$ and $\alpha > 1$, for $0 \le \epsilon < \infty$.

**(a)** Explain in words what Bose-Einstein condensation is.

**Solution:**
Macroscopic occupation of the ground state

**(b)** Derive an expression for the critical temperature below which the gas experiences Bose-Einstein condensation. Your answer should be expressed in terms of the integral

$$
F(\alpha) = \int dx\, \frac{x^{\alpha - 1}}{e^{x} - 1}.
$$

**Solution:** 
The number of particles is fixed. This sets the chemical potential according to the formula

$$
N = \int d \epsilon \, g(\epsilon) \bar{n}_{BE}(\epsilon) = \int d\epsilon \, C \epsilon^{\alpha-1} \frac{1}{e^{\beta (\epsilon - \mu)} - 1}
$$
In other words, the LHS is $N$ and it is given, and the RHS depends on $\mu(N)$ which must be tuned so that the RHS equals the LHS. 

At a given temperature $k T= 1/\beta$, there will be a negative value of $\mu$ which satisfies this equation. However, there is a critical temperature $T_{c}$ at which $\mu = 0$ is the only way to get this equality. Below this temperature, there is no negative $\mu$ which satisfies this equation. So we find the critical temperature by setting $\mu = 0$ and calculating

$$
N =  \int d\epsilon \, C \epsilon^{\alpha-1} \frac{1}{e^{\beta_{c}\epsilon} - 1}
$$
Under a change of variables $x = \beta_{c} \epsilon$, this becomes

$$
N = C (k T_{c})^{\alpha} \int dx \frac{x^{\alpha - 1}}{e^{x} - 1} = C (k T_{c})^{\alpha} F(\alpha)
$$
Rearranging this and solving for $T_{c}$ gives the answer. 


**(c)** As a function of $\alpha$, the integral $F(\alpha)$ diverges to positive infinity as $\alpha \to 1$, has a minimum at $\alpha \approx 2.1$, and grows again for larger $\alpha$. Sketch the critical temperature as a function of $\alpha$, assuming $C$ is independent of $\alpha$.


**(d)** The density of states in a 1-dimensional harmonic potential trap has $\alpha = 1$. Will Bose-Einstein condensation be observed in this system? Explain your reasoning.

**Solution:**
At $\alpha = 1$, $F(\alpha) = \infty$, and $T_{c} = 0$. This means BEC will not be observed int his setting, since zero temperature is unattainable. 


**(e)** For free particles confined to a box in $D$ dimensions, $\alpha = D/2$. What is the minimal spatial dimension for Bose-Einstein condensation to occur at finite temperature? Explain your reasoning.

**Solution:**
We require $\alpha = D/2 > 1$ for the existence of a finite-temperature BEC transition. This means $D > 2$ . So the minimal spatial dimension for BEC to occur is ours, $D = 3$. Lucky us. 


***


### Problem 5

Suppose you have $N$ particles with spin $1/2$, mass $m$, and energy $E(\mathbf{p}) = \gamma |\mathbf{p}|^{3}$. The momentum takes on values $\mathbf{p} = \frac{h}{2L}\left( n_{x} \hat{x} + n_{y} \hat{y} + n_{z} \hat{z} \right)$, where $n_{x}, n_{y}, n_{z}$ are positive integers, $L$ is the linear dimension of the region in which the particles are contained, and $h$ is Planck's constant.

**(a)** Prove that the density of states is $g(\varepsilon) = \frac{8 \pi V}{3 \gamma h^{3}}$. (Remember spin degeneracy.)

**Solution:**
For free particles, we can use the semi-classical derivation of the density of states, with $g = 2$ reflecting the degeneracy due to the two orientations of spin 1/2:

$$
\mathcal{N}(\epsilon) = g\int_{E({\bf p}) < \epsilon} \frac{d^{3} {\bf x} d^{3} {\bf p}}{h^{3}} = \frac{V}{h^{3}} \frac{4}{3} \pi p_{max}^{3}
$$

Next, since $\epsilon = \gamma p_{max}^{3}$, I get

$$
\mathcal{N}(\epsilon) = 2\frac{4 V}{3 \gamma h^{3}} \epsilon
$$
And the density of states follows

$$
g(\epsilon) = \frac{d \mathcal{N}(\epsilon)}{d \epsilon} = \frac{8 V}{3 \gamma h^{3}}
$$


**(b)** Find the Fermi energy as a function of the particle density $\rho = N/V$.

**Solution:**
The fermi energy is defined by the equation for the total number of fermions at zero temperature with $\mu = E_{F}$:

$$
N = \int_{0}^{E_{F}} d \epsilon \, g(\epsilon) = \frac{8 V}{3 \gamma h^{3}} E_{F}
$$
which gives

$$
E_{F} = \frac{3 \gamma h^{3} \rho}{8}
$$


**(c)** Calculate the internal energy $U$ and the degeneracy pressure $P$ at $T = 0$. What is $PV/U$?

**Solution:**
The internal energy is given by the formula

$$
U = \int_{0}^{E_{F}} \, d\epsilon \, g(\epsilon)\, \epsilon = \frac{8 V}{3 \gamma h^{3}} \frac{1}{2} E_{F}^{2} = \frac{1}{2} N E_{F}
$$
To get the last formula, I used the fact, found above, that $N= 8 V E_{F}/ 3 \gamma h^{3}$. 

The degeneracy pressure comes from the grand potential

$$
\Phi = - k T \ln \mathcal{Z} = - k T \ln \prod_{{\bf n}} \left(1 + e^{ - \beta (E({\bf n})- \mu)}\right)
$$
The log of the product becomes


$$
\ln \prod_{{\bf n}} \left(1 + e^{ - \beta (E({\bf n})- \mu)}\right) = \sum_{{\bf n}} \ln \left(1 + e^{ - \beta (E({\bf n})- \mu)}\right) \approx \int d\epsilon \, g(\epsilon) \ln \left(1 + e^{ - \beta (\epsilon- \mu)}\right)
$$
At zero temperature $\beta \to \infty$. We get

$$
\lim_{T \to 0} \ln \left(1 + e^{ - \beta( \epsilon - \mu)}\right) = \beta (\mu - \epsilon) , \quad {\rm for} \, \epsilon < \mu
$$
and zero for $\epsilon > \mu$. At zero temperature, the chemical potential is just $\mu = E_{F}$. Plugging this in to the formula for the grand potential gives

$$
\Phi = - k T \int d\epsilon \, g(\epsilon) \, \frac{1}{k T} (E_{F} - \epsilon) = - E_{F} N + U = - \frac{1}{2} N E_{F}
$$
But we also know, from the Euler relation, and the definition of the grand potential

$$
\Phi = U - TS - \mu N = - PV
$$
Therefore

$$
P = \frac{1}{2} \rho E_{F}
$$

The requested ratio is

$$
\frac{PV}{U} = 1 
$$

**(d)** How much work is required to compress the degenerate gas to half its volume?

To get the work, we use

$$
P = \frac{N}{2 V} \frac{3 \gamma h^{3} N}{8V} =  \frac{3 \gamma h^{3} N^{2}}{16}\frac{1}{V^{2}} \equiv A \frac{1}{V^{2}}
$$
This captures the $V$ dependence, since $N$ will not change, and $\gamma$ and $h$ are fixed as well. Thus

$$
W = \int_{V/2}^{V} P dV = \int_{V/2}^{V} A \frac{dV}{V^{2}} = \frac{A}{V}
$$


***

### Problem 6

Consider a gas of $N$ non-interacting classical particles in $D$ dimensions with energy $E(\mathbf{p}) = A |\mathbf{p}|^{\alpha}$, confined to a volume $V$. Calculate the pressure $P$, internal energy $U$, and check the ratio $PV/U$. This should match your result for Problem 5(c) with appropriately chosen $D$ and $\alpha$. For this problem, you must start with the **classical partition function**: for a single particle with energy $E(\mathbf{x}, \mathbf{p})$ in $D$ dimensions,

$$
Z_{1} = \int \frac{d^{D}\mathbf{x}\, d^{D}\mathbf{p}}{h^{D}}\, e^{-\beta E(\mathbf{x}, \mathbf{p})},
$$

and for many indistinguishable and non-interacting particles, $Z_{N} = Z_{1}^{N}/N!$.


**Solution:**
To calculate pressure and internal energy, we need to only isolate the volume $V$ and $\beta$ dependence of the partition function. To do this, we first convert to spherical coordinates

$$
d^{D} {\bf p} = d\Omega_{D} p^{D-1} dp
$$
The integral over ${\bf x}$ yields a factor of volume $V$. We can also do the integral over the solid angle $\int d\Omega_{D} = \Omega_{D}$, but I will not specify it, because i don't have to. So we get

$$
Z_{1} = \frac{V}{h^{D}} \Omega_{D} \int_{0}^{\infty} dp \,\, p^{D-1} \, e^{ - \beta A p^{\alpha}}
$$
Define $x = \beta p^{\alpha}$, then $p = (x/\beta)^{1/\alpha}$ and $dp = \frac{1}{\beta^{1/\alpha}} \frac{1}{\alpha} x^{1/\alpha - 1} dx$ and

$$
dp \, p^{D - 1} = \left(\frac{1}{\beta^{1/\alpha}} \frac{1}{\alpha} x^{1/\alpha - 1} dx \right) \left( \frac{x^{\frac{D - 1}{\alpha}}}{\beta^{(D-1)/\alpha}}\right) \,  = \frac{1}{\beta^{D/\alpha}} \frac{1}{\alpha} x^{\frac{D}{\alpha} - 1} dx
$$

So 

$$
Z_{1} = \frac{V}{\beta^{D/\alpha}}  \frac{1}{h^{D}} \Omega_{D} \frac{1}{\alpha} \int_{0}^{\infty} dx \, x^{(D/\alpha) - 1} e^{ - x} \equiv \frac{V}{\beta^{D/\alpha}} C
$$
For a gas of $N$ such particles, we use the full partition function $Z_{N} = Z_{1}^{N}/N!$, which gives

$$
Z_{N} = \frac{V^{N}}{\beta^{N D/\alpha}} \frac{C^{N}}{N!}
$$

The energy is

$$
U = - \frac{\partial}{\partial \beta} \ln Z_{N} = \frac{N D}{\alpha} k_{B} T
$$

And the pressure

$$
P = - \frac{\partial F}{\partial V} = - \frac{\partial }{\partial V}\left( - k_{B} T \ln Z_{N}\right) = \frac{N k_{B} T}{V}
$$
Which is just the ideal gas law. Combining these gives

$$
\frac{P V}{U} = \frac{\alpha}{D}
$$

***

### Problem 7

A classical particle of mass $m$ lives in one dimension, and moves inside a quartic potential energy $V(x) = \lambda x^{4}$. The total energy is kinetic plus potential energy, $E(x, p) = \frac{p^{2}}{2m} + \lambda x^{4}$.

**(a)** Calculate the heat capacity of a non-interacting gas of $N$ such particles. Compare to what you expect from the equipartition theorem $C_{V} = (f/2) N k T$. Use the **classical partition function** (given in Problem 6) for this.

**Solution:**
The classical partition function for a single particle is
$$
Z_{1} = \int \frac{dx dp}{h} e^{ - \beta p^{2}/2m - \beta \lambda x^{4}}
$$
Rescaling $P = \sqrt{\beta/2m} p$, and $X = (\beta \lambda)^{1/4} x$, I get
$$
Z_{1}(\beta) = \frac{1}{(\beta/2m)^{1/2}} \frac{1}{(\beta \lambda)^{1/4}} \int \frac{dX dP}{h} e^{ - P^{2} - X^{4}}  = \beta^{ - 1/2 - 1/4} Z_{1}(1)
$$
Which means for $N$ particles,
$$
Z_{N}(\beta) = \beta^{ - 3 N/4} Z_{N}(1)
$$
and
$$
U = - \frac{\partial}{\partial \beta} \ln Z_{N}(\beta) = \frac{3 N}{4} k_{B} T
$$



**(b)** Calculate both the average velocity $\langle v \rangle$ and the root-mean-squared $v_{RMS} = \sqrt{\langle v^{2} \rangle}$. How does it depend on the confining potential? Recall that the momentum is related to the velocity $p = mv$, and that it can take positive and negative real values.


**Solution:**

The average velocity is given by
$$
\langle v \rangle = \langle \frac{p}{m}\rangle = \int \frac{dx dp}{h} \frac{e^{ - \beta E(x, p)}}{Z_{1}} \, \frac{p}{m} = \left(\int_{-\infty}^{\infty} \frac{dx}{h} e^{ - \beta \lambda x^{4}} \right) \left( \int_{-\infty}^{\infty} dp \, e^{ - \beta p^{2}/2m} \frac{p}{m}\right)/Z_{1}
$$
The integral over $p$ will be zero, since the Gaussian is symmetric while $p/m$ is antisymmetric. Therefore, $\langle v \rangle = 0$. To get the next part, it will be useful to get the velocity distribution. Notice that
$$
Z_{1} = \left(\int_{-\infty}^{\infty} \frac{dx}{h} e^{ - \beta \lambda x^{4}} \right) \left( \int_{-\infty}^{\infty} dp \, e^{ - \beta p^{2}/2m} \right)
$$
The integral over $x$ will cancel, and we are left with

$$
\langle v \rangle = \left( \int_{-\infty}^{\infty} dp \, e^{ - \beta p^{2}/2m} \frac{p}{m}\right)/\left( \int_{-\infty}^{\infty} dp \, e^{ - \beta p^{2}/2m} \right)
$$
The gaussian integral can be evaluated explicitly, and gives
$$
 \int_{-\infty}^{\infty} dp \, e^{ - \beta p^{2}/2m}  = \sqrt{2\pi m/\beta} 
$$
Next, we change variables in the integral to $v$. 

$$
\langle v \rangle = \frac{1}{\sqrt{2\pi m/\beta}} \int m dv e^{ - \beta m v^{2}/2} \, v \equiv \int dv P(v) v 
$$

where we have introduced

$$
P(v) = \frac{m}{\sqrt{2\pi m k_{B} T}} e^{ - \beta m v^{2}/2}
$$
This is the probability distribution of the velocity. Notice that it does not depend at all on the confining potential. 

Next, I'll use $P(v)$ to calculate 

$$
\langle v^{2} \rangle = \int_{-\infty}^{\infty} dv P(v) v^{2} = \int dv \, v^{2} \, \frac{m}{\sqrt{2\pi m k_{B} T}} e^{ - \beta m v^{2}/2}
$$

To simplify, change variables $x = \sqrt{\beta m/2} v$. then 

$$
dv \,\,v^{2} = \frac{1}{(\beta m/2)^{3/2}} dx \, x^{2}
$$
And

$$
\langle v^{2} \rangle = \frac{1}{(\beta m/2)^{3/2}} \frac{m}{\sqrt{2\pi m k_{B} T}} \int_{-\infty}^{\infty} dx \, x^{2} \, e^{ - x^{2}}
$$

$$
\langle v^{2} \rangle = \frac{2 }{\beta m} \frac{1}{\sqrt{ \pi  }}\int_{-\infty}^{\infty} dx \, x^{2} \, e^{ - x^{2}}
$$
We can actually evaluate this integral via integration by parts

$$
\int dx \, x \, \left( - \frac{1}{2}\frac{\partial}{\partial x} e^{ - x^{2}}\right) = - \frac{x}{2} e^{ - x^{2}} \Big|_{-\infty}^{\infty} + \frac{1}{2} \int  e^{ - x^{2}} dx  = \frac{1}{2} \sqrt{\pi}
$$

This means

$$
\langle v^{2}\rangle = \frac{k_{B} T}{m}
$$

***

### Problem 8

The partition function for a van der Waals gas has the form

$$
Z(N, V, T) = f(N, V)\, T^{C_{V}/k}\, e^{aN^{2}/V k T},
$$

where $f(N, V)$ is a function of $N$ and $V$, but not temperature. $C_{V}$ is the heat capacity at constant volume, and the constant $a$ represents an attractive force between particles.

**(a)** What is the internal energy of the gas? Comment on the influence of the attractive force. Does the limit $a \to 0$ make sense?

**Solution:**
In terms of $\beta$

$$
Z(N, V, T) = f(N, V)\, (k_{B} \beta)^{-C_{V}/k}\, e^{ \beta aN^{2}/V},
$$
Internal energy is
$$
U = - \frac{\partial}{\partial \beta} \ln Z = C_{V} T - \frac{a N^{2}}{V}
$$


**(b)** Consider such a gas confined by a partition to occupy half of the volume of a box. The partition is quickly removed, and the gas is allowed to freely expand to fill the volume. What thermodynamic state variable is conserved during this process, i.e. what variable stays constant? What is the final temperature?

**Solution:**
Free expansions in an insulated container means $Q = 0$ and $W = 0$, which combined with the first law of thermodynamics implies $\Delta U = 0$. However, since $U$ depends on volume, we no longer have that $\Delta U = 0$ implies $\Delta T = 0$. Instead, 
$$
C_{V} T_{i} - \frac{a N^{2}}{V} = C_{V} T_{f} - \frac{ a N^{2}}{2 V}
$$Solving this gives
$$
T_{f} - T_{i} = - \frac{ a N^{2}}{2 C_{V} V}
$$
So the gas cools down.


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
