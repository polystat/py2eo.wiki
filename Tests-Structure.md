
Constructs are listed according to [the reference manual for python 3.8.1](https://docs.python.org/3.8/reference)

<table>
    <tr>
        <th colspan="4">Construct </th>
        <th colspan="4">Construction(s)/Test cases</th>
        <th colspan="4">Passed</th>
    </tr>
    <tr>
        <td colspan="4"><a href="https://docs.python.org/3.8/reference/expressions.html#arithmetic-conversions">6.1
                arithmetic
                conversion</a></td>
        <td colspan="4">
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
        <td colspan="4"> 0 of 15 </td>
    </tr>
    <tr>
        <td colspan="4">
            <a href="https://docs.python.org/3.8/reference/expressions.html#displays-for-lists-sets-and-dictionaries">6.2.4
                displays</a>
        </td>
        <td colspan="4">checked by tests for 6.2.5-6.2.7</td>
        <td colspan="4"> - </td>
    </tr>
    <tr>
        <td colspan="4"><a href="https://docs.python.org/3.8/reference/expressions.html#list-displays">6.2.5 list
                display</a></td>
        <td colspan="4"><code>list_display ::=  "[" [starred_list | comprehension] "]"</code> <br>
            <code> <a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/displays/list-display.yaml">[some_action for i in some_range if condition]</a></code>
        </td>
        <td colspan="4"> 0 of 2</td>
    </tr>
    <tr>
        <td colspan="4"><a href="https://docs.python.org/3.8/reference/expressions.html#set-displays">6.2.6 set
                display</a></td>
        <td colspan="4"><code>set_display ::= "{" (starred_list | comprehension) "}"</code> <br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/displays/set-display.yaml">{i: i *i for i in some_range}</a> </code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/set/set-2.yaml">{float, str, list}</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/set/set-1.yaml">{int_var1, int_var2...int_varN}</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/dictionary/dict-4.yaml"> {str_key: str_val, int_key: some_class_obj_val}</a></code>
        </td>
        <td colspan="4"> 0 of 4</td>
    </tr>
    <tr>
        <td colspan="4"><a href="https://docs.python.org/3.8/reference/expressions.html#dictionary-displays">6.2.7
                dictionary display</a></td>
        <td colspan="4"><a
                href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/dictionary/dict-1.yaml"><code>{key1_str: val1_str, key2_int: val2_list}</code></a><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/dictionary/dict-2.yaml">{key:val}.get(key)</a></code>
            <br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/dictionary/dict-3.yaml">{key:val}.__class__ check</a></code>
        </td>
        <td colspan="4"> 0 of 3</td>
    </tr>
    <tr>
        <td colspan="4"><a href="https://docs.python.org/3.8/reference/expressions.html#generator-expressions">6.2.8
                generator expressions</a></td>
        <td colspan="4">
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/generator-expression/gen-5.yaml">next((action for i in list_var))</a></code>
            <br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/generator-expression/gen-5.yaml">(action for i in list_var).__next__</a></code>
        </td>
        <td colspan="4"> 0 of 2</td>
    </tr>
    <tr>
        <td colspan="4"><a href="https://docs.python.org/3.8/reference/expressions.html#yield-expressions">6.2.9
                yield</a></td>
        <td colspan="4">NOT SUPPORTED</td>
        <td colspan="4"> - </td>
    </tr>
    <tr>
        <td colspan="4"><a href="https://docs.python.org/3.8/reference/expressions.html#attribute-references">6.3.1
                attribute reference</a></td>
        <td colspan="4">
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/class/multiple-inheritance.yaml">class_obj_attribute_ref</a></code>
        </td>
        <td colspan="4"> 0 of 1 </td>
    </tr>
    <tr>
        <td colspan="4"><a href="https://docs.python.org/3.8/reference/expressions.html#await-expression">6.4 await</a>
        </td>
        <td colspan="4">NOT SUPPORTED</td>
        <td colspan="4"> - </td>
    </tr>
    <tr>
        <td colspan="4"><a href="https://docs.python.org/3.8/reference/expressions.html#comparisons">6.10 complex
                comparison</a></td>
        <td colspan="4"><a
                href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/comparison/comparison-1.yaml"><code>var1 &#62;= var2  <br> var1 &#60;= var2  <br> var1 == var2  <br> var1 &#60; var2   <br> var1 &#62; var2  <br> var1 &#60; var2  <br> var1 != var2  <br> var1 &#62; var2 > var3</code></a>
        </td>
        <td colspan="4"> 0 of 1</td>
    </tr>
    <tr>
        <td colspan="4">6.5-6.9, 6.11 arithmetics</td>
        <td colspan="4">
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/arithmetics/arithmetics-integer.yaml"> var1 ** var2 <br> var1 - var2 <br> var1 * var2 <br> var1 // var2 <br> var1 % var2 <br> var1 + var2 <br> var1 << var2 <br> var1 >> var2 <br>var1 & var2 &#124; var1 ^ var2 <br>int(str) + float <br>str(float) + float * str(int)</a></code>
        </td>
        <td colspan="4"> 0 of 1</td>
    </tr>
    <tr>
        <td colspan="4"><a href="https://docs.python.org/3.8/reference/expressions.html#conditional-expressions">6.13
                Conditional expressions</a></td>
        <td colspan="4">
            -
        </td>
        <td colspan="4">
            -
        </td>
    </tr>
    <tr>
        <td colspan="4">
            <a href="https://docs.python.org/3.8/reference/expressions.html#lambda">6.14 lambdas</a>
        </td>
        <td colspan="4">
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/lambda/lambda1.yaml">f = lambda x: some_X_action <br> f(5) == 50</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/lambda/lambda2.yaml">list_var2 = list(filter(lambda x: (condition) , list_var1))</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/lambda/lambda3.yaml">list_var2 = list(map(lambda x: action, list_var1))</a></code><br>
        </td>
        <td colspan="4"> 0 of 3</td>
    </tr>
    <tr>
        <td colspan="4"><a href="https://docs.python.org/3.8/reference/simple_stmts.html#expression-statements">7.1
                Expression statements</a></td>
        <td colspan="4">
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/expression-statement/expression-statement-1.yaml">var:var_data_type=val if (cond) var = val_new1 else var = val_new2</a></code>
            <br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/expression-statement/expression-statement-2.yaml">var_1 = val <br> var_2 = val <br> var_3 = var_1 + var_2</a></code>
        </td>
        <td colspan="4"> 0 of 2</td>
    </tr>
    <tr>
        <td colspan="4"><a href="https://docs.python.org/3.8/reference/simple_stmts.html#assignment-statements">7.2
                Assign</a></td>
        <td colspan="4">
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/assignment-list/assigment-list-1.yaml"> var1 = var2 = var3 = val</a></code>
            <br>
            <a
                href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/assign/assign-3.yaml"><code>var1 = val <br> var2 = val</code></a>
        </td>
        <td colspan="4"> 1 of 2</td>
    </tr>
    <tr>
        <td colspan="4"><a
                href="https://docs.python.org/3.8/reference/simple_stmts.html#augmented-assignment-statements">7.2.1
                Augmented</a></td>
        <td colspan="4">
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/assign/augmented.yaml">+=, -=, *=, //=, <<=, %=, &#124;=, &=,
>>=,**=, ^=</a></code><br>
        </td>
        <td colspan="4"> 0 of 0</td>
    </tr>
    <tr>
        <td colspan="4"><a
                href="https://docs.python.org/3.8/reference/simple_stmts.html#annotated-assignment-statements">7.2.2
                Annotated</a></td>
        <td colspan="4">
            <code><a href = "https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/annotated-assignment/annotated-3.yaml">annotated list items</a></code><br>
            <code><a href = "https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/annotated-assignment/annotated-1.yaml">annotated class field</a></code><br>
            <code><a href = "https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/annotated-assignment/annotated-2.yaml">annotated dictionary field</a></code><br>
        </td>
        <td colspan="4"> 0 of 3</td>
    </tr>
    <tr>
        <td colspan="4"><a href="https://docs.python.org/3.8/reference/simple_stmts.html#the-assert-statement">7.3
                Assert</a></td>
        <td colspan="4">
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/assert/assert-1.yaml">assert in def call with condition</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/assert/assert-2.yaml">assert in def call with list action</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/assert/assert-3.yaml">conditional assert</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/assert/assert-4.yaml">assert with message</a></code><br>
        </td>
        <td colspan="4"> 0 of 4</td>
    </tr>
    <tr>
        <td colspan="4"><a href="https://docs.python.org/3.8/reference/simple_stmts.html#the-pass-statement">7.4
                Pass</a></td>
        <td colspan="4">NOT NEED TO TEST</td>
        <td colspan="4"> -</td>
    </tr>
    <tr>
        <td colspan="4"><a href="https://docs.python.org/3.8/reference/simple_stmts.html#the-del-statement">7.5 del</a>
        </td>
        <td colspan="4">NOT SUPPORTED</td>
        <td colspan="4">-</td>
    </tr>
    <tr>
        <td colspan="4"><a href="https://docs.python.org/3.8/reference/simple_stmts.html#the-return-statement">7.6
                return</a></td>
        <td colspan="4">
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/return/return-1.yaml">return bool 1</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/return/return-3.yaml">return bool 2</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/return/return-2.yaml">return int</a></code><br>
        </td>
        <td colspan="4"> 1 of 3</td>
    </tr>
    <tr>
        <td colspan="4"><a href="https://docs.python.org/3.8/reference/simple_stmts.html#the-yield-statement">7.7
                yield</a></td>
        <td colspan="4">NOT SUPPORTED</td>
        <td colspan="4"> -</td>
    </tr>
    <tr>
        <td colspan="4"><a href="https://docs.python.org/3.8/reference/simple_stmts.html#the-raise-statement">7.8
                raise</a></td>
        <td colspan="4">
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/exceptions/exceptions-0.yaml">try-catch raise</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/exceptions/exceptions-1.yaml">try-catch raise_2</a></code><br>
        </td>
        <td colspan="4"> 2 of 2</td>
    </tr>
    <tr>
        <td colspan="4">
            <a href="https://docs.python.org/3.8/reference/simple_stmts.html#the-break-statement">7.9 break</a> <br>
        <td colspan="4">
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/while/break-continue.yaml">break-continue with while loop</a></code><br>
        </td>
        <td colspan="4"> 0 of 1</td>
    </tr>
    <tr>
        <td colspan="4">
            <a href="https://docs.python.org/3.8/reference/simple_stmts.html#the-continue-statement"> 7.10 continue</a>
        </td>
        <td colspan="4">
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/while/break-continue.yaml">break-continue with while loop</a></code><br>
        </td>
        <td colspan="4"> 0 of 1</td>
    </tr>
    <tr>
        <td colspan="4"><a href="https://docs.python.org/3.8/reference/simple_stmts.html#the-import-statement">7.11
                import</a></td>
        <td colspan="4">
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/import/import-1.yaml">import own python module </a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/import/import-2.yaml">import math python module </a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/import/import-3.yaml">from math import pi</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/import/import-4.yaml">from math import *</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/import/import-5.yaml">import math python module and check its name</a></code><br>
        </td>
        <td colspan="4"> 0 of 5</td>
    </tr>
    <tr>
        <td colspan="4"><a href="https://docs.python.org/3.8/reference/simple_stmts.html#the-global-statement">7.12
                global</a></td>
        <td colspan="4">NOT SUPPORTED</td>
        <td colspan="4"> - </td>
    </tr>
    <tr>
        <td colspan="4"><a href="https://docs.python.org/3.8/reference/simple_stmts.html#the-nonlocal-statement">7.13
                nonlocal</a></td>
        <td colspan="4"><code>nonlocal_stmt ::= "nonlocal" identifier ("," identifier)*</code><br>
            <a
                href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/nonlocal/nonlocal.yaml">nonlocal</a>
        </td>
        <td colspan="4"> 0 of 2</td>
    </tr>
    <tr>
        <td colspan="4"><a href="https://docs.python.org/3/reference/compound_stmts.html#the-if-statement">8.1 if</a>
        </td>
        <td colspan="4"><code>if some_condition: ... else: ...</code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/if/if-3.yaml">if (var_1 != var_2)</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/if/if-10.yaml">if condition else action</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/if/if-6.yaml">if (condition): action else: action</a></code><br>
        </td>
        <td colspan="4"> 10 of 10</td>
    </tr>
    <tr>
        <td colspan="4"><a href="https://docs.python.org/3/reference/compound_stmts.html#the-while-statement">8.2
                while</a></td>
        <td colspan="4">
            <code>while test_expression: Body of while</code>
            <ol>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/while/break-continue.yaml">break-continue</a>
                </li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/while/trivial-with-break.yaml">trivial-with-break</a>
                </li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/while/trivial.yaml">trivial</a>
                </li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/while/break-continue.yaml">break-continue
                        with while break loop 1</a></li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/break/while_break1.yaml">break-continue
                        with while break loop 2</a></li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/break/while_break2.yaml">break-continue
                        with while break loop 3</a></li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/break/while_break3.yaml">break-continue
                        with while break loop 4 </a></li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/break/nested_while_break1.yaml">nested
                        while break 1</a></li></code>
                <br>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/break/nested_while_break2.yaml">nested
                        while break 2</a></li></code>
                <br>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/while/break-continue.yaml">break-continue
                        with while continue loop 1</a></li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/continue/while_continue.yaml">break-continue
                        with while continue loop 2</a></li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/break/while_break_else.yaml">while_break_else</a>
                </li> <br>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/break/while_try_except_else.yaml">while_try_except_else</a>
                </li> <br>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/continue/while_try_except_finally.yaml">while_try_except_finally</a>
                </li><br>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/break/while_try_except_else.yaml">while_try_except_else</a>
                </li><br>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/break/while_try_break.yaml">while_try_break</a>
                </li><br>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/break/while_except.yaml">while_except</a>
                </li><br>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/break/while_try_except_else.yaml">while_try_except_else</a>
                </li><br>
            </ol>
        </td>
        <td colspan="4"> 5 of 7</td>
    </tr>
    <tr>
        <td colspan="4"><a href="https://docs.python.org/3/reference/compound_stmts.html#the-for-statement">8.3 for</a>
        </td>
        <td colspan="4">
            <ol>
                <li><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/for/for_test1.yaml">for
                        i in range: sum += i</a>
                </li>
                <li><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/break/nested_for_break1.yaml">nested_for_break_1</a>
                </li>
                <li><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/break/nested_for_break2.yaml">nested_for_break_2</a>
                </li>
                <li><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/break/nested_for_break3.yaml">nested_for_break_3</a>
                </li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/continue/for_break_continue_nested.yaml">nested_for_continue</a>
                </li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/break/for_try_break.yaml">for_try_break</a>
                </li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/continue/for_try_else_continue1.yaml">for_try_else_continue1</a>
                </li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/continue/for_try_else_continue2.yaml">for_try_else_continue2</a>
                </li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/break/for_try_break_else_finally.yaml">for_try_break_else_finally</a>
                </li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/continue/for_try_continue_else_finally.yaml">for_try_continue_else_finally</a>
                </li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/continue/for_try_continue_else_finally.yaml">for_try_continue_else_finally</a>
                </li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/break/for_try_break_else_finally.yaml">for_try_break_else_finally</a>
                </li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/break/for_try_else_break.yaml">for_try_else_break</a>
                </li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/break/for_break_else.yaml">for_break_else</a>
                </li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/continue/for_else_continue.yaml">for_else_continue</a>
                </li>
            </ol>
        </td>
        <td colspan="4"> 0 of 1</td>
    </tr>
    <tr>
        <td colspan="4"><a href="https://docs.python.org/3/reference/compound_stmts.html#the-try-statement">8.4 try</a>
        </td>
        <td colspan="4">
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/exceptions/exceptions-1.yaml"> some_statement except ExceptionType: handling_exception except: general_exception</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/exceptions/exceptions-0.yaml">try: some_statement raise: handle</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/exceptions/exceptions-else-2.yaml">try: some_statement except: handle -> else: handle_else</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/exceptions/exceptions-finally-3.yaml">exceptions-finally</a></code><br>
        </td>
        <td colspan="4"> 0 of 5</td>
    </tr>
    <tr>
        <td colspan="4"><a href="https://docs.python.org/3/reference/compound_stmts.html#the-with-statement">8.5
                with</a></td>
        <td colspan="4">
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/with/with-1.yaml">with some class as </a></code><br>
        </td>
        <td colspan="4"> 0 of 1</td>
    </tr>
    <tr>
        <td colspan="4"><a href="https://docs.python.org/3.8/reference/compound_stmts.html#function-definitions">8.6
                function def</a></td>
        <td colspan="4">
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/function-def/def-3.yaml">simple decorator</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/function-def/def-4.yaml">one function call from another</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/function-def/def-5.yaml">def in def</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/function-def/def-1.yaml">def in def</a></code><br>
        </td>
        <td colspan="4"> 2 of 4</td>
    </tr>
    <tr>
        <td colspan="4"><a href="https://docs.python.org/3.8/reference/compound_stmts.html#class-definitions">8.7 class
                def</a></td>
        <td colspan="4">
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/class/inheritance-test.yaml">inheritance-test</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/class/multiple-inheritance.yaml">multiple-inheritance</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/class/simplest-class.yaml">simple-class</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/class/simplest-derived-class.yaml">simplest-derived-class</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/class/virtual-method-call.yaml">virtual-method-call</a></code><br>
        </td>
        <td colspan="4"> 3 of 5</td>
    </tr>
    <tr>
        <td colspan="4"><a href="https://docs.python.org/3.8/reference/compound_stmts.html#coroutines">8.8
                coroutines</a></td>
        <td colspan="4">NOT SUPPORTED</td>
        <td colspan="4"> - </td>
    </tr>
    <tr>
        <td colspan="4">standard library</td>
        <td colspan="4"><code> set = {int, int} <br> {int, str, (float,str)} <br>  set([int1, int2, int3]) <br>
             set_var.add(variable)<br>  set_var.update(variable)<br>
             set_var.discard(variable) <br>  set_var.remove(variable) <br>  set_var1</code>
        </td>
        <td colspan="4"> - </td>
    </tr>
    <tr>
        <td colspan="4">Broken Code Transpiler Check</td>
        <td colspan="4">
            <ol>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/dummy_tests/broken_python.yaml">broken
                        python syntax</a>
                </li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/dummy_tests/cPlusPlus.yaml">C++</a>
                </li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/dummy_tests/javaCode.yaml">Java</a>
                </li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/dummy_tests/javaScript.yaml">javaScript</a>
                </li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/dummy_tests/modern_python.yaml">Python
                        3.10</a>
                </li>
            </ol>
        <td colspan="4"> 4 of 4 </td>
    </tr>
    <tr>
        <td colspan="4" rowspan="14"></td>
        <td></td>
        <td>Break</td>
        <td>Continue</td>
        <td colspan="4" rowspan="14"></td>
    </tr>
    <tr>
        <td>While</td>
        <td>
            <a
                href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/break/while_break1.yaml">test</a>
            <a
                href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/break/while_break2.yaml">test</a>
            <a
                href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/break/while_break3.yaml">test</a>
        </td>
        <td>
            <a
                href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/continue/while_continue.yaml">test</a>
        </td>
    </tr>
    <tr>
        <td>For</td>
        <td><a
                href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/break/for_break.yaml">test</a>
        </td>
        <td>
            <a
                href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/continue/for_break_continue_nested.yaml">test</a>
        </td>
    </tr>
    <tr>
        <td>Nested For</td>
        <td>
            <a
                href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/break/nested_for_break1.yaml">test</a>
            <a
                href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/break/nested_for_break2.yaml">test</a>
            <a
                href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/break/nested_for_break3.yaml">test</a>
        </td>
        <td>
            <a
                href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/continue/for_break_continue_nested.yaml">test</a>
        </td>
    </tr>
    <tr>
        <td>Nested While</td>
        <td>
            <a
                href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/break/nested_while_break1.yaml">test</a>
            <a
                href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/break/nested_while_break2.yaml">test</a>
        </td>
        <td>
            <a
                href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/continue/nested_while_continue.yaml">test</a>
        </td>
    </tr>
    <tr>
        <td>For-Try</td>
        <td><a
                href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/break/for_try_break.yaml">test</a>
        </td>
        <td>
            <a
                href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/continue/for_try_else_continue1.yaml">test</a>
            <a
                href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/continue/for_try_else_continue2.yaml">test</a>
        </td>
    </tr>
    <tr>
        <td>For-Except</td>
        <td><a
                href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/break/for_try_break_else_finally.yaml">test</a>
        </td>
        <td>-</td>
    </tr>
    <tr>
        <td>For-Final</td>
        <td><a
                href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/continue/for_try_continue_else_finally.yaml">test</a>
        </td>
        <td>
            <a
                href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/continue/for_try_continue_else_finally.yaml">test</a>
        </td>
    </tr>
    <tr>
        <td>For-Try-Else</td>
        <td>
            <a
                href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/break/for_try_break_else_finally.yaml">test</a>
            <a
                href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/break/for_try_else_break.yaml">test</a>
        </td>
        <td>-</td>
    </tr>
    <tr>
        <td>For-Else</td>
        <td><a
                href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/break/for_break_else.yaml">test</a>
        </td>
        <td>
            <a
                href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/continue/for_else_continue.yaml">test</a>
        </td>
    </tr>
    <tr>
        <td>While-Else</td>
        <td>
            <a
                href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/break/while_break_else.yaml">test</a>
        </td>
        <td>-</td>
    </tr>
    <tr>
        <td>While-Try</td>
        <td>
            <a
                href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/break/while_try_except_else.yaml">test</a>
        </td>
        <td>
            <a
                href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/continue/while_try_except_finally.yaml">test</a>
        </td>
    </tr>
    <tr>
        <td>While-Except</td>
        <td>
            <a
                href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/break/while_try_except_else.yaml">test</a>
            <a
                href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/break/while_try_break.yaml">test</a>
            <a
                href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/break/while_except.yaml">test</a>
        </td>
        <td>-</td>
    </tr>
    <tr>
        <td>While-Try-Else</td>
        <td>
            <a
                href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/break/while_try_except_else.yaml">test</a>
        </td>
        <td>-</td>
    </tr>
</table>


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