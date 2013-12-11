{append} is used for creating or appending template variable arrays during the execution of a template. 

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
<tr>
<td>index</td>
<td>No</td>
<td>The index for the new array element. If not specified the value is append to the end of the array.</td>
</tr>
</tbody>
</table>


    {append var='arr' value='a'}
    {append var='arr' value='b'}
    {append var='arr' value='c'} 

    {foreach $arr as $i => $v}
        [{$i}]:{$v}
    {/foreach} 


    {append 'name' 'Bob'   index='first'}
    {append 'name' 'Meyer' index='last'}

    The first name is {$name.first}.
    The last name is {$name.last}.

output:

    [0]:a 
    [1]:b 
    [2]:c

    The first name is Bob. 
    The last name is Meyer.

