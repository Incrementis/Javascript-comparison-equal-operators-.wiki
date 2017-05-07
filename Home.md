# Welcome to the Javascript-comparison-equal-operators- wiki!

Javascript allows to use a clutch of different [comparisons](https://www.w3schools.com/js/js_comparisons.asp) with the equal operator, but the focus in this project lies in the following operators:  


<table>
        <tr>
                <th>Nr.</th>
                <th>Operator</th>
                <th>Description</th>
                <th>Example</th>
        </tr>
        <tr>
                <td>1</td>
                <td style>"<b>==</b>"</td>
                <td>equal to</td>
                <td><pre lang = "javascript">"1.0e0" == true//is true<pre></td>
        </tr>
        <tr>
                <td>2</td>
                <td style>"<b>===</b>"</td>
                <td>equal value & type</td>
                <td><pre lang = "javascript">"1.0e0" === true//is false<pre></td>
        </tr>
</table>

_Example 1_ is _**true**_, because operator 1 converts the _**string**_ and the _**boolean**_ type into type _**number**_ and than compares them.

**Just for clarification:** _1.0e0 = 1.0 * 10<sup>0</sup> = 1.0 * 1.0 = 1.0_ 

Even though both values in _Example 2_ are the same in meaning, they are different in type and that is why the result is _**false**_.

Using operator 1 with mixed types should be avoided, because of clearer purpose of the code.


STILL IN WORK!

