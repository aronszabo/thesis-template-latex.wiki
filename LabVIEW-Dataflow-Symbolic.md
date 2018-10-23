# Serial execution of parallel programs


![](http://home.sch.bme.hu/~sa/img/szakdolgozat/lv_serialize1.png)

![](http://home.sch.bme.hu/~sa/img/szakdolgozat/lv_serialize2.png)

    INPUT: A
    OUTPUTS: D, F


    (B,C) = VI1(A)
    D = VI2(B)
    E = VI3(A)
    F = VI4(C,E)

When there are no global variables used (the data is only passed through wires), the parallel program can be converted to a sequence of execution. A G program cannot contain a wire cycle (except with feedback nodes), thus the nodes form a directed acyclic graph, which will have a topological ordering. 

When two or more topological ordering exist, it may be worth to choose the one that has forking statements later in the execution, to reduce execution time. 

# Examples

![](http://home.sch.bme.hu/~sa/img/szakdolgozat/lv_exp.png)

Take a look at this simple LabVIEW program, it raises the first number to the power of the second. Let us execute this program with the inputs as symbolic variables. 

This program converted to an algorithm using a controlflow paradigm:

    INPUTS: B, E
    OUTPUT: N

    W1 = 1
    SR1 = W1
    T1 = B
    I = 0
    WHILE I < E:
        W2 = T1
        W3 = SR1
        W4 = W2 * W3
        SR1 = W4
        I = I + 1
    W5 = SR1
    N = W5

As seen, during serialization, single wires can be seen as seperate variables (and later be simplified); programming structures are subdiagrams, which will be processed recursively (and at the upper level, as a single node).


**To be continued...**