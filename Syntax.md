
### Comments
```smarty
    {* this is comment *}
```

### Variables
```smarty
    {$foo = 'bar'}                    {* create/assign variable *}
    {$foo}
    {$foo|upper|replace:'B':'G'}      {* variable with modifiers *}`
```

Output =>

    bar
    GAR

see also [modifiers](https://github.com/umakantp/jsmart/wiki/Modifiers)

### Objects and arrays
```smarty
    {$person = [name=>[first=>'John'], age=>36]}  {* create object *}
    {$person.name.last = 'Doe'}                  {* add/set object property *}
    {$person['favorite gadget'] = 'iPad'}        {* object property name can have spaces *}
    I am {$person.name.first} {$person.name.last} and I like my {$person['favorite gadget']}

    {$days = ['Sun', 'Mon', 'Tue']}               {* create array *}
    {$days[] = 'Wed'}                           {* add to array *}

    Today is {$days[3]}
```

Output =>

    I am John Doe and I like my iPad
                
    Today is Wed

### Double-quoted strings

Variable names will be expanded in double-quoted strings. 

```smarty
    {$bar = "value of foo is '$foo'"}
    {$bar}
```

output =>

    value of foo is 'bar'

If a variable contain any other character than _[0-9a-zA-Z_]_, it must be surrounded by _backticks_.
```smarty
    {$foo = "`$person.name.first` has `$person['favorite gadget']`"} 
    {$foo}
```

output =>

    John has iPad

Any Smarty tag will also be expanded in double quotes. 
```smarty
    {$dayNames = "{foreach $days as $dayName} {$dayName@index+1}:'{$dayName|upper}'{if !$dayName@last},{/if} {/foreach}"} 
    Days of the week are: {$dayNames}
```

output =>

    Days of the week are:  1:'SUN',  2:'MON',  3:'TUE',  4:'WED'

### Functions
```smarty
    {function 'sayHello' to=''}
       Hello {$to}!
    {/function}

    {sayHello to="whole `'world'|replace:w:W`"}
```

Output =>

    Hello whole World!

Any Javascript function can be called
```js
    function hello(to) { return 'Hello '+to; }

    (new jSmart(...)).fetch({ 
        helloAgain: function(to){ return hello(to) + ' again'; } 
     });
```

in template =>
```smarty
     {hello('world')|replace:'world':'World'}
     {helloAgain('world')}
```

output =>

     Hello World
     Hello world again

see also [function](https://github.com/umakantp/jsmart/wiki/function)

### Javascript objects
```js
    Person = function() {
        this.name = {
            first: 'John',
            last: 'Doe'
        };
        this.age = 36;
    }

    Person.prototype.getName = function(nameType) {
        return nameType=='last' ? this.name.last : this.name.first;
    }

    (new jSmart(...)).fetch({ 
        human: new Person()
    });
```
in template =>
```smarty
    {$human->getName('first')} {$human->getName('last')} of age {$human->age}
```
output =>

    John Doe of age 36

### Operators

Operators in order of precedence, with the highest-precedence ones at the top. 

<table>
  <tr>
    <th>Operator</th><th>Alternates</th><th>Syntax Example</th><th>Meaning</th><th>JavaScript Equivalent</th>
  </tr>
  <tr><td>++ --</td><td> </td><td>++a b--</td><td>(pre/post)increment/decrement</td><td>++ --</td></tr> 
<tr><td>!</td><td>not</td><td>not a</td><td>negation (unary)</td><td>!</td></tr> 
<tr><td>* /</td><td> </td><td>a*b</td><td>multiply, divide</td><td>* /</td></tr> 
<tr><td>%</td><td>mod</td><td>a mod b</td><td>modulous</td><td>%</td></tr> 
<tr><td>+ -</td><td> </td><td>a+b-c</td><td>addition, subtraction</td><td>+ -</td></tr> 
<tr><td>&gt;</td><td>gt</td><td>a gt b</td><td>greater than</td><td>&gt;</td></tr> 
<tr><td>&lt;</td><td>lt</td><td>a lt b</td><td>less than</td><td>&lt;</td></tr> 
<tr><td>&gt;=</td><td>gte, ge</td><td>a ge b</td><td>greater than or equal</td><td>&gt;=</td></tr> 
<tr><td>&lt;=</td><td>lte, le</td><td>a le b</td><td>less than or equal</td><td>&lt;=</td></tr> 
<tr><td>==</td><td>eq</td><td>a eq b</td><td>equals</td><td>==</td></tr> 
<tr><td>!=</td><td>ne, neq</td><td>a neq b</td><td>not equals</td><td>!=</td></tr> 
<tr><td>=== !==</td><td> </td><td>a === b</td><td>check for identity</td><td>=== !==</td></tr> 
<tr><td>is not div by</td><td> </td><td>a is not div by 4</td><td>divisible by</td><td>a % b == 0</td></tr> 
<tr><td>is not even</td><td> </td><td>a is not even</td><td>not an even number (unary)</td><td>a % 2 == 0</td></tr> 
<tr><td>is not even by</td><td> </td><td>a is not even by b</td><td>grouping level not even</td><td>(a / b) % 2 == 0</td></tr> 
<tr><td>is not odd</td><td> </td><td>a is not odd</td><td>not an odd number (unary)</td><td>a % 2 != 0</td></tr> 
<tr><td>is not odd by</td><td> </td><td>a is not odd by b</td><td>not an odd grouping</td><td>(a / b) % 2 != 0</td></tr> 
<tr><td>&amp;&amp;</td><td>and</td><td>a &amp;&amp; b</td><td>true if both a and b are true</td><td>&amp;&amp;</td></tr> 
<tr><td> || </td><td>or</td><td>a||b</td><td>true if either a or b is true</td><td>||</td></tr> 
<tr><td>xor</td><td> </td><td>a xor b</td><td>exclusive or</td><td>(a||b) &amp;&amp; !(a&amp;&amp;b)</td></tr>
</table>

### Condition
```smarty
    {if $foo == 'bar'}
        bar
    {elseif $foo eq 'buh'}
        buh
    {else}
        smth else
    {/if}
```
see also [if](https://github.com/umakantp/jsmart/wiki/if)

### Iterate over arrays and objects

### [{foreach}](https://github.com/umakantp/jsmart/wiki/foreach)
```smarty
    {$colors = [red=>'#f00', green=>'#0f0', blue=>'#00f']}

    {foreach $colors as $name => $code}
        <p style='color:{$code}'>{$code@index}: {$name}</p>
    {foreachelse}
        no colors
    {/foreach}
```
output =>
```html
    <p style='color:#f00'>0: red</p>
    <p style='color:#0f0'>1: green</p>
    <p style='color:#00f'>2: blue</p>
```

### [{section}](https://github.com/umakantp/jsmart/wiki/section)
```smarty
    {$colorNames = [red,green,blue]}
    {$colorCodes = ['#f00','#0f0','#00f']}

    {section name='color' loop=$colorNames}
       <p style='color:{$colorCodes[color]}'>{$smarty.section.color.index}: {$colorNames[color]}</p>
    {sectionelse}
       no colors
    {/section}
```
output =>
```html
    <p style='color:#f00'>0: red</p>
    <p style='color:#0f0'>1: green</p>
    <p style='color:#00f'>2: blue</p>
```

### [{for}](https://github.com/umakantp/jsmart/wiki/for)
```smarty
    {for $i=0 to $colorNames|count-1}
        <p style='color:{$colorCodes[$i]}'>{$i}: {$colorNames[$i]}</p>
    {/for}
```
output=>
```html
    <p style='color:#f00'>0: red</p>
    <p style='color:#0f0'>1: green</p>
    <p style='color:#00f'>2: blue</p>
```
### while
```smarty
    {$j = $colorNames|count}
    {while --$j>=0}
        <p style='color:{$colorCodes[$j]}'>{$j}: {$colorNames[$j]}</p>
    {/while}
```
output =>
```html
    <p style='color:#00f'>2: blue</p>
    <p style='color:#0f0'>1: green</p>
    <p style='color:#f00'>0: red</p>
```
see also break, [continue](https://github.com/umakantp/jsmart/wiki/continue)

### Escape HTML
```smarty
    {$foo = '<b>bar</b>'}
    {setfilter escape}
        {$foo}
    {/setfilter}
```
output =>
```html
    &lt;b&gt;bar&lt;/b&gt;
```
see also [escape_html](https://github.com/umakantp/jsmart/wiki/escape_html)

### Filters
```smarty
    {$foo = 'b a r'}
    1: {$foo}

    {setfilter replace:' ':'_'|upper}    {* any modifier(s) or/and function(s) *}
        2: {$foo}
        3: {$foo nofilter}
    {/setfilter}
```
output =>

    1: b a r
    2: B_A_R
    3: b a r

see also [addDefaultModifier](https://github.com/umakantp/jsmart/wiki/addDefaultModifier), [registerFilter](https://github.com/umakantp/jsmart/wiki/registerFilter)

### Template inclusion

main:
```smarty
    this is main,
    {include incl}
```
incl:
```smarty
    this is included
    this is main,
```
output =>
```smarty
    this is included
```
see also [Include Templates](https://github.com/umakantp/jsmart/wiki/Include Templates), [include](https://github.com/umakantp/jsmart/wiki/include), [getTemplate](https://github.com/umakantp/jsmart/wiki/getTemplate)

### Template inheritance and overriding

parent:
```smarty
    Hello from {block hello}parent{/block}!
```
child:
```smarty
    {extends parent}
    {block hello}child{/block}
```
output =>

    Hello from child!

see also [Template inheritance](https://github.com/umakantp/jsmart/wiki/Template inheritance), [extends](https://github.com/umakantp/jsmart/wiki/extends), [block](https://github.com/umakantp/jsmart/wiki/block), [getTemplate](https://github.com/umakantp/jsmart/wiki/getTemplate)

### Default delimiters
```js
    jSmart.prototype.auto_literal = false;
    jSmart.prototype.left_delimiter = '<%=';
    jSmart.prototype.right_delimiter = '%>';
```
in template =>

    <%= $foo='bar' %>
    foo = <%= $foo %>

output =>

    foo = bar

see also [left_right_delimiter](https://github.com/umakantp/jsmart/wiki/left_right_delimiter), [auto_literal](https://github.com/umakantp/jsmart/wiki/auto_literal)
