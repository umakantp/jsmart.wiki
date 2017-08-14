Used to uppercase a variable. This is equivalent to the PHP [strtoupper()](http://php.net/strtoupper) function.

Template:
```smarty
{$articleTitle = 'If Strike isn\'t Settled Quickly it may Last a While.'}

{$articleTitle}
{$articleTitle|upper}
```

output:

    If Strike isn't Settled Quickly it may Last a While.
    IF STRIKE ISN'T SETTLED QUICKLY IT MAY LAST A WHILE.

see also [upper in PHP Smarty](https://www.smarty.net/docs/en/language.modifier.upper.tpl) documentation.