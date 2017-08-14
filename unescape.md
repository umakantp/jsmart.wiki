_unescape _is used to decode _entity_, _html_ and _htmlall_. It counters the effects of the [escape modifier](https://github.com/umakantp/jsmart/wiki/escape) for the given types.

This modifier for some formats may use JavaScript ports of PHP functions [htmlspecialchars()](http://docs.php.net/manual/en/function.sprintf.php), [htmlentities](http://docs.php.net/manual/en/function.htmlentities.php), [rawurlencode](http://docs.php.net/manual/en/function.rawurlencode.php) You can find them at [phpjs.org](http://phpjs.org)

<table>
<tr><th>Parameter Position </th><th> Type </th><th> Required </th><th> Default </th><th> Description </th></tr> 
<tr><td>1</td><td>string</td><td>No</td><td>html</td><td>This is the escape format to use. Possible values are: html, htmlall, and entity</td></tr>
<tr><td>2</td><td>string</td><td>No</td><td>UTF-8</td><td>The character set encoding passed to html_entity_decode() or htmlspecialchars_decode() or mb_convert_encoding() et. al. ISO-8859-1, UTF-8, and any character set supported by <a href="http://php.net/htmlentities">htmlentities()</a></td></tr>
</table>

Template:
```smarty
{$articleTitle = "Germans use &quot;&Uuml;mlauts&quot; and pay in &euro;uro"}

{$articleTitle}

{$articleTitle|unescape:"html"}

{$articleTitle|unescape:"htmlall"}
```

output:

    Germans use &quot;&Uuml;mlauts&quot; and pay in &euro;uro
    
    Germans use "&Uuml;mlauts" and pay in &euro;uro
    
    Germans use "Ümlauts" and pay in €uro

see also [unescape in PHP Smarty](https://www.smarty.net/docs/en/language.modifier.unescape.tpl) documentation.