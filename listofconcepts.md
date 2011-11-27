## SX graphs and MX graphs 

 * In SX graphs, the leafs are scalar and support built-in scalar valued unary and binary operations
 * In MX graphs, the leafs are sparse matrices and support built-in or general user-defined multiple input, multiple output operations
 
## Shared Objects and Nodes 
 * Many of CasADi classes come in tandem:
 * A shared object is something that holds a pointer to a node. It may have many member functions, but only very few member variables. Therefore, it is very cheap to copy shared objects, so that passing by value is fast.
 * A node is something that holds the actual data and the actual operations that can be performed on this data.
  
