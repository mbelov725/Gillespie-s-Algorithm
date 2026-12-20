# Problem 1

## Introduction
For the first problem, we will examine the following chemical reaction system:

$$ G \xrightarrow{\rho} G+P $$
$$ P \xrightarrow{d} \varnothing $$

This system models the production of a protein $P$ from a gene $G$ at rate $\rho$, and the degredation of the protein at rate $d$. The gene is a catalyst, so it does not affect the kinetics of the reaction, assuming that it is present in excess.

## Chemical Master Equation

$$ \frac{dP(n,t)}{dt} = \rho P(n-1,t) - \rho P(n, t) + dnP(n,t) + d(n+1)P(n+1,t) $$

## Rate Equation

$$ \frac{d \langle n \rangle }{dt} = \rho - d \langle n \rangle $$

