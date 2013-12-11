{call} is used to call a template function defined by the {function} tag just like a plugin function. 

<table>
<tbody>
<tr>
<th> Attribute </th>
<th> Required </th>
<th> Description </th>
</tr>
<tr>
<td>name</td>
<td>Yes</td>
<td>The name of the template function </td>
</tr>
<tr>
<td>assign</td>
<td>No</td>
<td>The name of the variable that the output of called template function will be assigned to</td>
</tr>
</tbody>
</table>


    {function hello}
        Hello {$to}!
    {/function}

    {$fname = 'hello'}
    {call $fname to='world'}

output:

    Hello world!
