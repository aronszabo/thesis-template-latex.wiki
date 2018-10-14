# VIs

From the symbolic execution point of view, VIs (Virtual Instruments) can be treated as the program, on which the symbolic execution is done. It has inputs, outputs, and most of the instructions are usually the native components of LabVIEW (so that their behaviour can be predicted). 

# Controls and indicators

![](http://www.ni.com/images/gettingstarted/neutral/lv_env_2.gif)

* Controls are going to be the inputs of our program. Their data type can be chosen as one of the basic types, clusters (similar to struct), or objects. In the case of symbolic execution, we are going to stick to the basic types. 
* Indicators are the outputs of the program.