All _"\n"_ line breaks will be converted to html _<br />_ tags in the given variable. This is equivalent to the PHP's [nl2br()](http://php.net/nl2br) function.

Template:
```smarty
{$articleTitle = 'Sun or rain expected\ntoday, dark tonight'}

{$articleTitle|nl2br}
```

output:
```
Sun or rain expected<br />today, dark tonight
```

see also [nl2br in PHP Smarty](https://www.smarty.net/docs/en/language.modifier.nl2br.tpl) documentation.