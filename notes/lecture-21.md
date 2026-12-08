---
title: "Lecture 21"
---

# Origin of the Grand Canonical Ensemble


We consider a system which can exchange particles with its environment. In this case, there are two conserved quantities

$$
U = E_{R} + E_{S}, \quad N = N_{R} + N_{s}
$$
For a particular configuration, we have


$$
\sum_{R} P(E_{R}, E_{s}, N_{R}, N_{S}) = \frac{\Omega(E_{R}, N_{S})}{\Omega_{0}} \propto \Omega(U - E_{s}, N - N_{s})
$$

take the log and expand

$$
k_{B}\ln \Omega(U - E_{s}, N - N_{s}) = k_{B}\ln (U, N) - E_{s}\partial_{U} S - N_{s} \partial_{N} S = - \frac{E_{s}}{T} + \frac{\mu}{T}N_{s}
$$

Putting this together, we have theprobability of a configuration depends on its energy and number, and is given by

$$
P \propto \exp \left( - \frac{1}{ k T} \left( E - \mu N\right)\right)
$$



### Introducing the Grand Partition Function

The energy of $N$ oscillators is


$$
E = \hbar \omega\left( \sum_{i = 1}^{N} q_{i} \right)
$$

We can express this equivalently as

$$
E = \sum_{q = 0}^{\infty}\varepsilon(q) n(q)
$$
Here, $\varepsilon(q) = \hbar \omega q$ is the energy of state $q$, and $n(q)$ is the number of particles that are in, or occupying, state labeled by $q$. 


The partition function for $N$ particles can thus be written in terms of the integer labels $q_{i}$:

$$
Z_{N} = \sum_{q_{1}, q_{2}, ..., q_{N}} e^{ - \beta E(q_{1}, ..., q_{N})}
$$
or in terms of the occupation number $n(q)$:


$$
Z_{N} = \sum_{n(0), n(1), n(2),...} e^{ - \beta \sum_{q = 0}^{\infty} \varepsilon(q)n(q)} 
 $$
 With the condition that $\sum_{q = 0}^{\infty} n(q) = N$. The grand partition function can be defined as a weighted sum of the canonical partition function:

$$
\mathcal{Z} = \sum_{N = 0}^{\infty} e^{ \beta \mu N}Z_{N}
$$

When we take the sum over $N$, we will use the constraint $\sum_{q} n(q) = N$ to write this as

$$
\mathcal{Z} = \sum_{n(q)} e^{ \beta \mu \sum_{q} n(q)- \beta \sum_{q}\varepsilon(q) n(q)} = \sum_{n(0), n(1), ...,}e^{ - \beta \left( \varepsilon(q) - \mu \right) n(q)}
 $$
The sum here is unrestricted. This is identical to the formula in the book for the grand partition function. 



### Bosons and Fermions

Let us revisit last lecture. I was thinking about $N$ oscillators, which are just quantized energy levels. One way to write it was in terms of the quantum number of each particle

$$
E = \sum_{i = 1}^{N} \hbar \omega q_{i}
$$
Defining $\varepsilon(q) = \hbar \omega q$, we can define the configuration in terms of occupation numbers

$$
E = \sum_{q = 0}^{\infty} \varepsilon(q) n(q)
$$

The **grand partition function** is then
$$
\mathcal{Z} = \sum_{N = 0}^{\infty} e^{ \beta \mu N}Z_{N} = \sum_{n(q)} e^{ \beta \mu \sum_{q} n(q) - \beta \sum_{q}\varepsilon(q) n(q)} = \sum_{n(0), n(1), ...,}e^{ - \beta \sum_{q}\left( \varepsilon(q) - \mu \right) n(q)}
$$

The configuration is now a particular pattern of occupations, i.e. state $q = 0$ has occupation number $n(0)$, and in general state $q$ has occupation $n(q)$. 


We now can think about bosons and fermions. For fermions, the only occupation numbers that are allowed are $n = 0, 1$. For bosons, $n$ can take any non-negative integer value. This allows us to actually take the sum over occupation numbers and evaluate the grand partition function for these two types of particules:

#### Fermions:

For fermions, we get

$$
\mathcal{Z}^{f} = ...\sum_{n(q) = 0}^{1}... \sum_{n(1) = 0}^{1} \sum_{n(0) = 0}^{1} \prod_{q} e^{ - \beta (\varepsilon(q) - \mu) n(q) } =  \prod_{q} \left( \sum_{n(q) = 0}^{1}  e^{ - \beta (\varepsilon(q) - \mu)n(q) } \right) = \prod_{q} \left( 1+ e^{ - \beta (\varepsilon(q) - \mu) } \right)
$$

#### Bosons:

$$
\mathcal{Z}^{b} = ...\sum_{n(q) = 0}^{\infty}... \sum_{n(1) = 0}^{\infty} \sum_{n(0) = 0}^{\infty} \prod_{q} e^{ - \beta (\varepsilon(q) - \mu) n(q) }  = \prod_{q} \left( \sum_{n(q) = 0}^{\infty} e^{ - \beta (\varepsilon(q) - \mu) n(q) } \right) = \prod_{q} \left(\frac{1}{1 - e^{ - \beta (\varepsilon(q) - \mu)}}\right)
$$



## Review of Thermodynamic identities

The grand partition function is related to the grand free energy


$$
\Phi = U - TS - \mu N, \quad d\Phi = - S dT - N d\mu - P dV
$$

But recall the Euler relation

$$
U = T S - P V + \mu N 
$$

So we have

$$
\Phi = - P V
$$

The grand potential is related to the partition function via

$$
\Phi = - \beta^{-1} \ln \mathcal{Z}
$$


### Back to Fermions


For fermions, 
$$
\mathcal{Z} = \prod_{q} \left( 1 + e^{ - \beta (\varepsilon(q) - \mu) }\right)
$$

The average number of particles comes from the identification of grand free energy $\Phi = - k T \ln \mathcal{Z}$, and

$$
\langle N \rangle = - \partial_{\mu} \Phi =  - \frac{1}{\beta} \partial_{\mu} \ln \mathcal{Z}
$$

But 

$$
\ln \mathcal{Z} = \sum_{q} \ln \left(1 + e^{ - \beta (\varepsilon(q) - \mu)}\right)
$$

So that

$$
\langle N \rangle = \sum_{q} \frac{e^{ - \beta (\varepsilon(q) - \mu)}}{1 + e^{ - \beta ( \varepsilon(q) - \mu)}}  = \sum_{q} n_{FD}(\varepsilon(q))
$$

where I have introduced

$$
n_{FD}(\varepsilon) = \frac{1}{e^{ \beta (\varepsilon - \mu)} + 1}
$$

What does this look like at very low temperature? It approaches a step function. This means that such a degenerate fermi gas, as this is called, will occupy energy levels up to the chemical potential. 

In the limit of zero temperature, the total expected number is

$$
\langle N \rangle = \sum_{q< q_{max}} 1
$$


### Average Energy

$$
\langle E \rangle = - \partial_{\beta} \ln \mathcal{Z} = \sum_{q} \epsilon(q) n_{FD}(q)
$$

At zero temperature, this is just

$$
\sum_{q < q_{max}} \epsilon(q)
$$

Both of these formulas have a term $q_{max}$. How do we find $q_{max}$? We can use some familiar arguments from classical statistical mechanics. The logic is as follows. For a fermi gas, the particles will fill every state below the chemical potential. In this case, the chemical potential determines the maximal energy occupied by the fermions. In the grand potential, the chemical potential is a parameter. However, we can flip the logic and say that we have a certain fixed number of electrons $N$, and we want to *find* the chemical potential which gives us this particular value for the expected $N$. This will be called the Fermi energy. 


We can do this as follows. We assume a free particle in a box. For free particles, the Fermi energy is a kinetic energy, and is related to the Fermi momentum: $E_{F} = p_{F}^{2}/2m$.  Since we ultimately want to consider electrons with half-integer spin, we also include a spin-degeneracy factor $g$. The total number of particles is then the total volume of phase space which has energy less than the Fermi energy, divided by the volume quantum $h^{3}$. 


$$
N =  g \int \frac{d^{3} {\bf x} d^{3} {\bf p}}{h^{3}} = g \frac{V}{h^{3}} 4 \pi \frac{p_{F}^{3}}{3}
$$
Solving for $p_{F}$:

$$
p_{F} = \left(\frac{3N}{4 \pi g V} \right)^{1/3} h
$$
From which we get the Fermi energy:

$$
E_{F} = \frac{p_{F}^{2}}{2m} = \frac{h^{2}}{2m} \left( \frac{3 N}{4\pi g V}\right)^{2/3}
$$

The average energy is then

$$
U = g V \int_{0}^{p_{F}} \frac{p^{2}}{2m} \, 4 \pi p^{2} dp = V \frac{2 \pi g}{m} \frac{p_{F}^{5}}{5} = \frac{3}{5} N E_{F}
$$


Finally, let's use (since $\mu = E_{F}$)

$$
PV  = k T \ln \mathcal{Z} = k T \sum_{q} \ln \left(1 + e^{ - \beta (\epsilon(q) - \mu)}\right) = k T \beta \sum_{q< q_{max}}(\epsilon(q) - \mu) = | U - \mu N| = \frac{2}{5} N E_{F}
$$

So at zero temperature, there is a finite kinetic energy, and a finite pressure!



### High Temperature - recovery of the ideal gas


In this limit $\beta \to 0$, and 

$$\ln \mathcal{Z} = \sum_{q} \ln \left(1 + e^{ - \beta (\varepsilon(q) - \mu)}\right) \approx \sum_{q}  e^{ - \beta (\varepsilon(q) - \mu)} = e^{\beta \mu} Z_{1}
$$
where I have defined the single particle *canonical* partition function

$$
Z_{1} = \sum_{q} e^{ - \beta \varepsilon(q)}
$$

Next, let's find the number of particles: 

$$
\langle N\rangle  =  \frac{\partial}{\partial \mu} \ln \mathcal{Z} =  e^{ \beta \mu } Z_{1}
$$

Let us now fix $\langle N \rangle \equiv N$, and calculate the chemical potential;

$$
\mu = -k T \ln \left(\frac{Z_{1}}{N}\right)
$$
Which is precisely Eq. 3.67 in Schroeder, if we used the single-particle partition function (derived in [Lecture 17](lecture-17.html))

$$
Z_{1}(T) =V \left( \frac{2 m \pi k T}{ h^{2}}\right)^{3/2}  = Z_{1}(1) T^{3/2}
$$

We can also compute the entropy, using the relation

$$
S = - \left( \frac{\partial \Phi}{\partial T}\right)_{V, \mu}
$$
Using

$$
\Phi = - k T \ln \mathcal{Z} = - k T e^{ \beta \mu} Z_{1}(T)  = - k T^{5/2} e^{\mu/kT} Z_{1}(1) 
$$
I get

$$
S = \frac{5}{2} T^{3/2} e^{ \mu/kT} k Z_{1}(1) - T^{1/2} \mu e^{ \mu /k T} Z_{1}(1) = \frac{5}{2} k e^{\mu/kT} Z_{1}(T) - \frac{1}{T} \mu e^{ \mu/kT} Z_{1}(T)
$$
Next, inserting the result for $\mu$, and using $N = \langle N\rangle = e^{\mu/kT} Z_{1}(T)$ ,
$$
S =\frac{5}{2} k N + N k \ln \left( Z_{1}(T)/N\right)
$$
Which you can verify is precisely the Sakur-Tetrode equation. 



We can find the equation of state by computing the pressure using the identity for the grand free energy $\Phi = - P V$, and the definition $\Phi = - k T \ln \mathcal{Z}$, 

$$
PV =  k T e^{\beta \mu} Z_{1} = k T \langle N \rangle
$$
Which is just the ideal gas law.
