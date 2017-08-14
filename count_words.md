Used to count the number of words in a variable.

Template:
```smarty
{$articleTitle = 'Dealers Will Hear Car Talk at Noon.'}

{$articleTitle}
{$articleTitle|count_words}
```

output:

    Dealers Will Hear Car Talk at Noon.
    7

see also [count_words in PHP Smarty](https://www.smarty.net/docs/en/language.modifier.count.words.tpl) documentation.