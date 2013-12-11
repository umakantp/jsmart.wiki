{capture} is used to collect the output of the template between the tags into a variable instead of displaying it. Any content between {capture name='foo'} and {/capture} is collected into the variable specified in the name attribute.

The captured content can be used in the template from the variable **$smarty.capture.foo** where 'foo' is the value passed in the name attribute. If you do not supply the name attribute, then 'default' will be used as the name ie **$smarty.capture.default**.

{capture}'s can be nested.

<table>
<tbody>
<tr>
<th> Attribute </th>
<th> Required </th>
<th> Default </th>
<th> Description </th>
</tr>
<tr>
<td>name</td>
<td>Yes</td>
<td>n/a</td>
<td>The name of the captured block </td>
</tr>
<tr>
<td>assign</td>
<td>No</td>
<td>n/a</td>
<td>The variable name where to assign the captured output to</td>
</tr>
<tr>
<td>append</td>
<td>No</td>
<td>n/a</td>
<td>The name of an array variable where to append the captured output to</td>
</tr>
</tbody>
</table>

    {capture name='testCapture1'}
    this will be captured
    {for $i=1 to 10}
        {$i}
    {/for}
    {/capture}

    [{$smarty.capture.testCapture1}]

Output:

    [this will be captured
        1
        2
        3
        4
        5
        6
        7
        8
        9
        10
    ]

see also {capture} in [PHP Smarty documentation](http://www.smarty.net/docs/en/language.function.capture.tpl)