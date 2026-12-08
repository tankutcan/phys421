---
title: "Lecture 22"
---

In this lecture, we revisiting [Lecture 21](lecture-21.html) but using the density of states
## Density of States

There is a more general approach to calculating thermodynamic averages that employs the density of states.

Let's go back to that expression we used to calculate the average $N$

$$
N(\varepsilon) = \sum_{\varepsilon(q)< \varepsilon} 1
$$


What precisely is this formula saying? It is giving us the total number of microstates with energy level less than $\varepsilon$. 

We really encounter just a handful of examples in this class. One is the free particle

$$
E = \frac{|{\bf p}|^{2}}{2m}
$$

In quantum mechanics, there is the deBroglie formula $p = h/\lambda$. Particles are waves. In a finite box, the wavelengths will be half-integer multiples of the box length $\lambda = 2 L / n$ , so $2L, L, 2L/3, ...$ 

In this way, not every wavelength is allowed. This then implies not every momentum is allowed, the allowed momenta are (in 1D)

$$
p = \frac{h n}{2 L}
$$
The energy is

$$
E_{n} = \frac{h^{2} n^{2}}{8 m L^{2}} = E_{1} n^{2}
$$

Let's ask about the density of states here. Given an energy $\varepsilon$, how many states lie below this energy? We say approximately that $E_{1} n^{2} = \varepsilon$, and $n_{max} \sim \sqrt{ \varepsilon/E_{1}}$.

In this case, we get

$$
N(\varepsilon) = \sqrt{ 8 m L^{2} \varepsilon/h^{2}}
$$


What would we get from the classical formula? In that case, 

$$
N = \int \frac{dx dp}{h} = L p_{max}/h = L \sqrt{2 m \varepsilon}/h
$$

We are off by a factor of two, which can be fudged by using the spin degeneracy of fermions. 




The 3D density of states is shown in the book to have the following scaling 

$$
g(\varepsilon) = A\sqrt{\varepsilon}
$$
Let's use this to calculate $A$. At zero temperature, the total number is given by 

$$
N = \int_{0}^{E_{F}} g(\varepsilon) d \varepsilon = A\int d \varepsilon \, \sqrt{\epsilon} = A \frac{2}{3} E_{F}^{3/2} 
$$

which implies 

$$
A = \frac{3 N}{2 E_{F}^{3/2}}
$$
Now, let's use this to calculate the total energy at zero temperature:

$$
U = \int_{0}^{E_{F}} \varepsilon g(\varepsilon) d\varepsilon = A \int \varepsilon^{3/2} d \varepsilon = \frac{2 A}{5} E_{F}^{5/2} = \frac{3}{5} N E_{F}
$$
So remarkably, the energy density $U/N$ is nonzero (and quite large) at zero temperature. 


Finally, let's calculate the pressure. Since $\mu = E_{F}$, we get from the grand potential:

$$
PV  = k T \ln \mathcal{Z} = k T \sum_{q} \ln \left(1 + e^{ - \beta (\epsilon(q) - \mu)}\right) = k T \beta \sum_{q< q_{max}}(\epsilon(q) - \mu) = | U - \mu N| = \frac{2}{5} N E_{F}
$$

So at zero temperature, there is not only finite kinetic energy, but a finite pressure!
