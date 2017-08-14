_escape _is used to encode or escape a variable to _html_, _url_, _single quotes_, _hex_, _hexentity_, _javascript _ and _mail_. By default its _html_.

This modifier for some formats may use JavaScript ports of PHP functions [htmlspecialchars()](http://docs.php.net/manual/en/function.sprintf.php), [htmlentities](http://docs.php.net/manual/en/function.htmlentities.php), [rawurlencode](http://docs.php.net/manual/en/function.rawurlencode.php) You can find them at [phpjs.org](http://phpjs.org)

<table>
<tr><th>Parameter Position </th><th> Type </th><th> Required </th><th> Default </th><th> Description </th></tr> 
<tr><td>1</td><td>string</td><td>No</td><td>html</td><td>This is the escape format to use. Possible values are: html, htmlall, url, urlpathinfo, quotes, hex, hexentity, decentity, mail, nonstd, javascript</td></tr>
<tr><td>2</td><td>string</td><td>No</td><td>UTF-8</td><td>The character set encoding passed to htmlentities() et. al. ISO-8859-1, UTF-8, and any character set supported by [htmlentities()](http://php.net/htmlentities)</td></tr>
<tr><td>3</td><td>boolean</td><td>No</td><td>true</td><td>Double encode entites from &amp; to &amp;amp; (applys to html and htmlall only)</td></tr>
</table>

Template:
```smarty
{$articleTitle = "'Stiff Opposition Expected to Casketless Funeral Plan'"}
{$EmailAddress= "smarty@example.com"}

{$articleTitle}

{$articleTitle|escape}

{$articleTitle|escape:'html'}    {* escapes  & " ' < > *}

{$articleTitle|escape:'htmlall'} {* escapes ALL html entities *}

&lt;a href="?title={$articleTitle|escape:'url'}"&gt;click here&lt;/a&gt;

{$articleTitle|escape:'quotes'}

&lt;a href="mailto:{$EmailAddress|escape:"hex"}"&gt;{$EmailAddress|escape:"hexentity"}&lt;/a&gt;
{$EmailAddress|escape:'mail'}    {* this converts to email to text *}

{'mail@example.com'|escape:'mail'}
```

output:

    'Stiff Opposition Expected to Casketless Funeral Plan'
    
    &#039;Stiff Opposition Expected to Casketless Funeral Plan&#039;
    
    &#039;Stiff Opposition Expected to Casketless Funeral Plan&#039;
    
    &#039;Stiff Opposition Expected to Casketless Funeral Plan&#039;
    
    &lt;a
href="?title=%27Stiff%20Opposition%20Expected%20to%20Casketless%20Funeral%20Plan%27"&gt;click here&lt;/a&gt;
    
    \'Stiff Opposition Expected to Casketless Funeral Plan\'
    
    &lt;a href="mailto:%62%6f%..snip..%65%74"&gt;&#x62;&#x6f;&#x62..snip..&#x65;&#x74;&lt;/a&gt;
    
    smarty [AT] example [DOT] com
    
    mail [AT] example [DOT] com
    

see also [escape in PHP Smarty documentation](http://www.smarty.net/docs/en/language.modifier.escape.tpl)

