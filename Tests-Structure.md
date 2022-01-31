Right now all tests are placed in this [file](https://github.com/polystat/py2eo/blob/master/src/test/scala/org/polystat/py2eo/Tests.scala). All testing process can be divided on such stages:
* processing input python code
* simplifying it with AST usage
* checking result code in system python interpreter 
* translating to the EO language
* translating from EO to the JAVA via maven plugin <---- link is required as I think
* getting output from the plugin with java running results
* integration with Polystat <---- need more info about this stage

Right now we have such test sets:
* if 
* assignment
* while
* def - return
* arithmetic operations
* cpython tests


Tests description...

 
