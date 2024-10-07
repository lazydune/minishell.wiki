# program

![program](https://github.com/user-attachments/assets/6a88ddb1-ad2a-4b60-ad20-1e12a2a08d46)

```
program  ::= and_or?
```

# and_or

![and_or](https://github.com/user-attachments/assets/7b9671bc-3e71-4e55-b7e2-19efac16e611)

```
and_or   ::= pipeline ( ( '&&' | '||' ) pipeline )*
```

referenced by:

* [command](#command)
* [program](#program)

# pipeline

![pipeline](https://github.com/user-attachments/assets/d0f3ec72-5f94-4ae1-bb30-d72b6763f665)

```
pipeline ::= command ( '|' command )*
```

referenced by:

* [and_or](#and_or)

# command

![command](https://github.com/user-attachments/assets/f86725c0-c7b1-4ac1-afb9-33859841d029)

```
command  ::= ( io_redirect | 'WORD' )+
           | '(' and_or ')' io_redirect*
```

referenced by:

* [pipeline](#pipeline)

# io_redirect

![io_redirect](https://github.com/user-attachments/assets/1410a515-0f00-4920-ae9b-efaa2402db41)

```
io_redirect
         ::= ( '<' | '>' | '>>' | '<<' ) 'WORD'
```

referenced by:

* [command](#command)
* [phrase](#phrase)

# Raw data
Referenceにも書いてある[このリンク](https://www.bottlecaps.de/rr/ui)に以下のコードをコピペすると上記の画像を生成することができます。
<details><summary>code</summary>
<div>

```
program ::= and_or?

and_or ::= ( pipeline ( ( '&&' | '||' ) pipeline )* )

pipeline ::= ( command ( '|' command )* )

command ::=
(
    (io_redirect | 'WORD')+
    | ( '(' and_or ')' ) io_redirect+?
)

io_redirect ::= ( ( '<' | '>' | '>>' | '<<' ) 'WORD' )
```

</div>
</details>


# References
* [https://github.com/Wolframike/minishell/wiki/minishell-syntax-diagram](https://github.com/Wolframike/minishell/wiki/minishell-syntax-diagram)
* [https://github.com/harsssh/minishell/wiki/Railroad-Diagram](https://github.com/harsssh/minishell/wiki/Railroad-Diagram)
* [https://www.bottlecaps.de/rr/ui](https://www.bottlecaps.de/rr/ui)
* [https://pubs.opengroup.org/onlinepubs/9699919799/utilities/V3_chap02.html#tag_18_10](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/V3_chap02.html#tag_18_10)
