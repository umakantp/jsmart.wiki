Used to set a default value for a variable. If the variable is unset or an empty string, the given default value is printed instead. Default takes the one argument.

<table>
<tr><th>Parameter Position </th><th> Type </th><th> Required </th><th> Default </th><th> Description </th></tr> 
<tr><td>1</td><td>string</td><td>No</td><td>empty</td><td>This is the default value to output if the variable is empty.</td></tr>
</table>

Template:
```smarty
{$articleTitle = 'Dealers Will Hear Car Talk at Noon.'}
{$email= ''}

{$articleTitle|default:'no title'}
{$myTitle|default:'no title'}
{$email|default:'No email address available'}
```

output:

    Dealers Will Hear Car Talk at Noon.
    no title
    No email address available

see also [default in PHP Smarty](https://www.smarty.net/docs/en/language.modifier.default.tpl) documentation.