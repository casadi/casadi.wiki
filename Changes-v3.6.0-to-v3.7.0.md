# Release notes

## Symbolic expressions
 * You can now put Function calls (e.g. bsplines/lookup tables, Callbacks) into SX graphs. Consequently, you can always perform `expand` on an MX graph (still it may not always be a good idea). You can force Functions to end up as SX call nodes with option `never_inline` true.

 * New functionality `extract_parametric`. The purpose of `extract_parametric` is ultimately to save on evaluation time of an expression, by extracting out the parts that are only solely dependent on parameters.
 Here is an example of CasADi Function with a contraction of a 100-by-100 input in its graph, dependent only on parameters:

```matlab

x = MX.sym('x');
p = MX.sym('p',100,100);
q = MX.sym('q');

expr = sin(x*sumsqr(p))*q;

f = Function('f',{x,p,q},{expr}) % f:(i0,i1[100x100],i2)->(o0) MXFunction
% Suppose we call this Function a lot of times with different values for x but equal values for p and q
% Recomputing sumsqr(p) every time would be a waste.

% Distill out the parts of the expression that only dependent on parameters p and q.
[expr_ret, symbols, parametric] = extract_parametric(expr, {p,q}, struct('extract_trivial', true));

% Construct now a hot function, called every time
f_compact = Function('f_compact',[{x} symbols],{expr_ret}) % f_compact:(i0,i1,i2)->(o0) MXFunction

% And a precompute that can be evaluated at initalization / outside a hot loop.
f_precompute = Function('f_precompute',{p,q},parametric)   % f_precompute:(i0[100x100],i1)->(o0,o1) MXFunction

% Numerical check
rng(1)

x_num = rand(1);
p_num = rand(100,100);
q_num = rand(1);

[e_0, e_1] = f_precompute(p_num,q_num);
f_compact(x_num,e_0,e_1) % -0.116384

f(x_num,p_num,q_num) % -0.116384
```
## AD
 * The ability to perform algorithmic differentiation on nlp solvers incurs some overhead and surprises for novice users, even when unused. The default settings of `calc_lam_p` and `no_nlp_grad` have now been made `false` and `true` respectively, eliminating that overhead.

## Code-generation
 * We now avoid copying over input arguments into a local workvector before acting upon them.
   This very relevant if you perform sublinear operations on large inputs (e.g. parametric lookup tables, https://github.com/casadi/casadi/issues/3962). Influenced by `GlobalOptions`'s `setCopyElisionMinSize`.
 * **Breaking** Dense sparsity patterns in the input/output scheme of generated functions are now compactly represented. You can use option `force_canonical` true to revert to old behaviour.
 * Added a 'memory pool' feature #3812

## Solvers/plugins
 * Important bugfixes to fatrop interface

## Function
 * * **breaking** Serialization: Functions that include an Integrator.

## Thread safety
 * CasADi used to be thread-safe for numerical evaluation. Now it is thread-safe for symbolic manipulation too.

## C++
 * The casadi cmake target now a namespace. The preferred way of configuring your cmake is:
```
find_package(casadi CONFIG REQUIRED)
 
add_executable(casadi_demo casadi_demo.cpp)
target_link_libraries(casadi_demo casadi::casadi)
```

## Python
 * CasADi-Python interfaces now releases the GIL. This is a preparation for eventually post python 3.13 GIL free releases.

## DaeBuilder / FMI interoperability

 * Compatible with Matlab Simulink generated ME FMIs.

## Building
 * cmake install now observes CMAKE_INSTALL_LIBDIR, etc..
 * There is now a RELOCATABLE option in cmake (default ON) that avoids spilling absolute paths into CasADi. #3896

## Distribution
 * To cater for C++ users, we started a vcpkg port for casadi. For now, just AD though, no plugins yet.

## Misc
 * Various bugfixes and patches listed in https://github.com/casadi/casadi/milestone/22
