---
title: "Lecture 24"
---

# Bosons

The **grand partition function** is 
$$
\mathcal{Z} = \sum_{n(0), n(1), ...,}e^{ - \beta \sum_{q}\left( \varepsilon(q) - \mu \right) n(q)}
$$

For bosons, it is an infinite sum


$$
\mathcal{Z} = \prod_{q} \left( \sum_{n(q)= 0}^{\infty} e^{ - \beta (\varepsilon(q) - \mu) n(q)}\right) = \prod_{q} \frac{1}{1 - e^{ - \beta (\epsilon(q) - \mu)}}
$$

Similarly, we now get the average distribution, from

$$
\ln \mathcal{Z} = -\sum_{q} \ln \left(1 - e^{ - \beta(\varepsilon(q) - \mu)}\right)
$$


$$
\langle N \rangle = \frac{1}{\beta}\partial_{\mu} \ln \mathcal{Z} = \sum_{q} \frac{e^{ - \beta (\varepsilon(q) - \mu)}}{1 - e^{ - \beta (\varepsilon(q) - \mu)}} = \sum_{q} \frac{1}{ e^{ \beta (\varepsilon(q) - \mu)}-1} \equiv \sum_{q} n_{BE}(\varepsilon(q))
$$

where

$$
n_{BE}(\varepsilon) = \frac{1}{ e^{ \beta (\varepsilon - \mu)}-1}
$$

 is the Bose-Einstein distribution. 

Notice that it can be negative for certain values of $\epsilon(q)$, at a fixed $\mu$. In this case, the grand partition function is simply not defined. The infinite sum doesn't converge. More specifically, it sets a bound on the chemical potential for which the grand partition function can be defined:

$$
\mu < \varepsilon_{min}
$$
where $\varepsilon_{min}$ is the lowest value that the energy takes, i.e. the ground state energy. 


## Bose-Einstein Condensation

The discovery of Bose-Einstein condensation was an impressive experimental feat. The theoretical prediction was made in the years immediately following the quantum revolution, initially by S. N. Bose and extended by Einstein. From a footnote of [this article](https://plato.stanford.edu/entries/physics-experiment/app3.html):

*"Bose’s paper had originally been rejected by the Philosophical Magazine. He then sent it, in English, to Einstein with a request that if Einstein thought the paper merited publication that he would arrange for publication in the Zeitschrift fur Physik. Einstein personally translated the paper and submitted it to the Zeitschrift fur Physik, adding a translator’s note, “In my opinion, Bose’s derivation of the Planck formula constitutes an important advance. The method used here also yields the quantum theory of the ideal gas, as I shall discuss elsewhere in more detail”"*

The cartoon picture of BEC is that at sufficiently low temperatures, if particles are bosonic, there will be a macroscopic occupation of the ground state. Recall this would be impossible for fermions because of the Pauli exclusion principle. A remarkable feature of BEC is that it behaves like a phase transition: there exists a critical temperature, above which the ground state is empty, and below which its occupation becomes large. 



![](images/Screenshot%202026-12-07%20at%2010.46.06%20AM.png)
From [Ketterle, Durfee, Stamper-Kurn Review article](https://arxiv.org/abs/cond-mat/9904034)

This phenomenon was observed experimentally in two groups, one in MIT (led by W. Ketterle), and one in JILA (led by C. E. Wiemann and E. A. Cornell). Below is the discovery article published by the JILA group:

![](images/Screenshot%202026-12-07%20at%201.34.19%20PM.png)

Evidence of the existence of a BEC in these experiments came from two places. One, which is the image shown above, is the measured velocity distribution of atoms. Above the critical temperature, the velocity distribution is expected to be governed by the well-known Maxwell-Boltzmann distribution, something we covered in class, and something that is discussed in the book. However, below the critical temperature, it is expected that the distribution will become bimodal - some number of atoms in the normal phase will be described by the Maxwell velocity distribution, while the rest will be in the ground state, producing an enhanced peak at the origin. The 3D illustration above of the experimental measurements reveal precisely this enhanced peak. 


The velocity distribution is one way to confirm that the experiments indeed produce BEC. There are other observables which can be measured, and which we can produce theoretical predictions for given what we've learned in this class.

The paper below shows a plot of the fraction of atoms in the ground state $N_{0}/N$ vs. the ratio of the temperature to the critical temperature $T/T_{c}$. Can we supply a prediction for the structure of this curve, and the specific value of $T_{c}$? This is what we'll do below.

![](images/Screenshot%202026-12-07%20at%201.33.59%20PM.png)

We start by considering free particles confined to a box. The energy is purely kinetic energy $E = |{\bf p}|^{2}/2m$ and the particles live in three dimensions. In this case, the density of states is given by
$$
g(\epsilon) = \frac{2 (2\pi m)^{3/2}}{\sqrt{\pi}  h^{3}} V \sqrt{\epsilon}
$$
For a derivation, see the textbook. As usual, we assume the lowest energy state has $\epsilon = 0$. 

The usual logical of the grand canonical ensemble is that one has a fixed temperature and chemical potential $\mu$, and the number of particles is a fluctuating quantity that we calculate via

$$
\langle N \rangle = \sum_{{\bf q}} \bar{n}_{BE} \left( \epsilon({\bf q})\right)
$$
Here ${\bf q} = (q_{x}, q_{y}, q_{z})$ labels the quantum state, and $\epsilon({\bf q}) = h^{2} |{\bf q}|^{2}/ 2 m L^{2}$ for a the quantum energy levels of a free particle in a box of linear dimension $L$. With the density of states, we take the continuum approximation
$$
\langle N \rangle = \int_{0}^{\infty} d \varepsilon \, g(\varepsilon) \, \frac{1}{e^{ \beta (\varepsilon - \mu)} - 1} \equiv F(\mu) \quad (1)
$$


For phonons and photons, one has $\mu = 0$. This reflects the fact that phonons and photons are bosonic particles that can be freely created and destroyed. Conversely, if we are dealing with a system of atoms, they cannot be created or destroyed without costing free energy. In this case, we can put it in diffusive equilibrium with a reservoir that actually exchanges particles. This means $\mu$ becomes a parameter that we can tune to adjust the average number of particles in the system. 

Equivalently, if we keep putting particles in the system, we are effectively changing the chemical potential. In the case of trapped atoms in the BEC experiments, there is a fixed number of atoms $N$. This fixed number, at a given temperature, will raise the chemical potential to be $\mu(N)$, which is going to be a function of $N$.  Let us use

$$
\ell_{Q} = h/\sqrt{2\pi m k T}
$$
And rewrite the density of states

$$
g(\epsilon) = \frac{2  V}{\sqrt{\pi} (k T)^{3/2} \ell_{Q}^{3}} \sqrt{\epsilon}
$$


Then 

$$
\langle N \rangle = \frac{2 V}{\sqrt{\pi} ( k T)^{3/2} v_{Q}} \int d\epsilon \, \sqrt{\epsilon} \frac{1}{e^{ \beta \epsilon - \beta \mu} - 1} = \frac{2 V}{\sqrt{\pi} v_{Q}} \int dx \frac{\sqrt{x}}{e^{x - \beta \mu} - 1}
$$
which you should read as being a function of $\beta \mu$. We plot this as a function of $\beta \mu$ below for different temperature. Notice that the temperature dependence  is coming through $v_{Q}$. Below, $T_{0}$ is just some numerical reference temperature, just to get numerical plots:





![](images/Screenshot%202026-12-07%20at%207.46.01%20PM.png)


Since the ground state has energy $\epsilon = 0$, we must always have $\mu < 0$. We can see that something a little concerning will happen if we keep decreasing temperature. There is only one value of $\langle N \rangle = N$, fixed by the number of bosons placed in the trap. This is illustrated by the dotted line. For large enough temperature, there will be a value of $\mu$ for which the dashed line intercepts the solid curve. However, for sufficiently small $T$, there will be no allowed $\mu$ at which the curves intercept. There is however one special value of temperature at which the intercept is at $\mu = 0$ This sets the critical temperature, below which we've got problems, and we must revisit our assumption. Let's first identify this critical temperature. 

First, define the function:

$$
f(\beta \mu) = \int dx \frac{\sqrt{x}}{e^{ x - \beta \mu} - 1}
$$
In terms of this, the critical temperature is found implicitly from
$$
N = \frac{2 V}{\sqrt{\pi}} \left(\frac{2\pi m k T_{c}}{h^{2}}\right)^{3/2} f(0) \quad (2)
$$
What happens for $T < T_{c}$? What was the fatal assumption? It turns out, it was the continuum limit that employs the density of states. The density of states vanishes as $\epsilon \to 0$, but the ground state occupation close to $\mu = 0$ is macroscopically large, since it scales like

$$
n_{B}(0) = \frac{1}{e^{ -\beta \mu} - 1} \approx \frac{1}{\beta \mu}
$$
In the limit $T \to 0$, all of the bosonic particles will fall to their ground state, and so

$$
N = \frac{1}{e^{-\beta \mu} - 1} \Rightarrow \frac{1}{N} + 1 = e^{ \beta \mu}
$$
So that

$$
\mu = -k T \log \left(1 + \frac{1}{N}\right)
$$

So at very low temperatures, the chemical potential reaches zero. The critical temperature signals the point at which the ground state occupation starts to seriously compete with the occupation of the rest of the energy levels. To do this accounting, we split the total number of particles in $N_{0}$ which occupy the ground state, and $N_{ex}$ which occupy all other states. 

$$
N = N_{0} + N_{ex}
$$
The interpretation of the integral expression above, involving the density of states, is that it gives us the total number of particles in the *excited* states, i.e. 

$$
N_{ex} = \frac{2 V}{\sqrt{\pi}} \left(\frac{2\pi m k T}{h^{2}}\right)^{3/2} f(\beta \mu), 
$$
For $T > T_{c}$, $N = N_{ex}$ and we don't have to flex this interpretation too hard. However, for $T< T_{c}$, since a large fraction of the total number of particles occupies the ground state, we have to be precise in distinguishing exactly which particles the formula (1) is counting. 

With this, we can write

$$
N=  N_{0}+N_{ex}  = \frac{1}{e^{ - \beta \mu} - 1} + \frac{2 V}{\sqrt{\pi}} \left(\frac{2\pi m k T}{h^{2}}\right)^{3/2} f(\beta \mu) 
$$

This gives us a new implicit equation which we can solve for $\mu(N)$. That is plotted below
![](images/BEC%20mu%20vs%20T%20at%20fixed%20N.png)
This tells us that below the critical $T$, the chemical potential is very close to zero. Therefore, in this region, I will approximate 

$$
N=  N_{0}+N_{ex}  \approx  N_{0} + \frac{2 V}{\sqrt{\pi}} \left(\frac{2\pi m k T}{h^{2}}\right)^{3/2} f(0) 
$$
Next, using the formula for the critical temperature (2), this can be written

$$
N = N_{0} + \left( \frac{T}{T_{c}}\right)^{3/2} N
$$

Rearranging gives 
$$
N_{0} = N \left(1 - (T/T_{c})^{3/2}\right) \quad (3)
$$
From this, we can also get the temperature dependence of the chemical potential below the critical temperature. Use the explicit formula for $N_{0}$:

$$
N \left(\frac{T}{T_{c}}\right)^{3/2} + \frac{1}{e^{-\beta \mu} - 1} = N
$$

Solving for $\mu(N, T)$ gives:

$$
\frac{1}{N \left(1 - \left(\frac{T}{T_{c}}\right)^{3/2} \right)}+ 1= e^{- \beta \mu}
$$

$$
\mu = - k T \log \left( 1 + \frac{1}{N (1 - (T/T_{c})^{3/2})}\right)
$$
Which has the correct limit as $T \to 0$. 


It turns out, Eq. (3) is not the experimentally observes function, so something is wrong. If you revisit the caption for the figure, it says the prediction is for an ideal Bose gas in a harmonic potential. In deriving Eq. (3), I assumed that the potential was zero and that the Bose gas was in a finite box of volume $V$. 


### Bose Gas in Harmonic Potential

Much of the machinery above is relevant for the problem of an ideal Bose gas in a harmonic potential. The most important difference, however, is the density of states. A harmonic potential has energy states labeled by three positive integers:

$$
E({\bf q}) = \hbar \omega (q_{x} + q_{y} + q_{z})
$$

This is like the Einstein solid, with three oscillators. Let us first ask how many states have $q_{x} + q_{y} + q_{z} = q$. This will be given by

$$
\Omega(q) = \left( { q + 3 - 1 \atop 3-1}\right) = \left( { q + 2 \atop 2}\right) = \frac{(q+2)!}{q! 2!} = \frac{(q + 2)(q + 1)}{2}
$$

The total number of states with energy less than or equal to $\hbar \omega q$ is then

$$
\mathcal{N}(\hbar \omega q) = \sum_{k = 0}^{q} \frac{(k+2)(k+1)}{2}
$$

This in fact has a closed formula (i looked it up):

$$
\mathcal{N}(\hbar \omega q) = \frac{(q + 1)(q+2)(q+3)}{6}
$$
Using $\epsilon = \hbar \omega q$, we get the leading behavior

$$
\mathcal{N}(\epsilon) = \frac{\epsilon^{3}}{6 (\hbar \omega)^{3}}
$$
In which case the density of states is

$$
g(\epsilon) = \frac{d \mathcal{N}(\epsilon)}{d \epsilon} = \frac{\epsilon^{2}}{2 (\hbar \omega)^{3}}
$$

The important point here is that $g(\epsilon) \sim \epsilon^{2}$. Let's use this above to calculate the critical temperature. Recall, we did this by setting $\mu = 0$ and finding the temperature $T_{c}$ which satisfies

$$
N = \int_{0}^{\infty} d\epsilon g(\epsilon) \frac{1}{e^{ \beta \epsilon} - 1} = \frac{1}{2 (\hbar \omega)^{3}} \int d \epsilon \frac{\epsilon^{2}}{e^{ \beta \epsilon} - 1}
$$

Transforming the integration variable $x = \beta \epsilon$, gives

$$
N  = \frac{1}{2 (\hbar \omega)^{3}} (k T_{c})^{3} \int d x \frac{x^{2}}{e^{ x} - 1}
$$

It turns out the integral over $x$ converges and gives us some number. For $T< T_{c}$, we get

$$
N_{ex} = \frac{(k T)^{3}}{2 (\hbar \omega)^{3}} \int dx \frac{x^{2}}{e^{ x - \beta \mu} - 1} \approx \left( \frac{T}{T_{c}}\right)^{3} N
$$

Where as before we assumed $\mu \approx 0$ and evaluated the integral. Now, since $N = N_{0} + N_{ex}$, we can solve for $N_{0}/N$ and get

$$
\frac{N_{0}}{N} = 1 - \left( \frac{T}{T_{c}}\right)^{3}
$$

Which is exactly the theoretical result that is fitted to the experimental measurements in the paper clipped above! 



## Ideal Bose Gas in lower dimensions

Here we give a generic scaling argument to think about how the scaling of the density of states influences the existence of the critical temperature. Let us assume

$$
g(\epsilon) = A \epsilon^{\alpha - 1}
$$

Then the formula for the critical temperature for BEC is

$$
N = A \int d\epsilon \frac{\epsilon^{\alpha - 1}}{e^{ \beta \epsilon} - 1} = A (k T_{c})^{\alpha} \int_{0}^{\infty} dx \frac{x^{\alpha - 1}}{e^{ x} - 1}
$$

In general, this integral only converges for $\alpha > 1$. If $\alpha = 1$, there is a logarithmic divergence of the integral close to the origin. For $\alpha < 1$, the divergence at $x = 0$ is much worse. If the integral diverges at $\mu = 0$, this means that there will exist an intercept for some small $\mu < 0$. Therefore, there is no finite temperature phase transition in this case. 

What sorts of systems have $\alpha \le 1$? It turns out, ideal gas in 1D and 2D both satisfy this condition, which tells us that there can be no BEC in these lower dimensions. Let's show this in 2D. For the free particle, we can compute

$$
\mathcal{N}(\epsilon) = \int_{|{\bf p}|\le \sqrt{2 m \epsilon}} \frac{d^{2} {\bf x} d^{2} {\bf p}}{h^{2}} = \frac{V}{h^{2}} \pi p_{max}^{2} = \frac{V  2\pi m \epsilon}{h^{2}}
$$
And the density of states

$$
g(\epsilon) = \frac{d \mathcal{N}(\epsilon)}{d \epsilon} = \frac{2\pi m V}{h^{2}}
$$
Which shows that $\alpha = 1$. 



What is $\alpha$ for the 2D ideal gas in a harmonic potential?
