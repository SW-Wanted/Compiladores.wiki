## Tabela de Símbolos da Linguagem C Simplificada

### 1. Literais e Identificadores

| Token | Valor Numérico | Descrição Semântica / Padrão Aceite |
| --- | --- | --- |
| `TOKEN_IDENTIFIER` | `1` | ex: `main`, `x`, `count` |
| `TOKEN_INT_LITERAL` | `2` | ex: `10`, `42` |
| `TOKEN_FLOAT_LITERAL` | `3` | ex: `3.14` |
| `TOKEN_CHAR_LITERAL` | `4` | ex: `'a'`, `'\n'` |
| `TOKEN_STRING_LITERAL` | `5` |ex: `"hello"` |

### 2. Palavras Reservadas (Keywords Estáticas)

| Token | Valor Numérico | Lexema |
| --- | --- | --- |
| `TOKEN_INT` | `10` | `int` |
| `TOKEN_FLOAT` | `11` |`float` |
| `TOKEN_CHAR` | `12` | `char` |
| `TOKEN_VOID` | `13` | `void` |
| `TOKEN_IF` | `14` | `if` |
| `TOKEN_ELSE` | `15` | `else` |
| `TOKEN_WHILE` | `16` | `while` |
| `TOKEN_FOR` | `17` | `for` |
| `TOKEN_DO` | `18` | `do` |
| `TOKEN_RETURN` | `19` | `return` |
| `TOKEN_STRUCT` | `20` | `struct` |
| `TOKEN_TYPEDEF` | `21` |`typedef` |

### 3. Diretivas de Pré-processamento

| Token | Valor Numérico | Lexema|
| --- | --- | --- |
| `TOKEN_INCLUDE` | `22` | `include` |
| `TOKEN_DEFINE` | `23` | `define` |

### 4. Operadores Aritméticos, Relacionais e Lógicos

| Token | Valor Numérico | Lexema| Descrição do Operador |
| --- | --- | --- | --- |
| `TOKEN_PLUS` | `30` | `+` | Adição aritmética |
| `TOKEN_MINUS` | `31` | `-` | Subtração aritmética |
| `TOKEN_STAR` | `32` | `*` | Multiplicação ou operador de desreferenciação de ponteiro |
| `TOKEN_SLASH` | `33` | `/` | Divisão aritmética inteira/real |
| `TOKEN_PERCENT` | `34` | `%` | Resto da divisão inteira (módulo) |
| `TOKEN_PLUS_PLUS` | `35` | `++` | Incremento unário pré-fixado ou pós-fixado |
| `TOKEN_MINUS_MINUS` | `36` | `--` | Decremento unário pré-fixado ou pós-fixado |
| `TOKEN_EQ` | `40` | `==` | Comparação relacional de igualdade |
| `TOKEN_NEQ` | `41` | `!=` | Comparação relacional de diferença |
| `TOKEN_LT` | `42` | `<` | Comparação relacional: menor que |
| `TOKEN_GT` | `43` | `>` | Comparação relacional: maior que |
| `TOKEN_LEQ` | `44` | `<=` | Comparação relacional: menor ou igual a |
| `TOKEN_GEQ` | `45` | `>=` | Comparação relacional: maior ou igual a |
| `TOKEN_AND` | `50` | `&&` | Conjunção lógica (E Booleano) |
| `TOKEN_OR` | `51` | || | Disjunção lógica (ou Booleano) |
| `TOKEN_NOT` | `52` | `!` | Negação lógica unária |
| `TOKEN_ASSIGN` | `60` | `=` | Atribuição de valor padrão |
| `TOKEN_PLUS_ASSIGN` | `61` | `+=` | Atribuição composta com adição |
| `TOKEN_MINUS_ASSIGN` | `62` | `-=` | Atribuição composta com subtração |
| `TOKEN_STAR_ASSIGN` | `63` | `*=` | Atribuição composta com multiplicação |
| `TOKEN_SLASH_ASSIGN` | `64` | `/=` | Atribuição composta com divisão |
| `TOKEN_PERCENT_ASSIGN` | `65` | `%=` | Atribuição composta com resto da divisão inteira |

### 5. Delimitadores, Pontuação e Estado Global

| Token | Valor Numérico | Lexema | Contexto de Utilização Sintática |
| --- | --- | --- | --- |
| `TOKEN_LPAREN` | `70` | `(` | Delimitador de expressões e parâmetros de funções |
| `TOKEN_RPAREN` | `71` | `)` | Fecho de expressões e parâmetros de funções |
| `TOKEN_LBRACE` | `72` | `{` | Abertura de blocos locais, corpos de funções, structs ou enums |
| `TOKEN_RBRACE` | `73` | `}` | Fecho de blocos locais, corpos de funções, structs ou enums |
| `TOKEN_LBRACKET` | `74` | `[` | Abertura de índice de arrays e vetores |
| `TOKEN_RBRACKET` | `75` | `]` | Fecho de índice de arrays e vetores |
| `TOKEN_SEMICOLON` | `76` | `;` | Terminador de instruções e declarações sintáticas |
| `TOKEN_COMMA` | `77` | `,` | Separador de argumentos, parâmetros ou declaradores |
| `TOKEN_DOT` | `78` | `.` | Acesso direto a membros de uma `struct` ou `union` |
| `TOKEN_COLON` | `79` | `:` | Delimitador de rótulos em blocos condicionais (`case`, `default`) |
| `TOKEN_HASH` | `80` | `#` | Caractere de controlo para diretivas do compilador |
| `TOKEN_AMP` | `81` | `&` | Operador unário de endereço em memória |
| `TOKEN_EOF` | `99` | *N/A* | Sinalizador de Fim de Ficheiro (End of File) |
| `TOKEN_UNKNOWN` | `100` | *N/A* | Caractere ou símbolo inválido rejeitado pelo autómato |