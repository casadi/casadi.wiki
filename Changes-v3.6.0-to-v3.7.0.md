# Release notes

## Symbolic expressions
 * A sum operation is now exposed to the user. In Python, it behaves exactly like `np.sum`. In Matlab, it follows the conventions of the builtin Matlab `sum`. **breaking** If you have been doing `from casadi import *`, you'll find that `sum` no longer refers to the builtin Python sum. You may use `import builtins;builtins.sum` to access that variant.
 * A bug was fixed related to `0^0` in MX.
   **breaking** The fix may impact you if you used `**(-1)` (Python) or `.^(-1)` (Matlab) (element-wise power) on sparse matrices, e.g. for scaling matrices.
```python
v = DM.rand(10,1)
print(diag(v)) # Sparse matrix with only diagonal entries

# Used to return a sparse matrix with diagonal entries inverted
# Now returns a dense matrix full of infs on the off-diagonals.
print(diag(v)**(-1))

# If you had this use case before, you can do the element-wise power on the vector progenitor:
print(diag(v**(-1)))

# Or use matrix-wise operations
print(inv(diag(v)))
print(mpower(diag(v),-1))
```
 * Several bugfixes related to arguments shaped (0-by-n) or (n-by-0). **breaking** Your code may be relying on broken implementations of `diagcat` and `jtimes`.

 * You can now put Function calls (e.g. bsplines/lookup tables, Callbacks) into SX graphs. Consequently, you can more often perform `expand` on an MX graph (still it may not always be a good idea). You can force Functions to end up as SX call nodes with option `never_inline` true.

 * You can now make call SX Functions with MX in an inlining fashion, y setting `always_inline` true.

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

 * New functionality `separate_linear`. The purpose is to separate out parts of an expression graph that are constant or linear.

## AD
 * The ability to perform algorithmic differentiation on nlp solvers incurs some overhead and surprises for novice users, even when unused. The default settings of `calc_lam_p` and `no_nlp_grad` have now been made `false` and `true` respectively, eliminating that overhead.

## Code-generation
 * We now avoid copying over input arguments into a local workvector before acting upon them.
   This very relevant if you perform sublinear operations on large inputs (e.g. parametric lookup tables, https://github.com/casadi/casadi/issues/3962). Influenced by `GlobalOptions`'s `setCopyElisionMinSize`.
 * **Breaking** Dense sparsity patterns in the input/output scheme of generated functions are now compactly represented. You can use option `force_canonical` true to revert to old behaviour.
 * Added a 'memory pool' feature #3812

## Solvers/plugins
 * Important bugfixes to fatrop interface
 * **breaking** Rootfinder was refactored internally to use a different naming convention. When you use the expression-oriented interface, no changes are needed. If you use the Function-based interface, you will need changes. For example, a code that read:
```python
rfp = ca.Function('rfp', [X_unknown, X[0], U], [g], ['V0', 'X0', 'U'], ['V'])
ca.rootfinder('ifcn', 'kinsol', rfp) # output (V0[6],X0[2],U)->(V[6])
```
Should be adapted to:
```python
# For the unknown, drop the trailing '0' from the label
# For the residual output, pick anything as long as there is no name collision
rfp = ca.Function('rfp', [X_unknown, X[0], U], [g], ['V', 'X0', 'U'], ['res'])
ca.rootfinder('ifcn', 'kinsol', rfp) # still outputs (V0[6],X0[2],U)->(V[6])
```


## Function
 * * **breaking** Serialization: Functions that include an Integrator, Rootfinder or FMU Function.

## Thread safety
 * CasADi used to be thread-safe for numerical evaluation. Now it is thread-safe for symbolic manipulation too.

## C++
 * **breaking** The casadi cmake target now has a namespace. The preferred way of configuring your cmake is:
```
find_package(casadi CONFIG REQUIRED)
 
add_executable(casadi_demo casadi_demo.cpp)
target_link_libraries(casadi_demo casadi::casadi)
```

## Python
 * CasADi-Python interfaces now releases the GIL. This is a preparation for eventually post python 3.13 GIL free releases.

## DaeBuilder / FMI interoperability
 * DaeBuilder can now accept the name of an fmu file and unzip it in a temporary folder.
 * The DaeBuilder class has had a major revision, both in terms of syntax and in functionality. With the new release, the syntax stays much closer to FMI/Modelica. If you are using or planning to use this class, we recommend you to read the updated section on DaeBuilder in the user guide.
 * FMU import now supports FMI 3.0 (in addition to FMI 2.0). The FMU export, as before, only supports FMI 3.0. In addition, additional derivative information is handled by the interface including adjoints (FMI 3 only) and forward directional derivatives (which were previously only used to construct sparse Jacobians).
 * The interface to formulate DaeBuilder symbolically has been updated with the goal of eventually supporting the proposed [Base Modelica standard](https://github.com/modelica/ModelicaSpecification/tree/MCP/0031/RationaleMCP/0031) in terms of functionality. We are currently not planning to distribute a Modelica parser with CasADi, but we are coordinating the Base Modelica effort with developers of the open-source [Rumoca](https://github.com/cognipilot/rumoca) tool. Rumoca includes a proof-of-concept implementation for converting Modelica into CasADi/DaeBuilder Python scripts.
 * The FMU export has been improved and the CasADi examples collection now contains two examples (vdp and bouncing ball, the latter with event support) where the generated FMUs can be simulated with FMPy.
 * DaeBuilder has been extended to support events defined via when-equations, for now only compatible with symbolic modeling (not using standard FMUs), including for FMU export. The event systems can be simulated and have sensitivities analytically calculated, as discussed below.
 * After numerous fixes to the interface, the FMU import has now been successfully used to import model exchange FMUs generated with multiple tools, including MATLAB/Simulink, OpenModelica, Dymola and Modelon Impact/OCT. For a list of FMI-compatible tools, see the [FMI website](https://fmi-standard.org/).

## Hybrid simulation and sensitivity analysis
The integrator class has been extended to support state events. This is a prototype implementation, currently only tested with Sundials/CVODES. First order analytic sensitivity calculations (but not yet other forms of sensitivity analysis) is possible for systems with events, including propagation of sensitivities through zero-crossing functions and events dynamics. The approach is compatible with when equations formulated in DaeBuilder (see above), but can also be used stand-alone. For details, see the [implementation paper](https://doi.org/10.3384/ecp20799).

## Building and distribution
 * CMake install now observes CMAKE_INSTALL_LIBDIR, etc..
 * There is now a RELOCATABLE option in CMake (default ON) that avoids spilling absolute paths into CasADi. #3896
 * To cater for C++ users, we started a vcpkg port for casadi. For now, just AD though, no plugins yet.
 * The CMake presets have been updated to allow for an easier source build on Windows or Linux, especially when using VS Code. Just select a preset in VS Code and use the CMake GUI in VS Code to select build options.

## Misc
 * Various bugfixes and patches listed in https://github.com/casadi/casadi/milestone/22
