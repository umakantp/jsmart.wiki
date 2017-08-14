A simple search and replace on a variable. This is equivalent to the PHP's [str_replace()](http://php.net/str_replace) function.

<table>
<tr><th>Parameter Position </th><th> Type </th><th> Required </th><th> Default </th><th> Description </th></tr> 
<tr><td>1</td><td>string</td><td>Yes</td><td>n/a</td><td>This is the string of text to be replaced.</td></tr>
<tr><td>2</td><td>string</td><td>Yes</td><td>n/a</td><td>This is the string of text to replace with.</td></tr>
</table>

Template:
```smarty
{$articleTitle = "Child's Stool Great for Use in Garden."}

{$articleTitle}
{$articleTitle|replace:'Garden':'Vineyard'}
{$articleTitle|replace:' ':'   '}
```

output:

    Child's Stool Great for Use in Garden.
    Child's Stool Great for Use in Vineyard.
    Child's   Stool   Great   for   Use   in   Garden.

see also [replace in PHP Smarty](https://www.smarty.net/docs/en/language.modifier.replace.tpl) documentation.