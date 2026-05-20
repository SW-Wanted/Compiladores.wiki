## Tabela de Símbolos da Linguagem C Simplificada

### 3. Mapeamento de Tokens da Tabela

Abaixo encontra-se a listagem de todas as constantes numéricas (`#define`), os seus respetivos identificadores de token e a descrição semântica do que representam na Tabela de Símbolos.

### 3.1. Literais e Identificadores

| Constante (`#define`) | Valor Numérico | Descrição Semântica / Padrão Aceite |
| --- | --- | --- |
| `TOKEN_IDENTIFIER` | `1` | Identificadores de variáveis, funções, structs e typedefs (ex: `main`, `x`, `count`) |
| `TOKEN_INT_LITERAL` | `2` | Constantes numéricas inteiras sem ponto decimal (ex: `10`, `42`) |
| `TOKEN_FLOAT_LITERAL` | `3` | Constantes numéricas reais de ponto flutuante (ex: `3.14`) |
| `TOKEN_CHAR_LITERAL` | `4` | Constante de caractere único delimitada por plicas (ex: `'a'`, `'\n'`) |
| `TOKEN_STRING_LITERAL` | `5` | Sequência de caracteres literais delimitada por aspas (ex: `"hello"`) |

### 3.2. Palavras Reservadas (Keywords Estáticas)

| Constante (`#define`) | Valor Numérico | Palavra-Chave Associada no Código |
| --- | --- | --- |
| `TOKEN_INT` | `10` | Tipo de dado primitivo: `int` |
| `TOKEN_FLOAT` | `11` | Tipo de dado primitivo: `float` |
| `TOKEN_CHAR` | `12` | Tipo de dado primitivo: `char` |
| `TOKEN_VOID` | `13` | Tipo de dado primitivo: `void` |
| `TOKEN_IF` | `14` | Comando de fluxo condicional: `if` |
| `TOKEN_ELSE` | `15` | Comando de fluxo condicional alternativo: `else` |
| `TOKEN_WHILE` | `16` | Estrutura de repetição: `while` |
| `TOKEN_FOR` | `17` | Estrutura de repetição preditiva: `for` |
| `TOKEN_DO` | `18` | Estrutura de repetição pós-validada: `do` |
| `TOKEN_RETURN` | `19` | Instrução de retorno de função: `return` |
| `TOKEN_STRUCT` | `20` | Definição de estrutura de dados composta: `struct` |
| `TOKEN_TYPEDEF` | `21` | Definição de pseudónimo ou novos tipos: `typedef` |

### 3.3. Diretivas de Pré-processamento

| Constante (`#define`) | Valor Numérico | Descrição Semântica / Comando |
| --- | --- | --- |
| `TOKEN_INCLUDE` | `22` | Diretiva de inclusão de ficheiros de cabeçalho (`#include`) |
| `TOKEN_DEFINE` | `23` | Diretiva de substituição de macro/constante (`#define`) |

### 3.4. Operadores Aritméticos, Relacionais e Lógicos

| Constante (`#define`) | Valor Numérico | Símbolo Gráfico Operacional | Descrição do Operador |
| --- | --- | --- | --- |
| `TOKEN_PLUS` | `30` | `+` | Adição aritmética |
| `TOKEN_MINUS` | `31` | `-` | Subtração aritmética |
| `TOKEN_STAR` | `32` | `*` | Multiplicação ou operador de desreferenciação de ponteiro |
| `TOKEN_SLASH` | `33` | `/` | Divisão aritmética inteira/real |
| `TOKEN_PERCENT` | `34` | `%` | Resto da divisão inteira (módulo) |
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

### 3.5. Delimitadores, Pontuação e Estado Global

| Constante (`#define`) | Valor Numérico | Símbolo Gráfico | Contexto de Utilização Sintática |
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