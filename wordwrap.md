Wraps a string to a column width, the default is 80. As an optional second parameter, you can specify a string of text to wrap the text to the next line, the default is a carriage return _"\n"_. By default, _wordwrap_ will attempt to wrap at a word boundary. If you want to cut off at the exact character length, pass the optional third parameter as _TRUE_. This is equivalent to the PHP [wordwrap()](http://php.net/wordwrap) function.

<table>
<tr><th>Parameter Position </th><th> Type </th><th> Required </th><th> Default </th><th> Description </th></tr> 
<tr><td>1</td><th>number</th><td>No</td><td>80</td><td>This determines how many columns to wrap to.</td></tr>
<tr><td>2</td><th>string</th><td>No</td><td>\n</td><td>This is the string used to wrap words with.</td></tr>
<tr><td>2</td><th>boolean</th><td>No</td><td>false</td><td>This determines whether or not to wrap at a word boundary (FALSE), or at the exact character (TRUE).</td></tr>
</table>

Template:
```smarty
{$articleTitle = "Blind woman gets new kidney from dad she hasn't seen in years."}

{$articleTitle}

{$articleTitle|wordwrap:30}

{$articleTitle|wordwrap:20}

{$articleTitle|wordwrap:30:"<br />\n"}

{$articleTitle|wordwrap:26:"\n":true}
```

output:
```
Blind woman gets new kidney from dad she hasn't seen in years.

Blind woman gets new kidney
from dad she hasn't seen in
years.

Blind woman gets new
kidney from dad she
hasn't seen in
years.

Blind woman gets new kidney<br />
from dad she hasn't seen in<br />
years.

Blind woman gets new kidn
ey from dad she hasn't se
en in years.
```

see also [wordwrap in PHP Smarty documentation](http://www.smarty.net/docs/en/language.modifier.wordwrap.tpl)
