{html_image} generates an HTML tag. The height and width are not printed if not supplied. 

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
<td>image URL</td>
</tr>
<tr>
<td>height</td>
<td>No</td>
<td>n/a</td>
<td>Height to display image</td>
</tr>
<tr>
<td>width</td>
<td>No</td>
<td>n/a</td>
<td>Width to display image</td>
</tr>
<tr>
<td>alt</td>
<td>No</td>
<td>n/a</td>
<td>Alternative description of the image</td>
</tr>
<tr>
<td>href</td>
<td>No</td>
<td>n/a</td>
<td>href value to link the image to</td>
</tr>
<tr>
<td>path_prefix</td>
<td>No</td>
<td>n/a</td>
<td>Prefix for output path</td>
</tr>
</tbody>
</table>


* href is the href value to link the image to. If link is supplied, an <a href="LINKVALUE"></a> tag is placed around the image tag. 

* path_prefix is an optional prefix string you can give the output path. This is useful if you want to supply a different server name for the image. 

* All parameters that are not in the list above are printed as name/value-pairs inside the created tag. 