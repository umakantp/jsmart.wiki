This is a way to format strings, such as decimal numbers and such. Use the syntax for sprintf() for the formatting.

This modifier uses Javascript port of PHP function [sprintf()](http://docs.php.net/manual/en/function.sprintf.php). You can find one at [phpjs.org](http://phpjs.org)


<table>
<tr><th>Parameter Position </th><th> Type</th><th> Required </th><th> Default </th><th> Description </th></tr> 
<tr><td>1</td><td>string</td><td>Yes</td><td>n/a</td><td>This is what format to use. (sprintf)</td></tr>
</table>

Template:
```smarty
{$articleTitle = 23.5787446}

{$number}
{$number|string_format:"%.2f"}
{$number|string_format:"%d"}
```

output:

    23.5787446
    23.58
    23

see also [string_format in PHP Smarty documentation](http://www.smarty.net/docs/en/language.modifier.string.format.tpl)
