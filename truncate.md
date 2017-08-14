This truncates a variable to a character length, the default is 80. As an optional second parameter, you can specify a string of text to display at the end if the variable was truncated. The characters in the string are included with the original truncation length. By default, truncate will attempt to cut off at a word boundary. If you want to cut off at the exact character length, pass the optional third parameter of TRUE.

<table>
<tr><th>Parameter Position </th><th> Type </th><th> Required </th><th> Default </th><th> Description </th></tr> 
<tr><td>1</td><td>number</td><td>No</td><td>80</td><td>This determines how many characters to truncate to.</td></tr>
<tr><td>2</td><td>string</td><td>No</td><td>...</td><td>This is a text string that replaces the truncated text. Its length is included in the truncation length setting.</td></tr>
<tr><td>3</td><td>boolean</td><td>No</td><td>false</td><td>This determines whether or not to truncate at a word boundary with false, or at the exact character with true.</td></tr>
<tr><td>4</td><td>boolean</td><td>No</td><td>false</td><td>This determines whether the truncation happens at the end of the string with FALSE, or in the middle of the string with TRUE. Note that if this setting is TRUE, then word boundaries are ignored.</td></tr>
</table>

Template:
```smarty
{$articleTitle = 'Two Sisters Reunite after Eighteen Years at Checkout Counter.'}

{$articleTitle}
{$articleTitle|truncate}
{$articleTitle|truncate:30}
{$articleTitle|truncate:30:""}
{$articleTitle|truncate:30:"---"}
{$articleTitle|truncate:30:"":true}
{$articleTitle|truncate:30:"...":true}
{$articleTitle|truncate:30:'..':true:true}
```

output:

    Two Sisters Reunite after Eighteen Years at Checkout Counter.
    Two Sisters Reunite after Eighteen Years at Checkout Counter.
    Two Sisters Reunite after...
    Two Sisters Reunite after
    Two Sisters Reunite after---
    Two Sisters Reunite after Eigh
    Two Sisters Reunite after E...
    Two Sisters Re..ckout Counter.
    

see also [truncate in PHP Smarty](https://www.smarty.net/docs/en/language.modifier.truncate.tpl) documentation.