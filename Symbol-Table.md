# Tabela de Símbolos da Linguagem C Simplificada

## 1. Literais e Identificadores

| Token | Valor Numérico | Descrição Semântica / Padrão Aceite |
| --- | --- | --- |
| `TOKEN_IDENTIFIER` | `1` | ex: `main`, `x`, `count` |
| `TOKEN_INT_LITERAL` | `2` | ex: `10`, `42` |
| `TOKEN_FLOAT_LITERAL` | `3` | ex: `3.14` |
| `TOKEN_CHAR_LITERAL` | `4` | ex: `'a'`, `'\n'` |
| `TOKEN_STRING_LITERAL` | `5` | ex: `"hello"` |

---

## 2. Palavras Reservadas (Keywords Estáticas)

| Token | Valor Numérico | Lexema |
| --- | --- | --- |
| `TOKEN_INT` | `10` | `int` |
| `TOKEN_FLOAT` | `11` | `float` |
| `TOKEN_CHAR` | `12` | `char` |
| `TOKEN_VOID` | `13` | `void` |
| `TOKEN_IF` | `14` | `if` |
| `TOKEN_ELSE` | `15` | `else` |
| `TOKEN_WHILE` | `16` | `while` |
| `TOKEN_FOR` | `17` | `for` |
| `TOKEN_DO` | `18` | `do` |
| `TOKEN_RETURN` | `19` | `return` |
| `TOKEN_STRUCT` | `20` | `struct` |
| `TOKEN_TYPEDEF` | `21` | `typedef` |
| `TOKEN_DOUBLE` | `24` | `double` |
| `TOKEN_LONG` | `25` | `long` |
| `TOKEN_SHORT` | `26` | `short` |
| `TOKEN_UNION` | `28` | `union` |
| `TOKEN_SWITCH` | `29` | `switch` |
| `TOKEN_CASE` | `30` | `case` |
| `TOKEN_DEFAULT` | `31` | `default` |
| `TOKEN_BREAK` | `32` | `break` |
| `TOKEN_CONTINUE` | `33` | `continue` |
| `TOKEN_SIZEOF` | `34` | `sizeof` |

---

## 3. Diretivas de Pré-processamento

| Token | Valor Numérico | Lexema |
| --- | --- | --- |
| `TOKEN_INCLUDE` | `22` | `include` |
| `TOKEN_DEFINE` | `23` | `define` |

---

## 4. Operadores Aritméticos

| Token | Valor Numérico | Lexema | Descrição do Operador |
| --- | --- | --- | --- |
| `TOKEN_PLUS` | `40` | `+` | Adição aritmética |
| `TOKEN_MINUS` | `41` | `-` | Subtração aritmética |
| `TOKEN_STAR` | `42` | `*` | Multiplicação ou operador de desreferenciação de ponteiro |
| `TOKEN_SLASH` | `43` | `/` | Divisão aritmética inteira/real |
| `TOKEN_PERCENT` | `44` | `%` | Resto da divisão inteira (módulo) |
| `TOKEN_PLUS_PLUS` | `45` | `++` | Incremento unário pré-fixado ou pós-fixado |
| `TOKEN_MINUS_MINUS` | `46` | `--` | Decremento unário pré-fixado ou pós-fixado |
| `TOKEN_LSHIFT` | `47` | `<<` | Deslocamento de bits para a esquerda |
| `TOKEN_RSHIFT` | `48` | `>>` | Deslocamento de bits para a direita |
| `TOKEN_ARROW` | `49` | `->` | Acesso a membros de struct via ponteiro |

---

## 5. Operadores Relacionais

| Token | Valor Numérico | Lexema | Descrição do Operador |
| --- | --- | --- | --- |
| `TOKEN_EQ` | `50` | `==` | Comparação relacional de igualdade |
| `TOKEN_NEQ` | `51` | `!=` | Comparação relacional de diferença |
| `TOKEN_LT` | `52` | `<` | Comparação relacional: menor que |
| `TOKEN_GT` | `53` | `>` | Comparação relacional: maior que |
| `TOKEN_LEQ` | `54` | `<=` | Comparação relacional: menor ou igual a |
| `TOKEN_GEQ` | `55` | `>=` | Comparação relacional: maior ou igual a |

---

## 6. Operadores Lógicos e Bitwise

| Token | Valor Numérico | Lexema | Descrição do Operador |
| --- | --- | --- | --- |
| `TOKEN_AND` | `60` | `&&` | Conjunção lógica (E Booleano) |
| `TOKEN_OR` | `61` | `\|\|` | Disjunção lógica (OU Booleano) |
| `TOKEN_NOT` | `62` | `!` | Negação lógica unária |
| `TOKEN_PIPE` | `63` | `\|` | Operador bitwise OR |
| `TOKEN_CARET` | `64` | `^` | Operador bitwise XOR |

---

## 7. Operadores de Atribuição

| Token | Valor Numérico | Lexema | Descrição do Operador |
| --- | --- | --- | --- |
| `TOKEN_ASSIGN` | `70` | `=` | Atribuição de valor padrão |
| `TOKEN_PLUS_ASSIGN` | `71` | `+=` | Atribuição composta com adição |
| `TOKEN_MINUS_ASSIGN` | `72` | `-=` | Atribuição composta com subtração |
| `TOKEN_STAR_ASSIGN` | `73` | `*=` | Atribuição composta com multiplicação |
| `TOKEN_SLASH_ASSIGN` | `74` | `/=` | Atribuição composta com divisão |
| `TOKEN_PERCENT_ASSIGN` | `75` | `%=` | Atribuição composta com resto da divisão inteira |
| `TOKEN_AMP_ASSIGN` | `76` | `&=` | Atribuição composta com bitwise AND |
| `TOKEN_PIPE_ASSIGN` | `77` | `\|=` | Atribuição composta com bitwise OR |
| `TOKEN_CARET_ASSIGN` | `78` | `^=` | Atribuição composta com bitwise XOR |
| `TOKEN_LSHIFT_ASSIGN` | `79` | `<<=` | Atribuição composta com deslocamento à esquerda |
| `TOKEN_RSHIFT_ASSIGN` | `80` | `>>=` | Atribuição composta com deslocamento à direita |
| `TOKEN_QUESTION` | `81` | `?` | Operador ternário (parte condicional) |

---

## 8. Delimitadores, Pontuação e Estado Global

| Token | Valor Numérico | Lexema | Contexto de Utilização Sintática |
| --- | --- | --- | --- |
| `TOKEN_LPAREN` | `90` | `(` | Delimitador de expressões e parâmetros de funções |
| `TOKEN_RPAREN` | `91` | `)` | Fecho de expressões e parâmetros de funções |
| `TOKEN_LBRACE` | `92` | `{` | Abertura de blocos locais, corpos de funções, structs ou enums |
| `TOKEN_RBRACE` | `93` | `}` | Fecho de blocos locais, corpos de funções, structs ou enums |
| `TOKEN_LBRACKET` | `94` | `[` | Abertura de índice de arrays e vetores |
| `TOKEN_RBRACKET` | `95` | `]` | Fecho de índice de arrays e vetores |
| `TOKEN_SEMICOLON` | `96` | `;` | Terminador de instruções e declarações sintáticas |
| `TOKEN_COMMA` | `97` | `,` | Separador de argumentos, parâmetros ou declaradores |
| `TOKEN_DOT` | `98` | `.` | Acesso direto a membros de uma `struct` ou `union` |
| `TOKEN_COLON` | `99` | `:` | Delimitador de rótulos em blocos condicionais (`case`, `default`) |
| `TOKEN_HASH` | `100` | `#` | Caractere de controlo para diretivas do compilador |
| `TOKEN_AMP` | `101` | `&` | Operador unário de endereço em memória |
| `TOKEN_EOF` | `200` | *N/A* | Sinalizador de Fim de Ficheiro (End of File) |
| `TOKEN_UNKNOWN` | `201` | *N/A* | Caractere ou símbolo inválido rejeitado pelo autómato |
