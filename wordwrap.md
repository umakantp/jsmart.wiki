Wraps a string to a column width, the default is 80. As an optional second parameter, you can specify a string of text to wrap the text to the next line, the default is a carriage return "\n". By default, wordwrap will attempt to wrap at a word boundary. If you want to cut off at the exact character length, pass the optional third parameter as TRUE. 

<table>
<tr><th>Parameter Position </th><th> Required </th><th> Default </th><th> Description </th></tr> 
<tr><td>1</td><td>No</td><td>80</td><td>This determines how many columns to wrap to.</td></tr>
<tr><td>2</td><td>No</td><td>\n</td><td>This is the string used to wrap words with.</td></tr>
<tr><td>2</td><td>No</td><td>FALSE</td><td>This determines whether or not to wrap at a word boundary (FALSE), or at the exact character (TRUE).</td></tr>
</table>

see also [wordwrap in PHP Smarty documentation](http://www.smarty.net/docs/en/language.modifier.wordwrap.tpl)
