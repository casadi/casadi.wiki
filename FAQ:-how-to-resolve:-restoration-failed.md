Ipopt will use restoration phase when a step length (filter method) for the Newton method cannot be found. In such situation, neglecting the objective, a constraint violation minimization problem is solved.

Ipopt can report restoration failed due to several reasons.
* ill-conditioned NLP
* incorrect derivatives
* bad guess

