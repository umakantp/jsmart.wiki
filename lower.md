Used to lowercase a variable. This is equivalent to the PHP [strtolower()](http://php.net/strtolower) function.

Template:
```smarty
{$articleTitle = 'Two Convicts Evade Noose, Jury Hung.'}

{$articleTitle}
{$articleTitle|lower}
```

output:

    Two Convicts Evade Noose, Jury Hung.
    two convicts evade noose, jury hung.

see also [lower in PHP Smarty](https://www.smarty.net/docs/en/language.modifier.lower.tpl) documentation.