# Welcome to the Javascript-comparison-equal-operators- wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript-Repositories">project!</a></sub>


[:arrow_backward: PREVIOUS PROJECT](https://github.com/Incrementis/Javascript-object-and-primitive-strings-/wiki)|
[NEXT PROJECT  :arrow_forward: ](https://github.com/Incrementis/Javascript-rules-for-equal-to-operator-/wiki)
***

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

Using _operator 1_ with mixed types should be avoided if possible, because of clearer purpose of the code. If it is still used, an explicit conversion should be initialized.

# Content
The user interaction part, after setting some input values, could look like the content as seen below by starting "**index.html**" in a web browser.

![ERROR: No Image found!](https://github.com/Incrementis/Javascript-comparison-equal-operators-/blob/master/wiki_images/Figure1.jpg)

The User given input is compared with _operator 1_ and _2_. The result for _operator 2_ is always _**false**_, because for the User input in "**comparing.js**" is no conversion done. 


To use the project just download the files and execute "**index.html**". Note that all files should be placed in the same folder so that the functionality of the code is guaranteed.