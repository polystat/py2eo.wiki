
Constructs are listed according to [the reference manual for python 3.8.1](https://docs.python.org/3.8/reference)


<table>
    <tr>
        <th>Construct </th>
        <th>Construction(s)/Test cases</th>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/expressions.html#arithmetic-conversions">6.1 arithmetic
                conversion</a></td>
        <td>
            <ol>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/arithmetic-conversion/conversion-1.yaml">int
                        + float</a></li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/arithmetic-conversion/conversion-2.yaml">int
                        - float</a></li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/arithmetic-conversion/conversion-3.yaml">int
                        *float</li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/arithmetic-conversion/conversion-4.yaml">int
                        / float</li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/arithmetic-conversion/conversion-5.yaml">int
                        * float - int</li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/arithmetic-conversion/conversion-16.yaml">int
                        + complex</li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/arithmetic-conversion/conversion-6.yaml">int
                        - complex</li>
                <li><a href="">int *complex</li>
                <li><a href="">int / complex</li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/arithmetic-conversion/conversion-20.yaml">int
                        ** complex</li>
                <li><a href="">float + complex</li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/arithmetic-conversion/conversion-11.yaml">float
                        * complex</li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/arithmetic-conversion/conversion-12.yaml">float
                        / complex</li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/arithmetic-conversion/conversion-8.yaml">float
                        - complex</li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/arithmetic-conversion/conversion-13.yaml">float
                        ** complex</li>
            </ol>
        </td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/expressions.html#displays-for-lists-sets-and-dictionaries">6.2.4
                displays</a></td>
        <td>checked by tests for 6.2.5-6.2.7</td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/expressions.html#list-displays">6.2.5 list display</a></td>
        <td><code>list_display ::=  "[" [starred_list | comprehension] "]"</code> <br>
        <code> <a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/displays/list-display.yaml">[some_action for i in some_range if condition]</a></code>
        </td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/expressions.html#set-displays">6.2.6 set display</a></td>
        <td><code>set_display ::= "{" (starred_list | comprehension) "}"</code> <br>
        <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/displays/set-display.yaml">{i: i *i for i in some_range}</a> </code><br>
        <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/set/set-2.yaml">{float, str, list}</a></code><br>
        <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/set/set-1.yaml">{int_var1, int_var2...int_varN}</a></code><br>
        <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/dictionary/dict-4.yaml"> {str_key: str_val, int_key: some_class_obj_val}</a></code>
        </td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/expressions.html#dictionary-displays">6.2.7 dictionary display</a></td>
        <td><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/dictionary/dict-1.yaml"><code>{key1_str: val1_str, key2_int: val2_list}</code></a><br>
        <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/dictionary/dict-2.yaml">{key:val}.get(key)</a></code> <br>
        <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/dictionary/dict-3.yaml">{key:val}.__class__ check</a></code>
        </td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/expressions.html#generator-expressions">6.2.8 generator expressions</a></td>
        <td><code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/generator-expression/gen-5.yaml">next((action for i in list_var))</a></code> <br>
        <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/generator-expression/gen-5.yaml">(action for i in list_var).__next__</a></code>
        </td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/expressions.html#yield-expressions">6.2.9 yield</a></td>
        <td>NOT SUPPORTED</td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/expressions.html#attribute-references">6.3.1 attribute reference</a></td>
        <td><code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/class/multiple-inheritance.yaml">class_obj_attribute_ref</a></code></td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/expressions.html#await-expression">6.4 await</a></td>
        <td>NOT SUPPORTED</td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/expressions.html#comparisons">6.10 complex comparison</a></td>
        <td><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/comparison/comparison-1.yaml"><code>var1 &#62;= var2  <br> var1 &#60;= var2  <br> var1 == var2  <br> var1 &#60; var2   <br> var1 &#62; var2  <br> var1 &#60; var2  <br> var1 != var2  <br> var1 &#62; var2 > var3</code></a></td>
    </tr>
    <tr>
        <td>6.5-6.9, 6.11 arithmetics</td>
        <td><code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/arithmetics/arithmetics-integer.yaml"> var1 ** var2 <br> var1 - var2 <br> var1 * var2 <br> var1 // var2 <br> var1 % var2 <br> var1 + var2 <br> var1 << var2 <br> var1 >> var2 <br>var1 & var2 &#124; var1 ^ var2 <br>int(str) + float <br>str(float) + float * str(int)</a></code></td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/expressions.html#conditional-expressions">6.13 Conditional expressions</a></td>
        <td>
            -
        </td>
    </tr>
    <tr>
        <td>
        <a href="https://docs.python.org/3.8/reference/expressions.html#lambda">6.14 lambdas</a></td>
        <td>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/lambda/lambda1.yaml">f = lambda x: some_X_action <br> f(5) == 50</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/lambda/lambda2.yaml">list_var2 = list(filter(lambda x: (condition) , list_var1))</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/lambda/lambda3.yaml">list_var2 = list(map(lambda x: action, list_var1))</a></code><br>  
        </td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/simple_stmts.html#expression-statements">7.1 Expression statements</a></td>
        <td>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/expression-statement/expression-statement-1.yaml">var:var_data_type=val if (cond) var = val_new1 else var = val_new2</a></code> <br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/expression-statement/expression-statement-2.yaml">var_1 = val <br> var_2 = val <br> var_3 = var_1 + var_2</a></code>
        </td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/simple_stmts.html#assignment-statements">7.2 Assign</a></td>
        <td>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/assignment-list/assigment-list-1.yaml"> var1 = var2 = var3 = val</a></code> <br>
            <a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/assign/assign-3.yaml"><code>var1 = val <br> var2 = val</code></a>
        </td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/simple_stmts.html#augmented-assignment-statements">7.2.1 Augmented</a></td>
        <td>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/assign/augmented.yaml">+=, -=, *=, //=, <<=, %=, &#124;=, &=,
>>=,**=, ^=</a></code><br>
        </td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/simple_stmts.html#annotated-assignment-statements">7.2.2 Annotated</a></td>
        <td>
        <code><a href = "https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/annotated-assignment/annotated-3.yaml">annotated list items</a></code><br>
        <code><a href = "https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/annotated-assignment/annotated-1.yaml">annotated class field</a></code><br>
        <code><a href = "https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/annotated-assignment/annotated-2.yaml">annotated dictionary field</a></code><br>
        </td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/simple_stmts.html#the-assert-statement">7.3 Assert</a></td>
        <td>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/assert/assert-1.yaml">assert in def call with condition</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/assert/assert-2.yaml">assert in def call with list action</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/assert/assert-3.yaml">conditional assert</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/assert/assert-4.yaml">assert with message</a></code><br>
        </td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/simple_stmts.html#the-pass-statement">7.4 Pass</a></td>
        <td>NOT NEED TO TEST</td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/simple_stmts.html#the-del-statement">7.5 del</a></td>
        <td>NOT SUPPORTED</td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/simple_stmts.html#the-return-statement">7.6 return</a></td>
        <td>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/return/return-1.yaml">return bool 1</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/return/return-3.yaml">return bool 2</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/return/return-2.yaml">return int</a></code><br>
        </td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/simple_stmts.html#the-yield-statement">7.7 yield</a></td>
        <td>NOT SUPPORTED</td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/simple_stmts.html#the-raise-statement">7.8 raise</a></td>
        <td>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/exceptions/exceptions-0.yaml">try-catch raise</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/exceptions/exceptions-1.yaml">try-catch raise_2</a></code><br>
        </td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/simple_stmts.html#the-break-statement">7.9 break</a> <br>
            <a href="https://docs.python.org/3.8/reference/simple_stmts.html#the-continue-statement"> 7.10 continue</a></td>
        <td>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/while/break-continue.yaml">break-continue with while loop</a></code><br>
        </td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/simple_stmts.html#the-import-statement">7.11 import</a></td>
        <td>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/import/import-1.yaml">import own python module </a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/import/import-2.yaml">import math python module </a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/import/import-3.yaml">from math import pi</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/import/import-4.yaml">from math import *</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/import/import-5.yaml">import math python module and check its name</a></code><br>
        </td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/simple_stmts.html#the-global-statement">7.12 global</a></td>
        <td>NOT SUPPORTED</td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/simple_stmts.html#the-nonlocal-statement">7.13 nonlocal</a></td>
        <td><code>nonlocal_stmt ::= "nonlocal" identifier ("," identifier)*</code><br>
        <a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/nonlocal/nonlocal.yaml">nonlocal</a>
        </td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3/reference/compound_stmts.html#the-if-statement">8.1 if</a></td>
        <td><code>if some_condition: ... else: ...</code><br>
         <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/if/if-3.yaml">if (var_1 != var_2)</a></code><br>
         <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/if/if-10.yaml">if condition else action</a></code><br>
         <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/if/if-6.yaml">if (condition): action else: action</a></code><br>
        </td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3/reference/compound_stmts.html#the-while-statement">8.2 while</a></td>
        <td>
        <code>while test_expression: Body of while</code>
        <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/while/break-continue.yaml">break-continue</a></code><br>
        <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/while/trivial-with-break.yaml">trivial-with-break</a></code><br>
        <a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/while/trivial.yaml"><code>trivial</code></a><br>
        </td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3/reference/compound_stmts.html#the-for-statement">8.3 for</a></td>
        <td>
        <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/exceptions/exceptions-1.yaml"> for i in range: sum += i</a></code><br>
        </td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3/reference/compound_stmts.html#the-try-statement">8.4 try</a></td>
        <td>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/exceptions/exceptions-1.yaml"> some_statement except ExceptionType: handling_exception except: general_exception</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/exceptions/exceptions-0.yaml">try: some_statement raise: handle</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/exceptions/exceptions-else-2.yaml">try: some_statement except: handle -> else: handle_else</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/exceptions/exceptions-finally-3.yaml">exceptions-finally</a></code><br>
        </td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3/reference/compound_stmts.html#the-with-statement">8.5 with</a></td>
        <td>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/with/with-1.yaml">with some class as </a></code><br>
        </td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/compound_stmts.html#function-definitions">8.6 function def</a></td>
        <td>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/function-def/def-3.yaml">simple decorator</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/function-def/def-4.yaml">one function call from another</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/function-def/def-5.yaml">def in def</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/function-def/def-1.yaml">def in def</a></code><br>
        </td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/compound_stmts.html#class-definitions">8.7 class def</a></td>
        <td>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/class/inheritance-test.yaml">inheritance-test</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/class/multiple-inheritance.yaml">multiple-inheritance</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/class/simplest-class.yaml">simple-class</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/class/simplest-derived-class.yaml">simplest-derived-class</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/class/virtual-method-call.yaml">virtual-method-call</a></code><br>
        </td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/compound_stmts.html#coroutines">8.8 coroutines</a></td>
        <td>NOT SUPPORTED</td>
    </tr>
    <tr>
        <td>standard library</td>
        <td><code> set = {int, int} <br> {int, str, (float,str)} <br>  set([int1, int2, int3]) <br>
             set_var.add(variable)<br>  set_var.update(variable)<br>
             set_var.discard(variable) <br>  set_var.remove(variable) <br>  set_var1</code></td>
    </tr>

</table>


| Construct | Test(s) | Construction(s)/Test cases
| -- | -- | -- |
| [6.1 arithmetic conversion](https://docs.python.org/3.8/reference/expressions.html#arithmetic-conversions) | not yet tested | int + float </br> int - float </br> int * float </br> int / float </br> int * float - int</br> int + complex </br> int - complex </br> int * complex </br> int / complex </br> int ** complex </br> float + complex </br> float - complex </br> float * complex </br> float / complex </br> complex**float |
| 6.2.1-6.2.3 | no need to test |
| [6.2.4 displays](https://docs.python.org/3.8/reference/expressions.html#displays-for-lists-sets-and-dictionaries) | checked by tests for 6.2.5-6.2.7 | 
| [6.2.5 list display](https://docs.python.org/3.8/reference/expressions.html#list-displays) | [test](https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/displays/list-display.yaml) |  list_display ::=  "[" [starred_list &#124; comprehension] "]" </br> `[var1,var2...varN]` </br> `list(str_var)` </br> `[i * i for i in range(some_val)]` </br> `[i for i in sentence if i in str_val]` </br> `[[i for i in range(some_int)] for _ in range(some_int)]`|
| [6.2.6 set display](https://docs.python.org/3.8/reference/expressions.html#set-displays) | [test](https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/displays/set-display.yaml) | set_display ::=  "{" (starred_list &#124; comprehension) "}"  </br> `[i for i in list if i not in set ]` </br> `{i for i in some_big_str if i in some_substring}`  </br> `{i: i * i for i in some_range}`|
| [6.2.7 dictionary display](https://docs.python.org/3.8/reference/expressions.html#dictionary-displays) | [test](https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/displays/dict-display.yaml) | dict_display       ::=  "{" [key_datum_list  &#124; dict_comprehension] "}" </br>  `{ _key : _value(_key) for _key in _container }` </br>  `{item: [0 for _ in range(some_int)] for item in items}`|
| [6.2.8 generator expressions](https://docs.python.org/3.8/reference/expressions.html#generator-expressions) | [test](https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/displays/list-generator-display.yaml) | generator_expression ::=  "(" expression comp_for ")" |
| [6.2.9 yield](https://docs.python.org/3.8/reference/expressions.html#yield-expressions) | NOT SUPPORTED | yield  | 
| [6.3.1 attribute reference](https://docs.python.org/3.8/reference/expressions.html#attribute-references) | [test](https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/class/multiple-inheritance.yaml) | class SomeName: variable = value  SomeName.value|
| [6.4 await](https://docs.python.org/3.8/reference/expressions.html#await-expression) | NOT SUPPORTED | `import asyncio async def testDef(): await asyncio.sleep(some_val)` |
| [6.10 complex comparison](https://docs.python.org/3.8/reference/expressions.html#comparisons) | [test](https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/comparison/comparison-1.yaml) |  `var1 >= var2`  </br> `var1 <= var2`  </br> `var1 == var2`   </br> `var1 < var2`  </br> `var1 > var2`  </br> `var1 < var2`  </br> `var1 != var2` </br>  `var1 < var2 > var3 ` |
| 6.5-6.9, 6.11 arithmetics | [test](https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/arithmetics/arithmetics-integer.yaml) | `var1 ** var2`</br> `var1 - var2`</br> `var1 * var2`</br> `var1 // var2 ` </br> `var1 % var2`</br> `var1 + var2`</br> `var1 << var2`</br> `var1 >> var2`</br> `var1 & var2`</br> `&#124;`</br> `var1 ^ var2` </br> `int(str) + float`</br> `str(float) + float * str(int)` |
| [6.14 lambdas](https://docs.python.org/3.8/reference/expressions.html#lambda) | [test](https://docs.python.org/3.8/reference/expressions.html#lambda) | lambda -> `lambda var1</br> var2</br> var3 : var1 + var2 + var3`</br> `lambda var1</br> var2 : var1 * var2`</br> `lambda var1 : var1 + 10`</br> `list(map(lambda var1: var1 * some_value , some_list))` </br> `(lambda x, y, z: x + y + z)(1, 2, 3)` </br> `list(map(trace(lambda x: x*2), range(3)))`</br> [lambda def return](https://realpython.com/python-lambda/)| 
| [7.1 Expression statements](https://docs.python.org/3.8/reference/simple_stmts.html#expression-statements) |  not yet tested | expression_stmt ::=  starred_expression |
| [7.2 Assign](https://docs.python.org/3.8/reference/simple_stmts.html#assignment-statements) | [target list](https://github.com/polystat/py2eo/tree/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/assignment-list), [other features](https://github.com/polystat/py2eo/tree/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/assign)  | `a = value`, `a = b = c = value`, `a += value`, `a -= value`
| [7.2.1 Augmented](https://docs.python.org/3.8/reference/simple_stmts.html#augmented-assignment-statements) | [test](https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/assign/augmented.yaml) | <code> +=, -=. *=, //=, <<=, %=, |=, &=, >>=, **=, ^= </code>|
| [7.2.2 Annotated](https://docs.python.org/3.8/reference/simple_stmts.html#annotated-assignment-statements) | not yet tested | annotated_assignment_stmt ::=  augtarget ":" expression ["=" (starred_expression &#124; yield_expression)] `def somDef(var: var_data_type) -> return_data_type: return some_value`, `var1:var_data_type = value`, `def defName(): var1:float=int_val var2 = float_val return var1.class == var2.class`|
| [7.3 Assert](https://docs.python.org/3.8/reference/simple_stmts.html#the-assert-statement) | not yet tested | assert => `assert_stmt ::=  "assert" expression ["," expression]`, assert (some_condition)|
| [7.4 Pass](https://docs.python.org/3.8/reference/simple_stmts.html#the-pass-statement) | no need to test | `def function(args): pass` </br> `for val in sequence: pass` </br> `class Example: pass` |
| [7.5 del](https://docs.python.org/3.8/reference/simple_stmts.html#the-del-statement) | NOT SUPPORTED | `del_stmt ::=  "del" target_list` |
| [7.6 return](https://docs.python.org/3.8/reference/simple_stmts.html#the-return-statement) | not yet tested | return of basic data types --> `return int`</br> `return bool_var`</br> `return conditional_operator`</br> `return string`</br> `return int * some_another_int`</br> `return string+some_other_string`</br> `return [num for num in numbers_array if not num % 2]`</br> `return lambda` </br> `return var1, var2`</br> `def someDef(): return 42 print(some_str)`</br> `def someDef(): return raise Exception(error_str)` |
| [7.7 yield](https://docs.python.org/3.8/reference/simple_stmts.html#the-yield-statement) | NOT SUPPORTED | `yield_stmt ::=  yield_expression`</br> `def some_def(): yield val1 yield val2 yield val3`  </br>` for value in some_def():  print(value)`</br> `def nextSquare(): i = 1 while True: yield i*i                i += 1  for num in nextSquare(): if num > 100: break  print(num)` |
| [7.8 raise](https://docs.python.org/3.8/reference/simple_stmts.html#the-raise-statement) | [exception tests](https://github.com/polystat/py2eo/tree/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/exceptions) | raise, except `raise Exception(some_string_message)`, `raise TypeError(some_string_message)` |
| [7.9 break](https://docs.python.org/3.8/reference/simple_stmts.html#the-break-statement), [7.10 continue](https://docs.python.org/3.8/reference/simple_stmts.html#the-continue-statement) | [test](https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/while/break-continue.yaml) | break, continue `for loop with conditional break`, `while loop with conditional brea or continue`|
| [7.11 import](https://docs.python.org/3.8/reference/simple_stmts.html#the-import-statement) | not yet tested | `import, from, as` --> `def defName():return 42 --> import defName_holder defName_holder.defName`|
| [7.12 global](https://docs.python.org/3.8/reference/simple_stmts.html#the-global-statement) | NOT SUPPORTED | `global_stmt ::=  "global" identifier ("," identifier)*` use sample `x = "global" def foo(): x = x * 2 print(x) foo()`|
| [7.13 nonlocal](https://docs.python.org/3.8/reference/simple_stmts.html#the-nonlocal-statement) | [test](https://docs.python.org/3.8/reference/simple_stmts.html#the-nonlocal-statement) | `nonlocal_stmt ::=  "nonlocal" identifier ("," identifier)*` |
| [8.1 if](https://docs.python.org/3/reference/compound_stmts.html#the-if-statement) | [tests](https://github.com/polystat/py2eo/tree/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/if) | `if some_condition: ... else: ...`, `if test expression: Body of if elif test expression: Body of elif else:  Body of else` |
| [8.2 while](https://docs.python.org/3/reference/compound_stmts.html#the-while-statement) | [tests](https://github.com/polystat/py2eo/tree/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/while) | `while test_expression: Body of while`, `while condition: condition_change else: some_action` |
| [8.3 for](https://docs.python.org/3/reference/compound_stmts.html#the-for-statement) | [tests](https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/for/for_test1.yaml) | `for i in range(1, 5): sum += i` |
| [8.4 try](https://docs.python.org/3/reference/compound_stmts.html#the-try-statement) | [tests](https://github.com/polystat/py2eo/tree/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/exceptions) | `try: some_statement except ExceptionType: handling_exception`, `try: some_statement except ExceptionType1: handle_exception except ExceptionType2: handle_exception finally: final_statement` |
| [8.5 with](https://docs.python.org/3/reference/compound_stmts.html#the-with-statement) | [tests](https://github.com/polystat/py2eo/tree/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/with) | `with_stmt ::=  "with" ( "(" with_stmt_contents ","? ")" &#124; with_stmt_contents ) ":" suite`, `with expression as target_var: do_something(target_var)`, `with A() as a, B() as b: pass` | 
| [8.6 function def](https://docs.python.org/3.8/reference/compound_stmts.html#function-definitions) | partially used in every test. Decorators, annotations, named, default parameters are not yet tested | named/default params, decorator `def function_name(parameters): statement(s)`, `def function_name(some_param): return some value`, `def defName(var1, var2 = value): return some_var1, some_var2`, `def defName(*vars): return vars[0], vars[1], vars[2]`, `def greet(**person): print('Hello ', person['firstname'],  person['lastname'])` | 
| [8.7 class def](https://docs.python.org/3.8/reference/compound_stmts.html#class-definitions) | [tests](https://github.com/polystat/py2eo/tree/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/class) | class, basic inheritance `class SomeName(): "This is a class" def defName():return 42 --> SomeName.defName, SomeName.__doc__`, `class SomeName(): def __init__(self, some_var=some_val): def defName(self):print(self.some_var) --> class_var = SomeName(some_val) class_var.defName`|
| [8.8 coroutines](https://docs.python.org/3.8/reference/compound_stmts.html#coroutines) | NOT SUPPORTED | `async_funcdef ::=  [decorators] "async" "def" funcname "(" [parameter_list] ")" ["->" expression] ":" suite` |
| standard library | IN PROCESS | set = {int, int}, {int, str, (float,str)}, set([int1, int2, int3]), set_var.add(variable), set_var.update(variable), set_var.discard(variable), set_var.remove(variable), set_var1 | set_var2, set_var1.union(set_var2), set_var1 & set_var2, set_var1.intersection(set_var2), set_var1 - set_var2, set_var1.difference(set_var2), set_var1 ^ set_var2, set_var1.symmetric_difference(set_var2), 'var1' in set_var1, [some_other_samples](https://www.programiz.com/python-programming/set) |



Right now all tests are placed in this [folder](https://github.com/polystat/py2eo/tree/master/src/test/resources/org/polystat/py2eo). All testing process can be divided on such stages:
* processing input python code
* simplifying it with AST usage
* checking result code in system python interpreter 
* translating to the EO language

Then all tests except CPython and DJango will move through these stages:

* translating from EO to the JAVA via maven plugin <---- link is required as I think
* getting output from the plugin with java running results
* integration with Polystat <---- need more info about this stage

Right now we have such test sets:
* if - else
* assignment
* while
* def - return
* django tests
* [cpython tests](https://github.com/python/cpython) (189100 non-blank lines)
* [django tests](https://github.com/django/django)
* assigning link to the object
* loop with assigning together with break
* inheritance


Tests description:
1. if tests - support handling simple constructions of conditional operator `if/else`. A testing `def` return result of condition operator variable changing.
2. assignment tests - support assigning value to variable. A testing `def` return `True/False`.
3. while tests - support usage of while usage operator with test variable value asigning. A testing `def` return `True/False`.
4. def tests - support testing of def with return availability. A testing `def` return `True/False`.
5. cpython tests - support cloning remote repository from `/cpython.git`. The main problem of original cpython test is that in some tests exceptions can throw message which will be compared with constant string. In case of non equal message the test will fail. Also sometimes the error message can contain part of documentation, which thrown an exception, and in such case origin code line can not be parsed by our parser. That is why in this directory we have tests set which were fixed for better exception messages checking for preventing failures. 
6. django code parsing