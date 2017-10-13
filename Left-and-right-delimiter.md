### jSmart.prototype.ldelim / jSmart.prototype.rdelim

You can change default delimiters _{_ and _}_ assigning **jSmart.prototype.ldelim** and **jSmart.prototype.rdelim**

    <script>

        jSmart.prototype.ldelim = '<!--{';
        jSmart.prototype.rdelim = '}-->';

        var tpl = new jSmart('{$foo}:<!--{$foo}-->', {ldelim: '<!--{', rdelim: '}-->'}); //Or they can be passed locally and they would override delimiters passed by prototype.

        tpl.fetch({foo:'bar'});  //will return '{$foo}:bar'

    script>

see also [Escaping Smarty Parsing in PHP Smarty documentation](http://www.smarty.net/docs/en/language.escaping.tpl) and [jSmart.prototype.auto_literal](https://github.com/umakantp/jsmart/wiki/auto_literal) 