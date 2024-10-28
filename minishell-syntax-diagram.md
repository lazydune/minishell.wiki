# program

![program](https://github.com/user-attachments/assets/6a88ddb1-ad2a-4b60-ad20-1e12a2a08d46)

```
program ::= and_or?
```

# and_or

![and_or](https://github.com/user-attachments/assets/7b9671bc-3e71-4e55-b7e2-19efac16e611)

```
and_or ::= pipeline ( ( '&&' | '||' ) pipeline )*
```

referenced by:

* [program](#program)
* [subshell](#subshell)

# pipeline

![pipeline](https://github.com/user-attachments/assets/d0f3ec72-5f94-4ae1-bb30-d72b6763f665)

```
pipeline ::= command ( '|' command )*
```

referenced by:

* [and_or](#and_or)

# command

![command](https://github.com/user-attachments/assets/d2078c5e-e505-47a9-8d2b-1345d74ba6e5)

```
command ::= normal_command | subshell io_redirect*
```

referenced by:

* [pipeline](#pipeline)

# subshell

![subshell](https://github.com/user-attachments/assets/ad58d7f0-6f14-46fa-9b9c-d60f284c17cf)

```
subshell ::= '(' and_or ')'
```

referenced by:

* [command](#command)

# normal_command

![normal_command](https://github.com/user-attachments/assets/b51dd586-00d7-4b09-be07-87b36fc4eba4)

```
normal_command ::= ( io_redirect | 'WORD' )+
```

referenced by:

* [command](#command)

# io_redirect

![io_redirect](https://github.com/user-attachments/assets/1410a515-0f00-4920-ae9b-efaa2402db41)

```
io_redirect ::= ( '<' | '>' | '>>' | '<<' ) 'WORD'
```

referenced by:

* [command](#command)
* [normal_command](#normal_command)

# Raw data
Referenceにも書いてある[このリンク](https://www.bottlecaps.de/rr/ui)に以下のコードをコピペすると上記の画像を生成することができます。
<details><summary>code</summary>
<div>

```
program ::= and_or?

and_or ::= ( pipeline ( ( '&&' | '||' ) pipeline )* )

pipeline ::= ( command ( '|' command )* )

command ::= normal_command | subshell io_redirect+?

subshell ::= '(' and_or ')'

normal_command ::= (io_redirect | 'WORD')+

io_redirect ::= ( ( '<' | '>' | '>>' | '<<' ) 'WORD' )
```

</div>
</details>


# References
* [https://github.com/Wolframike/minishell/wiki/minishell-syntax-diagram](https://github.com/Wolframike/minishell/wiki/minishell-syntax-diagram)
* [https://github.com/harsssh/minishell/wiki/Railroad-Diagram](https://github.com/harsssh/minishell/wiki/Railroad-Diagram)
* [https://www.bottlecaps.de/rr/ui](https://www.bottlecaps.de/rr/ui)
* [https://pubs.opengroup.org/onlinepubs/9699919799/utilities/V3_chap02.html](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/V3_chap02.html)
