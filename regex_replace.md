A regular expression search and replace on a variable. Use the RegExp from JavaScript.

Only modifiers (flags) 'i' and 'm' are supported in this version.

Backslashes should be escaped e.g. \\s
```smarty
    {$foo = bar}
    {$foo|regex_replace:'/b/':'z'}   //zar
```


<span style="color:red;">**Note:-** Although jSmart supplies this regex convenience modifier, it is usually better to apply regular expressions in JavaScript, either via custom functions or modifiers. Regular expressions are considered application code and are not part of presentation logic.</span>

<table>
<tr><th>Parameter Position </th><th> Type </th><th> Required </th><th> Default </th><th> Description </th></tr> 
<tr><td>1</td><td>string</td><td>Yes</td><td>n/a</td><td>This is the regular expression to be replaced.</td></tr>
<tr><td>2</td><td>string</td><td>Yes</td><td>n/a</td><td>This is the string of text to replace with.</td></tr>
</table>

Template:
```smarty
{$articleTitle = 'Infertility unlikely to\nbe passed on, experts say'}

{* replace each carriage return, tab and new line with a space *}
{$articleTitle}
{$articleTitle|regex_replace:"/[\r\t\n]/":" "}
```

output:

    Infertility unlikely to
    be passed on, experts say.
    Infertility unlikely to be passed on, experts say.

see also [regex_replace in PHP Smarty](https://www.smarty.net/docs/en/language.modifier.regex.replace.tpl) documentation.

