While developing test cases aw well as Py2EO transpiler itself we faced the problem of validating:

1. The correctness of test execution.
1. The Correctness of transpilation of specific Python language statements.

The Py2EO test case processing can be described as follows:

1. Using the antlr parser, from the Python source code, we get the (Python) AST tree.
1. Performing simplifying passes from (Python) AST tree to (Python) AST tree.
1. Generating EO source code from simplified (Python) AST tree.
1. Using the translator from EO to Java, we get the source code in java
1. Compiling Java source code to Java byte code
1. Execute Java byte code on JVM

Due to the facts that:

1. Not all tests (even fairly simple ones) go through all these stages successfully, and it is not known whether and how successfully they will be able to do this in the future.
1. With the help of our test cases, it is difficult to answer the question what constructs of the input language does our translator support, and in what degree.
1. Quickly localize transpilation pass problem/error in the aspect of a particular input language statement.

We came to the problem of constructing a mechanism for validating the correctness of an traspilation pass. Since we noticed the fact that quite similar test cases were often performed in completely different ways, we decided to try the source code mutation approach.

Having considered the possible options and test process artifacts to build a checking mechanism on, we were able to highlight the following:
Input language specification:

1. Formal grammar as a list of statements
1. Formal grammar specified in an other formal way
1. Specification written in natural language

Types of test cases:

1. Trivial statement(or keyword)-specific synthetic tests (easy to write by hand, easy to generate from formal grammar)
1. Test packages supplied by the input language developers (such as CPython for Python)
1. Live (popular) projects from github, selected "randomly", considered both in a complex and per file (one file - one test) manner.

Types of mutations:

1. Self-written mutations of various types (Injurious/non-injurious, ...), many of which we have tried for Py2EO checker
1. Generation of mutations that perform the correct (by syntax) replacement of an arbitrary (specific) statement with an another arbitrary (specific) statement

Stages of test case without applying mutation processing for abstract transpiler:

1. Source code in original language
1. Instrumented source code  (in a trivial case, the same as the original, the option is to insert prints)
1. AST tree
1. Text in output language
1. Execution result

Stages of test case AFTER applying mutation processing for abstract transpiler:

1. Source code in original language
1. Instrumented source code  (in a trivial case, the same as the original, the option is to insert prints)
1. AST tree
1. Text in output language
1. Execution result

Comparison methods (original test case and mutated test case) to evaluate results ("sensitivity"):

1. Compare the depth of passing the processing stages
1. Compare tests states at one of the particular stage
1. Compare by the instrumentation markers

`here we need comparison table`

### Sensitivity

**Insensitivity == property of the translator, which manifests that when two different inputs generating same result.**

**Sensitivity == property of the translator, which manifests that there are no two different inputs generating same result.**

We get a lot of tests and a lot of mutations + a list of statements (from formal grammar) as input

* **Complete coverage of input language by multiple tests and mutations Initial tests + all tests obtained as a result of mutations (each mutation for each test once)**
* **Search for translation errors comparison in pairs before and after the mutation (there are suspicious constructs in the mutated one, but not in the original one)**

Evidence base level:

1. Particular experiment on Py2EO
1. Experiment for other python translators
1. Experiment for other translators of other languages
1. Formal proof