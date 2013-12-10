This modifier uses Javascript port of PHP function strftime(). You can find one at [phpjs.org](http://phpjs.org/)

This formats a date and time into the given strftime() format. Dates can be passed to Smarty as unix timestamps, mysql timestamps or any string made up of month day year, parsable by php's strtotime(). 

<table>
<tr><th>Parameter Position </th><th> Required </th><th> Default </th><th> Description </th></tr> 
<tr><td>1</td><td>No</td><td>%b %e, %Y</td><td>This is the format for the outputted date.</td></tr>
<tr><td>2</td><td>No</td><td>n/a</td><td>This is the default date if the input is empty.</td></tr>
</table>

see also [date_format in PHP Smarty documentation](http://www.smarty.net/docs/en/language.modifier.date.format.tpl)