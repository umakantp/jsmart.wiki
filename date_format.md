This formats a date and time into the given [strftime()](http://php.net/strftime) format. Dates can be passed to Smarty as unix [timestamps](http://php.net/function.time), [DateTime objects](http://php.net/class.DateTime), mysql timestamps or any string made up of month day year, parsable by php's [strtotime()](http://php.net/strtotime). Designers can then use _date_format_ to have complete control of the formatting of the date. If the date passed to _date_format_ is empty and a second parameter is passed, that will be used as the date to format.

This modifier uses JavaScript port of PHP function strftime() and strtotime(). You can find them at [phpjs.org](http://phpjs.org/)

This formats a date and time into the given strftime() format. Dates can be passed to Smarty as unix timestamps, mysql timestamps or any string made up of month day year, parsable by php's strtotime(). If you pass string made up of month date year, then it makes use of JavaScript port of PHP function strtotime().

<table>
<tr><th>Parameter Position </th><th> Type</th><th> Required </th><th> Default </th><th> Description </th></tr> 
<tr><td>1</td><td>string</td><td>No</td><td>%b %e, %Y</td><td>This is the format for the outputted date.</td></tr>
<tr><td>2</td><td>string</td><td>No</td><td>n/a</td><td>This is the default date if the input is empty.</td></tr>
</table>

see also [date_format in PHP Smarty documentation](http://www.smarty.net/docs/en/language.modifier.date.format.tpl)