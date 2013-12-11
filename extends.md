{extends} tags are used in child templates in template inheritance for extending parent templates. 

* The {extends} tag must be on the first line of the template. 
* If a child template extends a parent template with the {extends} tag it may contain only [{block}](https://github.com/umakantp/jsmart/wiki/block) tags. Any other template content is ignored.

<table>
<tbody>
<tr>
<th> Attribute </th>
<th> Required </th>
<th> Default </th>
<th> Description </th>
</tr>
<tr>
<td>file</td>
<td>Yes</td>
<td>n/a</td>
<td>The name of the template file which is extended </td>
</tr>
</tbody>
</table>


see also [Template inheritance(extending) and overriding](https://github.com/umakantp/jsmart/wiki/Template-Inhertiance)  and [{block}](https://github.com/umakantp/jsmart/wiki/block)

