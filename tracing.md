Tracing is the process of logging the flow of a program.

See also [[benchmarking]].

# Gcc approach

Add flags `-finstrument-functions -rdynamic`.
Link casadi lib/interfaces/external code with a library containing:
https://gist.github.com/jgillis/8b590364c3ec9ea88af5fe795d76c9e7

Could get this to run using CasADi C++ example, not through Python interface.




