---
title: "Additional Problems with Solutions"
---

# Chapters 1 - 3

### Problem 1

The black trajectory on the $P$–$V$ plane below shows a quasi-static thermodynamic cycle taken by an ideal gas. The arrows indicating the direction of the cycle are not included.

![](images/Exam%201%20Physics%20421%20-%20Figure%201.png)

**(a)** Draw arrows on the diagram indicating the direction in which the cycle must be taken for the gas to do net positive work.

**Solution:** Arrows must be drawn so that they appear to traverse the cycle in a clockwise fashion. 

**(b)** Find the net work done by the gas.

**Solution:**
$$
W^{by\,\,gas} = \int_{V_{1}}^{V_{2}} \frac{N k T_{2}}{V} dV  -  \int_{V_{1}}^{V_{2}} \frac{N k T_{2}}{V} dV = N k \left( T_{2} - T_{1}\right) \ln \left( V_{2}/V_{1}\right)
$$


**(c)** Find the total amount of heat absorbed, $Q_{\mathrm{abs}}$, by the gas, and indicate the path or paths along which the gas absorbs this heat.

**Solution:**
- A) Isothermal expansion at $T_{2}$. $Q = W^{b. g} = N k T_{2} \ln \left( V_{2}/V_{1}\right) > 0$
- B) Constant Volume Cooling at $V_{2}$: $Q = \Delta U = \frac{f}{2} N k \left( T_{1} - T_{2}\right) < 0$
- C) Isothermal compression at $T_{1}$ : $Q = W^{b.g.} = - N k T_{1} \ln \left( V_{2}/V_{1}\right) <0$
- D) Constant volume heating at $V_{1}$: $Q = \Delta U = \frac{f}{2} N k \left( T_{2} - T_{1}\right) > 0$

So the heat flows into the gas along paths A and D, whereas it flows out of the gas along paths B and C. 

***
### Problem 2

A monatomic ideal gas expands to twice its initial volume through a quasi-static process in which the pressure is related to the volume by

$$
P = \alpha V^\alpha.
$$

What is the change in entropy of the gas during the process? You may assume that there are $N$ gas particles.



**Solution:** Using the thermodynamic identity

$$
dS = \frac{dU}{T} + \frac{P dV}{T} = \frac{f}{2} N k \frac{d T}{T} + \frac{ N k  dV}{V}
$$
$$
\Delta S  = \int dS = \frac{f}{2} N k \ln \left( T_{2}/T_{1}\right) + N k \ln \left( V_{2}/V_{1}\right)
$$
Next, using the ideal gas law

$$
\frac{T_{2}}{T_{1}} = \frac{P_{2} V_{2}}{P_{1} V_{1}} = \frac{V_{2}^{\alpha + 1}}{V_{1}^{\alpha+1}}
$$


$$
\Delta S = \frac{f}{2} N k (\alpha + 1) \ln \left( V_{2}/V_{1}\right) + N k \ln \left( V_{2}/V_{1}\right) = N k \ln (2) \left(  \frac{f}{2} (\alpha + 1) + 1\right)
$$


With $f = 3$. 


You could also use the Sackur-Tetrode Equation, noting that 

$$
S = N k \left( \ln V + \frac{3}{2} \ln U\right) + S_{0}(N) = N k \left( \ln V + \frac{3}{2} \ln T \right) + {\rm stuff}
$$

From which you see right away

$$
\Delta S = N k \ln \left( V_{2}/V_{1}\right) + \frac{3}{2} N k \ln \left( T_{2}/T_{1}\right)
$$

Plugging the results

***
### Problem 3

An ideal gas is expanded from its initial state to a final volume $V$ without exchanging heat with its environment; the process is adiabatic. Consider two scenarios:

1. The gas undergoes free expansion.
2. The gas expands quasi-statically and reversibly.

Will the final pressure be different in these two scenarios? If so, after which process will the pressure be higher? Explain your reasoning. The answer does not depend on the details of the gas, such as whether it is monatomic or diatomic.




**Solution:**

**Process 1:** During free expansion, $\Delta T = 0$, so that $P_{f} V_{f} = P_{i} V_{i}$. This means the ratio


$$\frac{P_{f}^{1}}{P_{i}} = \frac{V_{i}}{V}
$$



**Process 2:** If the process is quasistatic and adiabatic, all of the state variables change (except particle number), so we have instead $P_{f} V_{f}/T_{f} = P_{i} V_{i}/T_{i}$. Since $Q = 0$, $\Delta U = - W^{by\,\, gas}$. During expansion, the gas will do positive work, so $\Delta U \propto (T_{f} - T_{i}) < 0$, and this implies $T_{f}/T_{i} < 1$. Rearranging the relation above gives

$$
\frac{P_{f}^{2}}{P_{i}} = \frac{T_{f}}{T_{i}} \frac{V_{i}}{V_{f}} < \frac{V_{i}}{V_{f}} 
$$


I got the inequality because $T_{f}/T_{i} < 1$. But the RHS above is equal to the pressure during process 1, so we get

$$
\frac{P_{f}^{2}}{P_{i}} < \frac{P_{f}^{1}}{P_{i}}
$$
Since they start at the same pressure, $P_{f}^{2} < P_{f}^{1}$.  **Process 1, free expansion, has the higher final pressure.**


***
### Problem 4

A photon gas has the equation of state

$$
PV = \frac{1}{3}U
$$

and energy

$$
U = aVT^4.
$$

The entropy of the photon gas is given by

$$
S(V,T) = \gamma V^\alpha T^\beta.
$$

Find $\alpha$, $\beta$, and $\gamma$ using the thermodynamic identity and the fact that the chemical potential is zero.


**Solution:**

The thermodynamic identity states that

$$
T dS = dU + P dV
$$

We want to rewrite the RHS in terms of $V$ and $T$. Using $U = a V T^{4}$, and the equation of state:

$$
dU = a T^{4} dV + 4 a V T^{3} dT, \quad P dV = \frac{U}{3 V} dV = \frac{1}{3 } a  T^{4} dV
$$

Thus

$$
T dS = 4 a V T^{3} dT + \frac{4}{3} a T^{4} dV, \Rightarrow dS = 4 a V T^{2} dT + \frac{4}{3} a T^{3} dV = d \left( \frac{4 a}{3} V T^{3} \right)
$$

Or you can assume the form given in the problem, and compute

$$
dS = \gamma \alpha T^{\beta} V^{\alpha- 1} dV + \gamma \beta V^{\alpha} T^{\beta - 1} dT
$$

And match coefficients and exponents. The final answer will be

$$
\alpha = 1, \quad \beta = 3, \quad \gamma = \frac{4 a}{3}
$$


***
### Problem 5

Consider a single particle in contact with a reservoir containing a very large number of particles. Two systems are placed in thermal contact:

**System A:** A collection of $N$ two-state particles. Each particle can occupy a state with energy $\epsilon_i \in \{0,1\}$. The macrostate is specified by the total energy $U$, and its multiplicity is $\Omega_A(U,N)$:

$$
U = \sum_{i=1}^N \epsilon_i,
\qquad
\Omega_A(U,N) = \binom{N}{U}.
$$

**System B:** A single two-state particle with energies $U_B \in \{-m,+m\}$, where $m$ is an integer.

**(a)** Both systems are prepared in isolation and then brought into thermal contact. System A initially has energy $U_A^{\mathrm{init}}=U_0$, while System B is initially in its ground state with energy $U_B^{\mathrm{init}}=-m$. The composite system has two possible macrostates, corresponding to the two states of System B. Specify $(U_A,U_B)$ for each macrostate and write down its multiplicity. Give exact answers without approximations.


**Solution:**
Total energy is conserved $U = U_{0} - m$. The allowed macrostates are $(U_{0}, - m)$ and $(U_{0} - 2m, +m)$, with corresponding multiplicity $\Omega_{-} = \left( { N \atop U_{0}}\right)$ and $\Omega_{+} = \left( { N \atop U_{0} - 2m}\right)$, respectively.


**(b)** Show that, in the limit in which $U$ and $N$ are very large but $U/N \ll 1$, the logarithm of the multiplicity has the leading-order form

$$
\ln \Omega_A(U,N) \approx -U\ln\left(\frac{U}{N}\right).
$$
**Solution:** This is just a brute force application of the Stirling approximation. We assume $U$ and $N$ are very large. Since the final result appears to be order $N \ln N$, we need the stirling approximation up to linear order $\ln N! \approx N \ln N - N + O(\ln N)$, since the next term is only $\ln N$ which is small compared to $N \ln N$. Now do it:

$$
\ln \Omega_{A}(U, N) = \ln N! - \ln (N-U)! - \ln U!
$$
$$
\approx  N \ln N - N - \left[ (N-U) \ln (N-U) - (N - U)\right] - \left[ U \ln U - U \right] + O(\ln N)
$$
$$
 = N \ln N - (N - U) \ln (N - U) - U \ln U 
$$

Next, take $U/N <<1$, so that $$\ln (N- U) = \ln N (1 - U/N) = \ln N + \ln (1 - U/N) \approx \ln N - U/N$$

Plugging this in:

$$
\ln \Omega_{A}(U, N)  \approx  N \ln N - (N - U) \left( \ln N - \frac{U}{N}\right) - U \ln U \approx U \ln (N/U) + O(N)
$$



**(c)** The fundamental assumption of statistical mechanics states that all accessible microstates have equal probability. Therefore, the probability of each macrostate from Part (a) is proportional to its multiplicity. Using your answer from Part (a), the approximation from Part (b), and the assumption $m \ll U_0$, show that

$$
\frac{P_+}{P_-} = e^{\beta\Delta},
\qquad
\beta = \ln\left(\frac{U_0}{N}\right),
\qquad
\Delta = 2m,
$$

where the probabilities are labeled by the value of $U_B$. Which state of System B is more likely in this limit?

**Solution:**
We get
$$
\frac{P_{+}}{P_{-}} = \exp \left( - (U - 2m) \ln (U - 2m)/N + U \ln U/N\right)
$$
$$
 \approx \exp \left[ - (U - 2m) \left( \ln (U/N) - \frac{2m}{U}\right) + U \ln (U/N) \right]
 $$
 $$
 \approx \exp \left[ 2 m \ln (U/N) + O(m) \right]
$$


Since $U/N<<1$, $\beta = \ln (U/N)<0$, and $P_{+}/P_{-} <1$, so the ground state $- m$ is more likely.



**(d)** What is the expected value of the energy of System B? Express the result in terms of $U_0$, $N$, and $m$. Sketch it as a function of $U_0$, the initial energy of System A. Use

$$
\langle U_B\rangle
= \sum_{(U_A,U_B)} U_B P(U_A,U_B)
= -mP_- + mP_+.
$$
**Solution:**

Use here that probabilities are normalized

$$
P_{-} + P_{+} = 1 \Rightarrow P_{-} \left(1 + R \right) = 1, \quad R \equiv P_{+}/P_{-}
$$
Where $R$ was computed above. Then

$$
\langle U_{B}\rangle = m P_{-} \left( - 1 + R \right) = m \left( \frac{1}{1 + R}\right) \left( - 1 + R \right) = - m \frac{1 - R}{1 + R} \approx - m \left(1 - 2 R\right)
$$

In the last step, I used the fact that $R <<1$, which follows from $U_{0}/N <<1$. Finally, plugging in the explicit value of $R$ gives 

$$
\langle U_{B}\rangle \approx   - m   +  2 m \left( \frac{U_{0}}{N}\right)^{2m}
$$



**(e)** The preceding results are valid for $U_0/N \ll 1$. Now consider cases in which $U_0/N$ is not small, using the exact result from Part (a). For what value of $U_0$ is $\langle U_B\rangle$ exactly zero? Find $\langle U_B\rangle$ at $U_0=N$ in the limit of very large $N$.


**Solution:**

$\langle U_{B} \rangle = 0$ precisely when $\Omega_{+} = \Omega_{-}$. Using the exact formulas for these two multiplicities gives the condition:


$$
\frac{N!}{(N-U_{0})! U_{0}!} = \frac{N!}{(N-U_{0} + 2m)! (U_{0} - 2m)!}
$$

These will be equal under two conditions: $U_{0} = U_{0} - 2m$, which is impossible since $m >0$. The other condition is $U_{0} = N - U_{0} + 2m$, which gives $U_{0} = N/2 + m$. Note that $\Omega_{A}(U, N) = \frac{N!}{(N-U)! U!}$, treated as a function of $U$, is symmetric around $U = N/2$. So we can think about this geometrically also using the fact that

$$
\Omega_{A}\left( \frac{N}{2} + x, N\right) = \Omega_{A}\left( \frac{N}{2}- x, N\right) 
$$



Next, when $U = N$, $\Omega_{-} = 1$, and 

$$
\Omega_{+} = \frac{N!}{(N - 2m)! (2m)!} = \frac{N (N-1) (N - 2) .... (N - 2m + 1)}{(2m)!}  \approx \frac{N^{2m}}{(2m)!}
$$

This means 
$$
\frac{\Omega_{-}}{\Omega_{+}} \sim \frac{1}{N^{2m}} \to 0
$$

which implies 
$$
P_{-} \to 0, P_{+} \to 1
$$

so $\langle U_{B} \rangle \to +m$.
