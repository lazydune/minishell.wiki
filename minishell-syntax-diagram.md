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

![command](https://github.com/user-attachments/assets/f796b83b-f2bb-4393-a427-28a97b47e23d)

```
command  ::= io_redirect+ phrase?
           | phrase
           | '(' and_or ')' io_redirect*
```

referenced by:

* [pipeline](#pipeline)

# phrase

![phrase](https://github.com/user-attachments/assets/c6d3f11a-9706-47cc-a04d-15740dbf5852)

```
phrase   ::= 'WORD' ( io_redirect | 'WORD' )*
```

referenced by:

* [command](#command)

# io_redirect

![io_redirect](https://github.com/user-attachments/assets/1410a515-0f00-4920-ae9b-efaa2402db41)

```
io_redirect
         ::= ( '<' | '>' | '>>' | '<<' ) 'WORD'
```

referenced by:

* [command](#command)
* [phrase](#phrase)

# program_extended
バッカスナウア記法は再帰的に定義できる点が便利ですが、少し理解しにくいと感じたので一部展開した全体像も上げておきます。

![program_extended](https://github.com/user-attachments/assets/ba57b05c-ad25-43c0-a6b0-a9eabfe630fe)

```
program_extended
         ::= ( ( io_redirect+ ( 'WORD' ( io_redirect | 'WORD' )* )? | 'WORD' ( io_redirect | 'WORD' )* | '(' and_or ')' io_redirect* ) ( ( '|' | '&&' | '||' ) ( io_redirect+ ( 'WORD' ( io_redirect | 'WORD' )* )? | 'WORD' ( io_redirect | 'WORD' )* | '(' and_or ')' io_redirect* ) )* )?
```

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
    io_redirect+
    phrase?
    | phrase
    | ( '(' and_or ')' ) io_redirect+?
)

phrase ::= ( 'WORD' ( io_redirect | 'WORD' )* )

io_redirect ::= ( ( '<' | '>' | '>>' | '<<' ) 'WORD' )

program_extended ::=
(
    (
        io_redirect+
        ( 'WORD' ( io_redirect | 'WORD' )* )?
        | ( 'WORD' ( io_redirect | 'WORD' )* )
        | '(' and_or ')' io_redirect*
    )
    (
        ( '|' | '&&' | '||' )
        (
            io_redirect+
            ( 'WORD' ( io_redirect | 'WORD' )* )?
            |  ('WORD' ( io_redirect | 'WORD' )* )
            | '(' and_or ')' io_redirect*
        )
    )*
)?
```

</div>
</details>


# References
* [https://github.com/Wolframike/minishell/wiki/minishell-syntax-diagram](https://github.com/Wolframike/minishell/wiki/minishell-syntax-diagram)
* [https://github.com/harsssh/minishell/wiki/Railroad-Diagram](https://github.com/harsssh/minishell/wiki/Railroad-Diagram)
* [https://www.bottlecaps.de/rr/ui](https://www.bottlecaps.de/rr/ui)
* [https://pubs.opengroup.org/onlinepubs/9699919799/utilities/V3_chap02.html#tag_18_10](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/V3_chap02.html#tag_18_10)
