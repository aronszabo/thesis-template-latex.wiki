The symbolic execution software I want to implement should be able to do the following:
* Build a dataflow (dependence) graph in the memory from a LabVIEW VI
* Define a valid topological ordering of the graph, and variables from wires where needed, specify what the input and output variables are
* From that, build a representation of the VI in the memory, the symbolic execution can run on, substitute black box nodes
* Run the symbolic execution, collect a set of inputs and outputs using a constraint solver

Optional:
* Build unit tests using the collected test parameters