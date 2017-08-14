Replaces all spaces, newlines and tabs with a single space, or with the supplied string.

***

**Note:-** If you want to strip blocks of template text, use the built-in [{strip}](https://github.com/umakantp/jsmart/wiki/strip_func) function.

***

<table>
<tr><th>Parameter Position </th><th> Type </th><th> Required </th><th> Default </th><th> Description </th></tr> 
<tr><td>1</td><td>string</td><td>No</td><td>one space</td><td>This value is replace when srtiping space, new line and tabs.</td></tr>
</table>

Template:
```smarty
{$articleTitle = "Grandmother of\neight makes\t    hole in one."}

{$articleTitle}

{$articleTitle|strip}

{$articleTitle|strip:'&nbsp;'}
```

output:

    Grandmother of
    eight makes        hole in one.
    
    Grandmother of eight makes hole in one.
    
    Grandmother&nbsp;of&nbsp;eight&nbsp;makes&nbsp;hole&nbsp;in&nbsp;one.
    
    

see also [strip in PHP Smarty](https://www.smarty.net/docs/en/language.modifier.strip.tpl) documentation.