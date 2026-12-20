# Problem 1

## Introduction
For the first problem, we will examine the following chemical reaction system:

$$ G \xrightarrow{\rho} G+P $$
$$ P \xrightarrow{d} \varnothing $$

This system models the production of a protein $P$ from a gene $G$ at rate $\rho$, and the degredation of the protein at rate $d$. The gene is a catalyst, so it does not affect the kinetics of the reaction, assuming that it is present in excess.

## Chemical Master Equation

$$ \frac{dP(n,t)}{dt} = \rho P(n-1,t) - \rho P(n, t) - dnP(n,t) + d(n+1)P(n+1,t) $$

## Rate Equation

$$ \frac{d \langle n \rangle }{dt} = \rho - d \langle n \rangle $$

## Moment Equation

We will multiply each term in the CME by $n$, and sum over all $n$ from $0$ to $\infty$.

$$\sum_{n=0}^{\infty} nP(n,t) = \frac{d \langle n \rangle }{dt}$$

$$\rho\sum_{n=0}^{\infty} nP(n-1,t) = \rho\langle n \rangle + \rho$$

$$\rho\sum_{n=0}^{\infty} nP(n,t) = \rho \langle n \rangle$$

$$d\sum_{n=0}^{\infty} n^2P(n,t) = d \langle n^2 \rangle$$

$$d\sum_{n=0}^{\infty} n(n+1)P(n+1,t) = d \langle n^2 \rangle - \langle n \rangle $$

By adding all the terms up, we get the following moment equation:

$$ \frac{d \langle n \rangle }{dt} = \rho - d \langle n \rangle $$

Note, this is the same as the rate equation. 

## Probability Generating Function

We will multiply each term in the CME by $z^n$, and sum over all $n$ from $0$ to $\infty$.

$$\sum_{n=0}^{\infty} z^nP(n,t) = \frac{\partial G}{\partial t}$$

$$\rho\sum_{n=0}^{\infty} z^nP(n-1,t) = \rho zG$$

$$\rho\sum_{n=0}^{\infty} z^nP(n,t) = \rho G$$

$$d\sum_{n=0}^{\infty} nz^nP(n,t) = dz \frac{\partial G}{\partial z}$$

$$d\sum_{n=0}^{\infty} (n+1)z^nP(n+1,t) = d \frac{\partial G}{\partial z} $$

By adding all the terms up, we get the following partial differential equation:

$$\frac{\partial G}{\partial t} = \rho(z-1)G + d(1-z)\frac{\partial G}{\partial z}$$

Using the method of characteristics, we can solve for $G(z,t)$, giving us the following equation:

$$G(z,t) = e^{\frac{\rho}{d}(z-1)(1-e^{-dt})}$$

## Notes
A detailed derivation of these equations can be found in [```supplemental```](../supplemental/problem%201%20detailed%20solution.pdf).