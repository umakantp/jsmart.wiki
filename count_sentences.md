Used to count the number of sentences in a variable. A sentence being delimited by a dot, question- or exclamation-mark (.?!).

Template:
```smarty
{$articleTitle = 'Two Soviet Ships Collide - One Dies. Enraged Cow Injures Farmer with Axe.'}

{$articleTitle}
{$articleTitle|count_sentences}
```

output:

    Two Soviet Ships Collide - One Dies. Enraged Cow Injures Farmer with Axe.
    2

see also [count_sentences in PHP Smarty](https://www.smarty.net/docs/en/language.modifier.count.sentences.tpl) documentation.