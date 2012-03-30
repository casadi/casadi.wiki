This page lists some experiences that users might want to share about the usage of ipopt.

#######Step 0

when max_iter == 0,  it is not guaranteed that input(NLP_X_INIT) == output(NLP_X_OPT). Indeed if bounds on X or constraints are unmet, they will differ.