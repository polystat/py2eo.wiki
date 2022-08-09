
Constructs are listed according to [the reference manual for python 3.8.1](https://docs.python.org/3.8/reference)

<table>
    <tr>
        <th>Construct </th>
        <th>Construction(s)/Test cases</th>
        <th>Passed</th>
    </tr>
    <tr>
        <td>
            <a href="https://docs.python.org/3/reference/lexical_analysis.html#literals">2.4. Literals</a>
        </td>
        <td>checked by tests for 2.4.1, 2.4.5, 2.4.6</td>
        <td> - </td>
    </tr>
     <tr>
        <td><a href="https://docs.python.org/3/reference/lexical_analysis.html#string-and-bytes-literals">2.4.1. String and Bytes literals</a></td>
        <td>
            <a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/expressions/literals/string_literal.yaml">String literals test</a>
        </td>
        <td> 1 of 1 </td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3/reference/lexical_analysis.html#integer-literals">2.4.6. Floating point literals</a></td>
        <td>
            <a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/expressions/literals/int_literal.yaml">Integer literals test</a>
        </td>
        <td> 1 of 1 </td>
    </tr>
     <tr>
        <td><a href="https://docs.python.org/3/reference/lexical_analysis.html#floating-point-literals">2.4.5. Integer literals</a></td>
        <td>
            <a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/expressions/literals/float_literal.yaml">Integer literals test</a>
        </td>
        <td> 1 of 1 </td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/expressions.html#arithmetic-conversions">6.1
                arithmetic
                conversion</a></td>
        <td>
            <ol>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/0.0.14/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/expressions/arithmetic-conversions/conversion-1.yaml">int
                        + float</a></li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/0.0.14/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/expressions/arithmetic-conversions/conversion-2.yaml">int
                        - float</a></li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/0.0.14/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/expressions/arithmetic-conversions/conversion-3.yaml">int
                        *float</li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/0.0.14/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/expressions/arithmetic-conversions/conversion-4.yaml">int
                        / float</li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/0.0.14/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/expressions/arithmetic-conversions/conversion-5.yaml">int
                        * float - int</li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/0.0.14/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/expressions/arithmetic-conversions/conversion-6.yaml">int
                        - complex</li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/0.0.14/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/expressions/arithmetic-conversions/conversion-7.yaml">int
                        - complex</li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/0.0.14/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/expressions/arithmetic-conversions/conversion-8.yaml">float
                        - complex</li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/0.0.14/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/expressions/arithmetic-conversions/conversion-9.yaml">int
                        - complex</li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/0.0.14/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/expressions/arithmetic-conversions/conversion-10.yaml">int
                        - complex</li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/0.0.14/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/expressions/arithmetic-conversions/conversion-11.yaml">float * complex</li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/0.0.14/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/expressions/arithmetic-conversions/conversion-12.yaml">float / complex</li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/0.0.14/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/expressions/arithmetic-conversions/conversion-13.yaml">float ** complex</li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/0.0.14/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/expressions/arithmetic-conversions/conversion-14.yaml">float * complex</li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/0.0.14/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/expressions/arithmetic-conversions/conversion-15.yaml">int
                        - complex</li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/0.0.14/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/expressions/arithmetic-conversions/conversion-16.yaml">int
                        + complex</li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/0.0.14/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/expressions/arithmetic-conversions/conversion-17.yaml">int
                        * complex</li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/0.0.14/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/expressions/arithmetic-conversions/conversion-18.yaml">int
                        / complex</li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/0.0.14/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/expressions/arithmetic-conversions/conversion-19.yaml">int
                        ** complex</li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/0.0.14/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/expressions/arithmetic-conversions/conversion-20.yaml">int
                        ** complex</li>
            </ol>
        </td>
        <td> 20 of 20 </td>
    </tr>
    <tr>
        <td>
            <a href="https://docs.python.org/3/reference/expressions.html#evaluation-order">6.16. Evaluation order</a>
        </td>
        <td>
        <ol>
        <li>
        <a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/expressions/evaluation-order/eval_doc.yaml">evaluation from readme</a>
        </li>
        <li>
        <a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/expressions/evaluation-order/evaluation-order-plus.yaml">evaluation order plus </a>
        </li>
        <li>
        <a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/expressions/evaluation-order/operator_doc.yaml">operator test</a>
        </li>
        </ol>
        </td>
        <td> 3 of 3 </td>
    </tr>
    <tr>
        <td>
            <a href="https://docs.python.org/3.8/reference/expressions.html#displays-for-lists-sets-and-dictionaries">6.2.4
                displays</a>
        </td>
        <td>checked by tests for 6.2.5-6.2.7</td>
        <td> - </td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/expressions.html#list-displays">6.2.5 list
                display</a></td>
        <td><code>list_display ::=  "[" [starred_list | comprehension] "]"</code> <br>
            <code> <a href="https://github.com/polystat/py2eo/blob/0.0.14/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/expressions/list-displays">[some_action for i in some_range if condition]</a></code>
            <br>
            <a href="https://github.com/polystat/py2eo/blob/0.0.14/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/expressions/comprehension-expression"> another comprehension </a><br>
<a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/library/list/list-append.yaml"> list append </a><br>
<a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/library/list/list-def-len.yaml"> list length get </a><br>
<a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/library/list/list-get.yaml"> list get </a><br>
<a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/library/list/list-6.yaml"> list in another subset </a><br>
<a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/library/list/list-5.yaml"> list dynamic filling 1</a><br>
<a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/library/list/list-4.yaml"> list dynamic filling 2</a><br>
        </td>
        <td> 5 of 9</td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/expressions.html#set-displays">6.2.6 set
                display</a></td>
        <td><code>set_display ::= "{" (starred_list | comprehension) "}"</code> <br>
            <code><a href="https://github.com/polystat/py2eo/blob/0.0.14/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/expressions/set-displays/set-display-comprehension.yaml">{i *i for i in some_range}</a> </code><br>
        </td>
        <td> 0 of 2</td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/expressions.html#dictionary-displays">6.2.7
                dictionary display</a></td>
        <td><a
                href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/expressions/dictionary-displays/dict-display.yaml"><code>{key1_str: val1_str, key2_int: val2_list}</code></a><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/library/dictionary/dict-4.yaml">class in dictionary</a> </code><br>
<a
                href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/expressions/dictionary-displays/dict-display.yaml"><code>{key1_str: val1_str, key2_int: val2_list}</code></a><br>
<a
                href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/library/dictionary/dict-3.yaml"><code>{..., 1: some_list}</code></a><br>
        </td>
        <td> 0 of 4</td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/expressions.html#generator-expressions">6.2.8
                Generator expressions</a></td>
        <td>
            <a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/expressions/generator-expressions">the tests</a>
        </td>
        <td> 0 of 5</td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/expressions.html#yield-expressions">6.2.9
                yield</a></td>
        <td>NOT SUPPORTED</td>
        <td> - </td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/expressions.html#attribute-references">6.3.1
                attribute reference</a></td>
        <td>
            <a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/expressions/attribute-reference">tests</a>
        </td>
        <td> 2 of 3 </td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/expressions.html#await-expression">6.4 await</a>
        </td>
        <td>NOT SUPPORTED</td>
        <td> - </td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3/reference/expressions.html#parenthesized-forms">6.2.3. Parenthesized forms</a></td>
        <td>
        <ol>
        <li>
        <a
                href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/expressions/parenthesized-forms/parenthesized-expression-1.yaml">parenthezied test 1</a>
        </li>
        <li>
        <a
                href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/expressions/parenthesized-forms/parenthesized-expression-2.yaml">parenthezied test 2</a>
        </li>
        </ol>
        </td>
        <td> 2 of 2</td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/expressions.html#the-power-operator">6.5 power operator</a></td>
        <td><a
                href="https://github.com/polystat/py2eo/blob/0.0.14/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/expressions/power-operator/arithmetics-integer.yaml">10 ** 2 == 100</a>
        </td>
        <td> 1 of 1</td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/expressions.html#unary-arithmetic-and-bitwise-operation">6.6 Unary arithmetics </a></td>
        <td><a
                href="https://github.com/polystat/py2eo/blob/0.0.14/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/expressions/unary-operators">unary ~, -, +</a>
        </td>
        <td> 2 of 3</td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/expressions.html#binary-arithmetic-operation">6.7 Binary arithmetics operations</a></td>
        <td><a
                href="https://github.com/polystat/py2eo/blob/0.0.14/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/expressions/arithmetics/arithmetics-integer.yaml"> **, *, //, %, +, -, <<, >>, &, |, ^</a>
        </td>
        <td> 1 of 1</td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/expressions.html#shifting-operations">6.8 Shifting operations</a></td>
        <td><a
                href="https://github.com/polystat/py2eo/blob/0.0.14/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/expressions/shifting-operators"> <<, >></a>
        </td>
        <td> 2 of 2</td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/expressions.html#binary-bitwise-operations">6.9 Binary bitwise operations</a></td>
        <td><a
                href="https://github.com/polystat/py2eo/blob/0.0.14/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/expressions/bitwise-operators"> &, ^, | </a>
        </td>
        <td> 3 of 3</td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/expressions.html#comparisons">6.10                comparisons</a></td>
        <td><a
                href="https://github.com/polystat/py2eo/blob/0.0.14/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/expressions/comparisons">the tests</a>
        </td>
        <td> 3 of 7</td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/expressions.html#boolean-operations">6.11 Boolean operations</a></td>
        <td><a
                href="https://github.com/polystat/py2eo/blob/0.0.14/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/expressions/boolean-operators">and, or, not</a>
        </td>
        <td> 3 of 3</td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/expressions.html#boolean-operations">6.12 Assignment expressions</a></td>
        <td>Not yet supported
        </td>
        <td>-</td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/expressions.html#conditional-expressions">6.13
                Conditional expressions</a></td>
        <td>
           <a
                href="https://github.com/polystat/py2eo/blob/0.0.14/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/expressions/conditional">The tests</a> 
        </td>
        <td>
            1 of 2
        </td>
    </tr>
    <tr>
        <td>
            <a href="https://docs.python.org/3.8/reference/expressions.html#lambda">6.14 lambdas</a>
        </td>
        <td>
            <code><a href="https://github.com/polystat/py2eo/blob/0.0.14/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/expressions/lambda/lambda1.yaml">f = lambda x: some_X_action <br> f(5) == 50</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/0.0.14/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/expressions/lambda/lambda2.yaml">list_var2 = list(filter(lambda x: (condition) , list_var1))</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/0.0.14/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/expressions/lambda/lambda3.yaml">list_var2 = list(map(lambda x: action, list_var1))</a></code><br>
        </td>
        <td> 2 of 4</td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/simple_stmts.html#expression-statements">7.1
                Expression statements</a></td>
        <td>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/expression-statement/expression-statement-1.yaml">var:var_data_type=val if (cond) var = val_new1 else var = val_new2</a></code>
            <br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/expression-statement/expression-statement-2.yaml">var_1 = val <br> var_2 = val <br> var_3 = var_1 + var_2</a></code>
        </td>
        <td> 0 of 2</td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/simple_stmts.html#assignment-statements">7.2
                Assign</a></td>
        <td>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/assignment-list/assigment-list-1.yaml"> var1 = var2 = var3 = val</a></code>
            <br>
            <a
                href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/assign/">other regular assignments</a>
        </td>
        <td> 6 of 8</td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/simple_stmts.html#augmented-assignment-statements">7.2.1
                Augmented</a></td>
        <td>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/assign/augmented.yaml">+=, -=, *=, //=, <<=, %=, &#124;=, &=,
>>=,**=, ^=</a></code><br>
        </td>
        <td> 1 of 1</td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/simple_stmts.html#annotated-assignment-statements">7.2.2
                Annotated</a></td>
        <td>
            <code><a href = "https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/annotated-assignment/annotated-3.yaml">annotated list items</a></code><br>
            <code><a href = "https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/annotated-assignment/annotated-1.yaml">annotated class field</a></code><br>
            <code><a href = "https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/annotated-assignment/annotated-2.yaml">annotated dictionary field</a></code><br>
        </td>
        <td> 0 of 3</td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/simple_stmts.html#the-assert-statement">7.3
                Assert</a></td>
        <td>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/assert/assert-1.yaml">assert in def call with condition</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/assert/assert-2.yaml">assert in def call with list action</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/assert/assert-3.yaml">conditional assert</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/assert/assert-4.yaml">assert with message</a></code><br>
        </td>
        <td> 4 of 4</td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/simple_stmts.html#the-pass-statement">7.4
                Pass</a></td>
        <td><code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/pass/pass-1.yaml">simple pass</a></code><br></td>
        <td> 1 of 1</td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/simple_stmts.html#the-del-statement">7.5 del</a>
        </td>
        <td>NOT SUPPORTED</td>
        <td>-</td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/simple_stmts.html#the-return-statement">7.6
                return</a></td>
        <td>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/return/return-1.yaml">return bool 1</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/return/return-3.yaml">return bool 2</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/return/return-2.yaml">return int</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/return/return-4.yaml">return after return</a></code><br>
        </td>
        <td> 4 of 4</td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/simple_stmts.html#the-yield-statement">7.7
                yield</a></td>
        <td>NOT SUPPORTED</td>
        <td> -</td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/simple_stmts.html#the-raise-statement">7.8
                raise</a></td>
        <td>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/compound-statements/try/exceptions-0.yaml">try raise</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/compound-statements/try/exceptions-1.yaml">try except raise</a></code><br>
<code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/compound-statements/try/exceptions-finally-3.yaml">try except raise finally</a></code><br>
        </td>
        <td> 2 of 3</td>
    </tr>
    <tr>
        <td>
            <a href="https://docs.python.org/3.8/reference/simple_stmts.html#the-break-statement">7.9 break</a> <br>
        <td>
            <ol>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/break/while_break2.yaml">while_break1</a>
                </li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/break/while_break2.yaml">while_break2</a>
                </li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/break/while_break3.yaml">while_break3</a>
                </li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/break/nested_while_break1.yaml">nested_while_break1</a>
                </li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/break/nested_while_break1.yaml">nested
                        while break 2</a></li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/break/while_break_else.yaml">while_break_else</a>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/break/while_break_else.yaml">while_break_else</a>
                </li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/break/while_try_except_else.yaml">while_try_except_else</a>
                </li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/break/while_try_break.yaml">while_try_break</a>
                </li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/break/while_except.yaml">while_except</a>
                </li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/break/nested_for_break1.yaml">nested_for_break_1</a>
                </li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/break/nested_for_break2.yaml">nested_for_break_2</a>
                </li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/break/nested_for_break3.yaml">nested_for_break_3</a>
                </li>
                <li><a
                     href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/break/for_try_break_else_finally.yaml">for_try_break_else_finally</a>
                </li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/break/for_try_break.yaml">for_try_break</a>
                </li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/break/for_try_else_break.yaml">for_try_else_break</a>
                </li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/break/for_break_else.yaml">for_break_else</a>
                </li>
                <li>
                    <a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/break/for_break.yaml">for_break</a>
                </li>
            </ol>
        </td>
        <td> 13 of 20</td>
    </tr>
    <tr>
        <td>
            <a href="https://docs.python.org/3.8/reference/simple_stmts.html#the-continue-statement"> 7.10 Continue</a>
        </td>
        <td>
            <ol>
                <li>
                    <a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/continue/nested_while_continue.yaml">nested_while_continue</a>
                </li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/continue/while_continue.yaml">break-continue
                        with while continue loop 2</a></li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/continue/for_break_continue_nested.yaml">nested_for_continue</a>
                </li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/continue/for_try_else_continue1.yaml">for_try_else_continue1</a>
                </li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/continue/for_try_else_continue2.yaml">for_try_else_continue2</a>
                </li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/continue/for_else_continue.yaml">for_else_continue</a>
                </li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/continue/for_try_continue_else_finally.yaml">for_try_continue_else_finally</a>
                </li>
            </ol>
        </td>
        <td> 8 of 18</td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/simple_stmts.html#the-import-statement">7.11
                Import</a></td>
        <td>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/import/import-1.yaml">import own python module </a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/import/import-2.yaml">import math python module </a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/import/import-3.yaml">from math import pi</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/import/import-4.yaml">from math import *</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/import/import-5.yaml">import math python module and check its name</a></code><br>
        </td>
        <td> 0 of 5</td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/simple_stmts.html#the-global-statement">7.12
                global</a></td>
        <td>NOT SUPPORTED</td>
        <td> - </td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/simple_stmts.html#the-nonlocal-statement">7.13
                nonlocal</a></td>
        <td><code>nonlocal_stmt ::= "nonlocal" identifier ("," identifier)*</code><br>
            <a
                href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/nonlocal/nonlocal.yaml">nonlocal</a>
        </td>
        <td> 0 of 1</td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3/reference/compound_stmts.html#the-if-statement" name="the-if-statement">8.1 if</a>
        </td>
        <td><code>if some_condition: ... else: ...</code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/compound-statements/if/if-3.yaml">if (var_1 != var_2)</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/compound-statements/if/if-10.yaml">if condition else action</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/compound-statements/if/if-6.yaml">if (condition): action else: action</a></code><br>
        </td>
        <td> 13 of 10</td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3/reference/compound_stmts.html#the-while-statement">8.2
                while</a></td>
        <td>
            <code>while test_expression: Body of while</code>
            <ol>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/compound-statements/while/trivial.yaml">trivial</a>
                </li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/compound-statements/while/else_while.yaml">else with while</a>
                </li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/compound-statements/while/while-1.yaml">simple while test 1</a>
                </li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/compound-statements/while/while-2.yaml">simple while test 2</a>
                </li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/compound-statements/while/while-3.yaml">simple while test 3</a>
                </li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/compound-statements/while/while-4.yaml">simple while test 4</a>
                </li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/compound-statements/while/while_doc.yaml">while from the readme</a>
                </li>
            </ol>
        </td>
        <td> 13 of 7</td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3/reference/compound_stmts.html#the-for-statement">8.3 For</a>
        </td>
        <td>
            <ol>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/compound-statements/for/for_test1.yaml">for
                        i in range: sum += i</a>
                </li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/compound-statements/for/for_doc_1.yaml">for from readme</a>
                </li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/compound-statements/for/for_else.yaml">for with list appending</a>
                </li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/compound-statements/for/my_range_for.yaml">for in range</a>
                </li>
            </ol>
        </td>
        <td> 5 of 5</td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3/reference/compound_stmts.html#the-try-statement" name="the-try-statement">8.4 Try</a>
        </td>
        <td>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/compound-statements/try/exceptions-1.yaml">some_statement except ExceptionType: handling_exception except: general_exception</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/compound-statements/try/exceptions-0.yaml">try: some_statement raise: handle</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/compound-statements/try/exceptions-else-2.yaml">try: some_statement except: handle -> else: handle_else</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/compound-statements/try/exceptions-finally-3.yaml">exceptions-finally</a></code><br>
        </td>
        <td> 5 of 6</td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3/reference/compound_stmts.html#the-with-statement">8.5
                With</a></td>
        <td>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/with/with-1.yaml">with some class as </a></code><br>
        </td>
        <td> 0 of 1</td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/compound_stmts.html#function-definitions">8.6
                Function definition</a></td>
        <td>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/compound-statements/function-def/def-3.yaml">simple decorator</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/compound-statements/function-def/def-4.yaml">one function call from another</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/compound-statements/function-def/def-5.yaml">def in def</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/compound-statements/function-def/def-1.yaml">def in def</a></code><br>
        </td>
        <td> 2 of 11</td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/compound_stmts.html#class-definitions">8.7 Class
                definition</a></td>
        <td>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/compound-statements/class/inheritance-test.yaml">inheritance-test</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/compound-statements/class/multiple-inheritance.yaml">multiple-inheritance</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/compound-statements/class/simplest-class.yaml">simple-class</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/compound-statements/class/simplest-derived-class.yaml">simplest-derived-class</a></code><br>
            <code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/compound-statements/class/virtual-method-call.yaml">virtual-method-call</a></code><br>
        </td>
        <td> 6 of 8</td>
    </tr>
    <tr>
        <td><a href="https://docs.python.org/3.8/reference/compound_stmts.html#coroutines">8.8
                coroutines</a></td>
        <td>NOT SUPPORTED</td>
        <td> - </td>
    </tr>
    <tr>
        <td>Additional loop tests</td>
        <td>
        <ol>
        <li><code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/break-continue/for_try_else_continue_break.yaml">for_try_else_continue_break</a></code></li>
            <li><code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/break-continue/for_try_else_finally.yaml">for_try_else_finally</a></code></li>
            <li><code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/break-continue/nested_for_break_continue.yaml">nested_for_break_continue</a></code></li>
            <li><code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/break-continue/nested_for_break_continue_else.yaml">nested_for_break_continue_else</a></code></li>
            <li><code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/break-continue/nested_while_break_continue.yaml">nested_while_break_continue</a></code></li>
            <li><code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/break-continue/while_break_continue1.yaml">while_break_continue_1</a></code></li>
            <li><code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/break-continue/while_break_continue2.yaml">while_break_continue_2</a></code></li>
            <li><code><a href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/break-continue/while_try_else_continue_break.yaml">while_try_else_continue_break</a></code></li>
            <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/break/while_break1.yaml">break-continue
                        with while break loop 2</a></li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/break/while_break2.yaml">break-continue
                        with while break loop 3</a></li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/break/while_break3.yaml">break-continue
                        with while break loop 4 </a></li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/break/nested_while_break1.yaml">nested
                        while break 1</a></li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/break/nested_while_break2.yaml">nested
                        while break 2</a></li>
                <li>
                    <a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/continue/nested_while_continue.yaml">nested_while_continue</a>
                </li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/continue/while_continue.yaml">break-continue
                        with while continue loop 2</a></li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/break/nested_while_break1.yaml">nested
                        while break 1</a></li>

<li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/break/nested_while_break2.yaml">nested
                        while break 2</a></li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/break/while_break_else.yaml">while_break_else</a>
                </li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/break/while_try_except_else.yaml">while_try_except_else</a>
                </li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/continue/while_try_except_finally.yaml">while_try_except_finally</a>
                </li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/break/while_try_break.yaml">while_try_break</a>
                </li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/break/while_except.yaml">while_except</a>
                </li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/break/while_break1.yaml">break-continue
                        with while break loop 2</a></li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/break/while_break2.yaml">break-continue
                        with while break loop 3</a></li>
                <li><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/simple-statements/break/while_break3.yaml">break-continue
                        with while break loop 4 </a></li>
        </ol>
        </td>
        <td> 4 of 22</td>
    </tr>
    <tr>
        <td>Print functionality
        </td>
        <td><a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/library/print/print-string.yaml">print functionality test</a></td>
        <td> 1 of 1</td>
    </tr>
    <tr>
        <td>Parser tests
        </td>
        <td>
        <ol>
        <li>
        <a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/parser/comments.yaml">comments parsing</a>
        </li>
        <li>
        <a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/parser/explicit-line-joining.yaml">explicit-line-joining</a>
        </li>
        <li>
        <a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/parser/indentation.yaml">indentation</a>
        </li>
        <li>
        <a
                        href="https://github.com/polystat/py2eo/blob/master/transpiler/src/test/resources/org/polystat/py2eo/transpiler/simple-tests/parser/whitespaces.yaml">whitespaces</a>
        </li>
        </ol>
        </td>
        <td> 4 of 4</td>
    </tr>
    <tr>
        <td>standard library</td>
        <td><code> set = {int, int} <br> {int, str, (float,str)} <br>  set([int1, int2, int3]) <br>
             set_var.add(variable)<br>  set_var.update(variable)<br>
             set_var.discard(variable) <br>  set_var.remove(variable) <br>  set_var1</code>
        </td>
        <td> - </td>
    </tr>
    <tr>
        <td>Broken Code Transpiler Check</td>
        <td>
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
        <td> 5 of 5 </td>
    </tr>
    <tr>
        <td>Overall tests pass results</td>
        <td>
        </td>
        <td>  61.057693% (127 of 208) </td>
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