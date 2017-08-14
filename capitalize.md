Capitalizes the first letter of all words in a variable. This is similar to the PHP [ucwords()] (http://php.net/ucwords) function.

<table>
<tr><th>Parameter Position </th><th> Type </th><th> Required </th><th> Default </th><th> Description </th></tr> 
<tr><td>1</td><td>boolean</td><td>No</td><td>false</td><td>This determines whether or not words with digits will be uppercased</td></tr>
<tr><td>2</td><td>boolean</td><td>No</td><td>false</td><td>This determines whether or not Capital letters within words should be lowercased, e.g. "aAa" to "Aaa"</td></tr>
</table>

```smarty
{$articleTitle = 'next x-men film, x3, delayed.'}

{$articleTitle}                     // next x-men film, x3, delayed.
{$articleTitle|capitalize}          // Next X-Men Film, x3, Delayed.
{$articleTitle|capitalize:true}     // Next X-Men Film, X3, Delayed.
```