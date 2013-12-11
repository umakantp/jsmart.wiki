{assign} is used for assigning template variables during the execution of a template. 

<table>
<tbody>
<tr>
<th> Attribute </th>
<th> Required </th>
<th> Description </th>
</tr>
<tr>
<td>var</td>
<td>Yes</td>
<td>The name of the variable being assigned</td>
</tr>
<tr>
<td>value</td>
<td>Yes</td>
<td>The value being assigned</td>
</tr>
</tbody>
</table>

    {assign var="name" value="Bob"} {* or *} {assign "name" "Bob"} 

    The value of name is {$name}.

    {assign "foo" "foo is [{'bar'|upper}]"} 
    {$foo}

Output:

    The value of name is Bob. 
    foo is [BAR]