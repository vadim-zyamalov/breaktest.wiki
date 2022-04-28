# Carrion-i-Silvestre and Sansó 2006 OBES

## Function `DOLS`

Procedure to compute the DOLS estimations

- Sintaxis:

  - {beta,residuals,bic,t_beta} = DOLS(y,x,model,klags,kleads,tb);

- Input:

  - y: (Tx1)-vector of endogenous time series
	- x: (Txk)-matrix of stochastic regressors
	- model:
	  - 0 no deterministic regressors
		- 1 for a An
		- 2 for a A
		- 3 for a B
		- 4 for a C
		- 5 for a D
		- 6 for a E
	- klags: scalar, number of lags
	- kleads: scalar, number of leads
	- tb: time of the break

- Output:

  - beta: (kx1)-vector of estimated parameters
	- t_beta: vector of individual significance statistics
	
(c) 2003 Josep Lluнs Carrion-i-Silvestre ** **  Last modification: February 27th, 2003 */

## Function `alrvr`

Procedure ALRVR to estimate the long-run variance as in Andrews (1991) and Kurozumi (2002).

## Function `determi`

Defines the deterministic components.

