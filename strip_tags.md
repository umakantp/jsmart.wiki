Strips out markup tags, basically anything between < and >.

<table>
<tr><th>Parameter Position </th><th> Type </th><th> Required </th><th> Default </th><th> Description </th></tr> 
<tr><td>1</td><td>bool</td><td>No</td><td>true</td><td>This determines whether the tags are replaced by ' ' or ''</td>
<tr><td>2</td><td>string</td><td>No</td><td>n/a</td><td>If any tag is to be excluded from stripping.</td></tr>
</table>

Template:
```smarty
{$articleTitle = 'Blind Woman Gets <font face="helvetica">NewKidney</font> from <i>Dad</i> she Hasn\'t Seen in <b>years</b>.'}

{$articleTitle}

{$articleTitle|strip_tags} {* same as {$articleTitle|strip_tags:true} *}

{$articleTitle|strip_tags:false}

{$articleTitle|strip_tags:false:'<i><b>'} {*Keep i and b tag and remove other tags.*}
```

output:
```
Blind Woman Gets <font face="helvetica">New Kidney</font> from <i>Dad</i> she Hasn't Seen in <b>years</b>.

Blind Woman Gets  New Kidney  from Dad she Hasn't Seen in  years .

Blind Woman Gets New Kidney from Dad she Hasn't Seen in years.

Blind Woman Gets New Kidney from <i>Dad</i> she Hasn't Seen in <b>years</b>.
```

see also [strip_tags in PHP Smarty](https://www.smarty.net/docs/en/language.modifier.strip.tags.tpl) documentation.