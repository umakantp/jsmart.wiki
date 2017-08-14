This value is concatenated to the given variable.

<table>
<tr><th>Parameter Position </th><th> Type </th><th> Required </th><th> Default </th><th> Description </th></tr> 
<tr><td>1</td><td>string</td><td>No</td><td>empty</td><td>This value to catenate to the given variable.</td></tr>
</table>

Template:
```smarty
{$articleTitle = 'Psychics predict world didn\'t end'}

{$articleTitle|cat:' yesterday.'}
```

output:

    Psychics predict world didn't end yesterday.


see also [cat in PHP Smarty](https://www.smarty.net/docs/en/language.modifier.cat.tpl) documentation.