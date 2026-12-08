---
title: "Lecture 23"
---

# Heat capacity of 2D graphene: electrons vs phonons

![](images/Screenshot%202026-12-07%20at%208.37.32%20PM.png)
Graphene is a 2D material consisting of a single layer of carbon atoms arranged in a hexagonal "honeycomb" lattice. It was isolated by physicists Andre Geim and Konstantin Novoselov on one of their "Fridays evening experiments", where they took some scotch tape to a block of graphite and quickly pulled it off. In doing so, they were able to isolate a single-atom thick layer of graphene, verified via microscope. This would be completely unbelievable if it weren't documented ([see this discussion](https://www.nobelprize.org/prizes/physics/2010/novoselov/interview/)), and indeed verified by any physicist working on graphene today (ask our very own Professor Jiang-Xiazi Lin!)

In this lecture, I'll ask a simple question: what is the heat capacity of graphene due to the presence of electrons. The starting point comes from understanding the energy of electrons in graphene. Band structure theory deals precisely with the problem of determining the allowed energies of an electron in some crystal structure. We will borrow the main conclusion from this rich theory, which is that when the chemical potential is close to zero, a point known as charge neutrality, the energy of graphene electrons is "relativistic"

$$
\epsilon({\bf p}) = \pm v_{F} | {\bf p}|
$$

where $v_{F}\approx 10^{6} m/s$. So they are not literally relativistic ($v_{F}$ is much smaller than the speed of light), but they have the same energy-momentum relation. Furthermore, it happens that each energy state has a degeneracy of $g = 4$, i.e. there are four distinct quantum states for a given energy. These come from the two electron spin (which have the same energy when there is no magnetic field) and two inequivalent points in the band structure which have the same energy. These are physics details that you can read up on, but that don't matter for the present lecture - all you need to know is $g = 4$. 

Next, we want to calculate the total energy of the electrons for a given chemical potential close to zero. For a fermionic system, the total energy is

$$
U = g\sum_{{\bf p}} \bar{n}_{FD}(\epsilon({\bf p}))
$$
The complication with the energy-momentum relation is that it is unbounded from below. However, what actually happens in graphene is that the form of the energy simply changes, and it will be bounded. The linear energy-momentum relation is just the approximate behavior close to $\mu = 0$. Therefore, in order to get a sensible result, I will measure the energy with respect to a reference:

$$
\Delta U = \sum_{{\bf p} \, s.t.\, \epsilon({\bf p}) > 0} \bar{n}_{FD}(\epsilon({\bf p}))
$$

Next, I will go to the continuum approximation of this using the density of states

$$
\Delta U = \int_{0}^{\infty} d \epsilon \, g(\epsilon)\,  \epsilon \, \bar{n}_{FD}(\epsilon)
$$

The density of states can be calculated for free particles using the classical phase space volume. First, I find the total number of states with energy in the interval $[0, \epsilon]$, 

$$
\mathcal{N}(\epsilon) = g\frac{1}{h^{2}} \int d^{2} {\bf x} \int_{\epsilon({\bf p} )< \epsilon} d^{2} {\bf p} = 4\frac{A}{h^{2}} \pi p_{max}^{2}
$$
And since $\epsilon = v_{F} p_{max}$, $\mathcal{N}(\epsilon) = 4(\pi A/ v_{F}^{2} h^{2}) \epsilon^{2}$ and the density of states is

$$
g(\epsilon) = \frac{d \mathcal{N}(\epsilon)}{d\epsilon} = 4\frac{2 \pi A}{ h^{2} v_{F}^{2}} \epsilon
$$

Inserting this into the total energy gives

$$
\Delta U =  4\frac{2\pi A}{h^{2} v_{F}^{2}} \int_{0}^{\infty} d\epsilon \frac{\epsilon^{2}}{e^{ \beta \epsilon - \beta \mu} + 1}
$$

Close to charge neutrality, $\mu \approx 0$, and we can apply the familiar dimensional analysis argument to get

$$
\Delta U \approx 4\frac{2\pi A}{h^{2} v_{F}^{2}} (k T)^{3} \int_{0}^{\infty} dx \frac{x^{2}}{e^{ x} +1}
$$

From this, we get the heat capacity

$$
C = \frac{d \Delta U}{d T} = B_{e} T^{2}
$$
where 

$$
B_{e} = 4\frac{6 \pi k^{3} A}{h^{2} v_{F}^{2}} \int_{0}^{\infty} dx \frac{x^{2}}{e^{x} +1}
$$


This is an interesting result, because for typical metals with 3D electron charge carries that have a non-relativistic energy-momentum relation $\epsilon \sim | {\bf p}|^{2}$, the heat capacity is typically linear in temperature $C \sim T$. 



## Phonon contribution to heat capacity

There are more than just electronic degrees of freedom in graphene. Since it is a lattice, it can also vibrate, and heat can be transferred into thermal energy stored in vibrational modes. 
![](images/Screenshot%202026-12-07%20at%208.37.51%20PM.png)

To model this, we treat the vibrations as bosonic modes which have a frequency related to their momentum that also looks relativistic, but with the speed of sound $c_{s} \approx 10^{4} \, m/s$ :

$$
\omega({\bf k}) = c_{s} | {\bf k}| = c_{s} \sqrt{ k_{x}^{2} + k_{y}^{2}}
$$

These are quantum oscillators, and so the energy of these modes is just $\hbar \omega$. Since phonons are bosons, each mode can have arbitrarily high occupation. Furthermore, phonons have a chemical potential exactly equal to zero, since they can freely be created and destroyed (there is no conservation of phonon number). Therefore, we must use the grand canonical ensemble for bosons with $\mu =0$ to calculate the total energy

$$
U = \int_{0}^{\infty} d\epsilon \, g(\epsilon) \, \epsilon\, \frac{1}{e^{ \beta \epsilon} - 1}
$$

Note the minus sign in the denominator. The density of states is nearly identical to what we found above, except now we have a different speed $c_{s}$ and a different degeneracy $g = 2$ for phonons. We get

$$
g_{ph}(\epsilon) = 2\frac{2 \pi A}{ h^{2} c_{s}^{2}} \epsilon
$$

From which we get

$$
U = \frac{4 \pi A}{h^{2} c_{s}^{2}} (k T)^{3} \int_{0}^{\infty} dx \frac{x^{2}}{e^{x} - 1}
$$

And the heat capacity

$$
C_{ph} = \frac{d U}{dT} = B_{ph} T^{2}
$$

where

$$
B_{ph} = \frac{4 \pi k^{3} A}{h^{2} c_{s}^{2}} \int_{0}^{\infty} dx \frac{x^{2}}{e^{x} - 1}
$$

So the heat capacity actually scales with temperature in the same way as the electron heat capacity in graphene. This is in stark contrast to normal metals in 3D, for which the phonon heat capacity is cubic in temperature $C_{ph} \sim T^{3}$. Therefore, in graphene the dominant contribution is determined by the competition between the prefactors $B_{ph}$ and $B_{e}$, we have

$$
\frac{B_{ph}}{B_{e}} \sim \frac{v_{F}^{2}}{c_{s}^{2}} \sim 10^{4}
$$

Which suggests that the vibrational modes are the dominant contribution to the heat capacity at low temperatures and near the charge neutrality point $\mu = 0$ in graphene.
