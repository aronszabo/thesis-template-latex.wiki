# Test Architectures in LabVIEW

## xUnit test pattern

A testing solution following the xUnit test patterns consists of test suites, test cases, setup and teardown parts, assertion methods. In LabVIEW a test suite usually tests only one functionality of the VI Under Test, and the test cases provide different inputs for the same test program. The setup and teardown parts are usually seperate VIs, for easy reusability. 

Symbolic execution can be used to provide inputs for test cases, creating as many test cases as necessary, and asserting outputs from execution with these inputs.

![](http://home.sch.bme.hu/~sa/img/szakdolgozat/lv_testsuite.png)

An example of a unit test in LabVIEW