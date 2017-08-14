_spacify_ is a way to insert a space between every character of a variable. You can optionally pass a different character or string to insert.

<table>
<tr><th>Parameter Position </th><th> Type </th><th> Required </th><th> Default </th><th> Description </th></tr> 
<tr><td>1</td><td>string</td><td>No</td><td>one space</td><td>This what gets inserted between each character of the variable.</td></tr>
</table>

Template:
```smarty
{$articleTitle = 'Lets Learn.'}

{$articleTitle}
{$articleTitle|spacify}
{$articleTitle|spacify:"^^"}
```

output:

    Lets Learn.
    L e t s  L e a r n .
    L^^e^^t^^s^^^^L^^e^^a^^r^^n^^.

see also [spaceify in PHP Smarty](https://www.smarty.net/docs/en/language.modifier.spacify.tpl) documentation.