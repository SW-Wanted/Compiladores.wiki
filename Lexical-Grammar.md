```ebnf
# 1. Definições Auxiliares

<LETRA>      ::= "a" | "b" | ... | "z" | "A" | "B" | ... | "Z" | "_"
<DIGITO>     ::= "0" | "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8" | "9"
<DIGITO_NZ>  ::= "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8" | "9"

<CARACTERE_STRING> ::= [^\x00-\x1F"\\] | <ESCAPE_SEQUENCE>
<CARACTERE_CHAR>   ::= [^\x00-\x1F'\\] | <ESCAPE_SEQUENCE>

<ESCAPE_SEQUENCE>  ::= "\\" ( "n" | "t" | "r" | "b" | "f" | "v" | "\\" | "'" | "\"" | "0" )

# 2. Gramática Lexical dos Tokens
# 2.1. Literais e Identificadores

TOKEN_INT_LITERAL    ::= "0" | <DIGITO_NZ> <DIGITO>*

TOKEN_FLOAT_LITERAL  ::= <DIGITO>+ "." <DIGITO>*
                       | "." <DIGITO>+

TOKEN_CHAR_LITERAL   ::= "'" <CARACTERE_CHAR> "'"

TOKEN_STRING_LITERAL ::= "\"" <CARACTERE_STRING>* "\""

TOKEN_IDENTIFIER     ::= <LETRA> ( <LETRA> | <DIGITO> )*

2.2. Palavras Reservadas (Keywords)
TOKEN_INT     ::= "int"
TOKEN_FLOAT   ::= "float"
TOKEN_CHAR    ::= "char"
TOKEN_VOID    ::= "void"
TOKEN_IF      ::= "if"
TOKEN_ELSE    ::= "else"
TOKEN_WHILE   ::= "while"
TOKEN_FOR     ::= "for"
TOKEN_DO      ::= "do"
TOKEN_RETURN  ::= "return"
TOKEN_STRUCT  ::= "struct"
TOKEN_TYPEDEF ::= "typedef"

2.3. Diretivas de Pré-processamento
TOKEN_INCLUDE ::= "#" [ \t]* "include"
TOKEN_DEFINE  ::= "#" [ \t]* "define"

2.4. Operadores Aritméticos, Relacionais e Lógicos
TOKEN_PLUS         ::= "+"
TOKEN_MINUS        ::= "-"
TOKEN_STAR         ::= "*"
TOKEN_SLASH        ::= "/"
TOKEN_PERCENT      ::= "%"

TOKEN_EQ           ::= "=="
TOKEN_NEQ          ::= "!="
TOKEN_LT           ::= "<"
TOKEN_GT           ::= ">"
TOKEN_LEQ          ::= "<="
TOKEN_GEQ          ::= ">="

TOKEN_AND          ::= "&&"
TOKEN_OR           ::= "||"
TOKEN_NOT          ::= "!"

TOKEN_ASSIGN       ::= "="
TOKEN_PLUS_ASSIGN  ::= "+="
TOKEN_MINUS_ASSIGN ::= "-="

2.5. Delimitadores e Pontuação
TOKEN_LPAREN    ::= "("
TOKEN_RPAREN    ::= ")"
TOKEN_LBRACE    ::= "{"
TOKEN_RBRACE    ::= "}"
TOKEN_LBRACKET  ::= "["
TOKEN_RBRACKET  ::= "]"
TOKEN_SEMICOLON ::= ";"
TOKEN_COMMA     ::= ","
TOKEN_DOT       ::= "."
TOKEN_COLON     ::= ":"
TOKEN_HASH      ::= "#"
TOKEN_AMP       ::= "&"

2.6. Estados Especiais
TOKEN_EOF       ::= /* Fim do buffer de entrada / Fim do ficheiro */
TOKEN_UNKNOWN   ::= . /* Qualquer caractere que não case com nenhuma das regras anteriores */

3. Elementos Descartáveis
<ESPACOS>             ::= ( " " | "\t" | "\r" | "\n" )+

<COMENTARIO_LINHA> ::= "//" [^\n]*

<COMENTARIO_BLOCO> ::= "/*" ( [^*] | "*" [^/] )* "*/"
```