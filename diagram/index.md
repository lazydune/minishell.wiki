# program

![program](https://github.com/user-attachments/assets/3692fe46-4ad5-4059-9514-a79683d7fcd0)
![program](https://github.com/user-attachments/assets/6a88ddb1-ad2a-4b60-ad20-1e12a2a08d46)

```
program  ::= and_or?
```

# and_or

![and_or](https://github.com/user-attachments/assets/f0f97df3-81e5-4466-9b2c-36bb6a94df89)

```
and_or   ::= pipeline ( ( '&&' | '||' ) pipeline )*
```

referenced by:

* [command](#command)
* [program](#program)

# pipeline

![pipeline](https://github.com/user-attachments/assets/521b7c26-2514-4733-ae4c-570f9dac6aca)

```
pipeline ::= command ( '|' command )*
```

referenced by:

* [and_or](#and_or)

# command

![command](https://github.com/user-attachments/assets/32afb44d-e05a-41c9-8d71-dad6cb32dcfc)

```
command  ::= io_redirect+ phrase?
           | phrase
           | '(' and_or ')' io_redirect*
```

referenced by:

* [pipeline](#pipeline)

# phrase

![phrase](https://github.com/user-attachments/assets/fa3048f1-5fdf-413c-a850-e97866549754)

```
phrase   ::= 'WORD' ( io_redirect | 'WORD' )*
```

referenced by:

* [command](#command)

# io_redirect

![io_redirect](https://github.com/user-attachments/assets/3ee21b36-9f11-4e1e-bd50-cba778a2c604)

```
io_redirect
         ::= ( '<' | '>' | '>>' | '<<' ) 'WORD'
```

referenced by:

* [command](#command)
* [phrase](#phrase)

# program_extended

![program_extended](https://github.com/user-attachments/assets/43a76fad-a299-4652-b4f3-413c65118862)

```
program_extended
         ::= ( ( io_redirect+ ( 'WORD' ( io_redirect | 'WORD' )* )? | 'WORD' ( io_redirect | 'WORD' )* | '(' and_or ')' io_redirect* ) ( ( '|' | '&&' | '||' ) ( io_redirect+ ( 'WORD' ( io_redirect | 'WORD' )* )? | 'WORD' ( io_redirect | 'WORD' )* | '(' and_or ')' io_redirect* ) )* )?
```

# Raw data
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
