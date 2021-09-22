Here is a vague description that you may follow, pattern-matching off of an example: the osqp plugin.

# Create a subclass of Conic:
https://github.com/casadi/casadi/blob/3.5.5/casadi/interfaces/osqp/osqp_interface.cpp
https://github.com/casadi/casadi/blob/3.5.5/casadi/interfaces/osqp/osqp_interface.hpp


Substeps:

  * Define working memory (mutable, but persistent across multiple calls to the same QP solver):
    https://github.com/casadi/casadi/blob/3.5.5/casadi/interfaces/osqp/osqp_interface.hpp#L48
    Note: memory that is read-only after intialization is stored in class members.
  * Define how the working memory should be initialized:
    https://github.com/casadi/casadi/blob/3.5.5/casadi/interfaces/osqp/osqp_interface.cpp#L150-L198
    This step has access to A_ and H_ sparsity patterns (of the constraint matrix and quadratic part respectively)
  * Add options https://github.com/casadi/casadi/blob/3.5.5/casadi/interfaces/osqp/osqp_interface.cpp#L150-L198, and write a parser in https://github.com/casadi/casadi/blob/3.5.5/casadi/interfaces/osqp/osqp_interface.cpp#L150-L198
    Typically, we read options and store them into class members
  * Optionally allocate some scratch space (mutable, not persistent across multiple calls)
    https://github.com/casadi/casadi/blob/3.5.5/casadi/interfaces/osqp/osqp_interface.cpp#L146-L147
  * Implement the solve function https://github.com/casadi/casadi/blob/3.5.5/casadi/interfaces/osqp/osqp_interface.cpp#L205
    Here, you are given all needed numerical data by means of arg[CONIC_A], arg[CONIC_LBX], etc
    For a list of available data, see https://web.casadi.org/python-api/#qp 
  * Optionally, write a routine that serializes and deserializes all class members https://github.com/casadi/casadi/blob/3.5.5/casadi/interfaces/osqp/osqp_interface.cpp#L425-L484
  * Optionally, implement codegen facilities https://github.com/casadi/casadi/blob/3.5.5/casadi/interfaces/osqp/osqp_interface.cpp#L284-L409

# Write a CMakeLists:
https://github.com/casadi/casadi/blob/3.5.5/casadi/interfaces/osqp/CMakeLists.txt
The osqp example is a bit atypical in the sense that we ship the code and the code comes with its own CMakeList facilities (https://github.com/casadi/casadi/blob/3.5.5/external_packages/osqp/CMakeLists.txt)
More typical is perhaps https://github.com/casadi/casadi/blob/3.5.5/casadi/interfaces/cplex/CMakeLists.txt where we pick up an INCLUDE_DIR, LIBRARIES, and DEFINITIONS from https://github.com/casadi/casadi/blob/3.5.5/cmake/FindCPLEX.cmake (triggered by https://github.com/casadi/casadi/blob/3.5.5/CMakeLists.txt#L668)

# Make an entry in the interfaces CMakeLists:
https://github.com/casadi/casadi/blob/3.5.5/casadi/interfaces/CMakeLists.txt#L97-L99

# Add a user flag in top level CMakeLists:
https://github.com/casadi/casadi/blob/3.5.5/CMakeLists.txt#L570-L571