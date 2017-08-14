Indents a string on each line, default is 4. As an optional parameter, you can specify the number of characters to indent. As an optional second parameter, you can specify the character to use to indent with eg use "\t" for a tab.

<table>
<tr><th>Parameter Position </th><th> Type </th><th> Required </th><th> Default </th><th> Description </th></tr> 
<tr><td>1</td><td>number</td><td>No</td><td>4</td><td>This determines how many characters to indent to.</td></tr>
<tr><td>1</td><td>string</td><td>No</td><td>(one space)</td><td>This is the character used to indent with.</td></tr>
</table>

Template:
```smarty
{$articleTitle = 'NJ judge to rule on nude beach.\nSun or rain expected today, dark tonight.\nStatistics show that teen pregnancy drops off significantly after 25.'}

{$articleTitle}

{$articleTitle|indent}

{$articleTitle|indent:10}

{$articleTitle|indent:1:"\t"}
```

output:

    NJ judge to rule on nude beach.
    Sun or rain expected today, dark tonight.
    Statistics show that teen pregnancy drops off significantly after 25.
    
        NJ judge to rule on nude beach.
        Sun or rain expected today, dark tonight.
        Statistics show that teen pregnancy drops off significantly after 25.
    
              NJ judge to rule on nude beach.
              Sun or rain expected today, dark tonight.
              Statistics show that teen pregnancy drops off significantly after 25.
    
         NJ judge to rule on nude beach.
         Sun or rain expected today, dark tonight.
         Statistics show that teen pregnancy drops off significantly after 25.
    
see also [indent in PHP Smarty](https://www.smarty.net/docs/en/language.modifier.indent.tpl) documentation.