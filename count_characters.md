Used to count the number of characters in a variable.

<table>
<tr><th>Parameter Position </th><th> Type </th><th> Required </th><th> Default </th><th> Description </th></tr> 
<tr><td>1</td><td>boolean</td><td>No</td><td>false</td><td>This determines whether or not to include white-space characters in the count.</td></tr>
</table>

Template:
```smarty
{$articleTitle = 'Cold Wave Linked to Temperatures.'}

{$articleTitle}
{$articleTitle|count_characters}
{$articleTitle|count_characters:true}
```

output:

    Cold Wave Linked to Temperatures.
    29
    33

see also [count characters in PHP Smarty](https://www.smarty.net/docs/en/language.modifier.count.characters.tpl) documentation.