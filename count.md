Count all elements in an array or own properties in an object. 

<table>
<tr><th>Parameter Position </th><th> Required </th><th> Default </th><th> Description </th></tr> 
<tr><td>1</td><td>No</td><td>false</td><td>If this parameter is set to true, |count will recursively count all the elements of a multidimensional array/object.</td></tr>
</table>

```smarty
    {$a = ['a','b','c','d']}
    {$a|count}               //== 4

    {$person = [name=>[first=>'John',last=>'Doe'], age=>36]}
    {$person|count}          //== 2
    {$person|count:1}        //== 4
```