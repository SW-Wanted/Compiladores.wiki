# Gramática Sintática C Simplificada

Esta especificação define a gramática sintática livre de contexto para um subconjunto da linguagem C.
Consulte a [Tabela de Símbolos](https://github.com/SW-Wanted/Compiladores/wiki/Symbol-Table) para ver o conteúdo dos tokens.

```ebnf
<programa> ::= <lista_declaracoes_globais> TOKEN_EOF

<lista_declaracoes_globais> ::= <declaracao_global> <lista_declaracoes_globais>
                              | ε

<declaracao_global> ::= <diretiva>
                      | <declaracao_typedef>
                      | <declaracao_geral>
<diretiva> ::= TOKEN_HASH TOKEN_INCLUDE <corpo_include>
             | TOKEN_HASH TOKEN_DEFINE  TOKEN_IDENTIFIER <valor_define_opcional>

<corpo_include> ::= TOKEN_LT <nome_ficheiro> TOKEN_GT
                  | TOKEN_STRING_LITERAL

<nome_ficheiro> ::= TOKEN_IDENTIFIER <resto_nome_ficheiro>

<resto_nome_ficheiro> ::= TOKEN_SLASH TOKEN_IDENTIFIER <resto_nome_ficheiro>
                        | TOKEN_DOT   TOKEN_IDENTIFIER
                        | ε

<valor_define_opcional> ::= TOKEN_INT_LITERAL
                          | TOKEN_FLOAT_LITERAL
                          | TOKEN_STRING_LITERAL
                          | TOKEN_IDENTIFIER
                          | ε
<especificador_tipo> ::= TOKEN_INT
                       | TOKEN_FLOAT
                       | TOKEN_CHAR
                       | TOKEN_VOID
                       | TOKEN_DOUBLE
                       | TOKEN_LONG
                       | TOKEN_SHORT
                       | TOKEN_STRUCT <nome_ou_corpo_struct>
                       | TOKEN_UNION  <nome_ou_corpo_struct>
                       | TOKEN_IDENTIFIER <qualificador_tipo> <especificador_tipo>
                       | TOKEN_IDENTIFIER

(* Qualificadores aceites como prefixo de tipo:
   const | static | unsigned | signed | volatile | extern               *)
<qualificador_tipo> ::= (* só aplicável quando o lexema do TOKEN_IDENTIFIER
                           for um dos qualificadores listados acima *)

<nome_ou_corpo_struct> ::= TOKEN_IDENTIFIER <corpo_campos_opcional>
                         | <corpo_campos>

<corpo_campos_opcional> ::= <corpo_campos>
                          | ε

<corpo_campos> ::= TOKEN_LBRACE <lista_campos> TOKEN_RBRACE

<lista_campos> ::= <campo> <lista_campos>
                 | ε

<campo> ::= <especificador_tipo> <lista_declaradores_campo> TOKEN_SEMICOLON

<lista_declaradores_campo> ::= <declarador> <mais_declaradores_campo>

<mais_declaradores_campo> ::= TOKEN_COMMA <declarador> <mais_declaradores_campo>
                            | ε
<declaracao_typedef> ::= TOKEN_TYPEDEF <especificador_tipo> <declarador> TOKEN_SEMICOLON
<declaracao_geral> ::= <especificador_tipo> TOKEN_SEMICOLON
                     | <especificador_tipo> <declarador> <cauda_declaracao_geral>

<cauda_declaracao_geral> ::= TOKEN_LPAREN <parametros_opcionais> TOKEN_RPAREN <corpo_funcao>
                           | <inicializacao_opcional> <mais_declaradores> TOKEN_SEMICOLON

<corpo_funcao> ::= TOKEN_SEMICOLON
                 | <bloco_interno>
<declarador> ::= <asteriscos> TOKEN_IDENTIFIER <sufixo_array_opcional>

<asteriscos> ::= TOKEN_STAR <asteriscos>
               | ε

<sufixo_array_opcional> ::= TOKEN_LBRACKET <expressao_opcional_colchete> TOKEN_RBRACKET <sufixo_array_opcional>
                          | ε

<expressao_opcional_colchete> ::= <expressao>
                                | ε

<inicializacao_opcional> ::= TOKEN_ASSIGN <inicializador>
                           | ε

<inicializador> ::= TOKEN_LBRACE <corpo_inicializador_lista> TOKEN_RBRACE
                  | <expressao>

<corpo_inicializador_lista> ::=

<mais_declaradores> ::= TOKEN_COMMA <declarador> <inicializacao_opcional> <mais_declaradores>
                      | ε
<parametros_opcionais> ::= TOKEN_VOID
                         | <lista_parametros>
                         | ε

<lista_parametros> ::= <parametro> <mais_parametros>

<mais_parametros> ::= TOKEN_COMMA <parametro> <mais_parametros>
                    | ε

<parametro> ::= <especificador_tipo> <declarador>
              | <especificador_tipo>

<resto_parametro> ::= <declarador>
                    | ε
<bloco> ::= TOKEN_LBRACE <lista_itens_bloco> TOKEN_RBRACE

<bloco_interno> ::= TOKEN_LBRACE <lista_itens_bloco> TOKEN_RBRACE

<lista_itens_bloco> ::= <item_bloco> <lista_itens_bloco>
                      | ε

<item_bloco> ::= <declaracao_variavel_local>
               | <instrucao>

<declaracao_variavel_local> ::= <especificador_tipo> <declarador> <inicializacao_opcional> <mais_declaradores> TOKEN_SEMICOLON
<instrucao> ::= TOKEN_SEMICOLON
              | <instrucao_if>
              | <instrucao_while>
              | <instrucao_for>
              | <instrucao_do>
              | <instrucao_switch>
              | <instrucao_break>
              | <instrucao_continue>
              | <instrucao_return>
              | <bloco>
              | <instrucao_expressao>

<instrucao_expressao> ::= <expressao> TOKEN_SEMICOLON

<instrucao_if> ::= TOKEN_IF TOKEN_LPAREN <expressao> TOKEN_RPAREN <instrucao> <ramo_else_opcional>

<ramo_else_opcional> ::= TOKEN_ELSE <instrucao>
                       | ε

<instrucao_while> ::= TOKEN_WHILE TOKEN_LPAREN <expressao> TOKEN_RPAREN <instrucao>

<instrucao_do> ::= TOKEN_DO <instrucao> TOKEN_WHILE TOKEN_LPAREN <expressao> TOKEN_RPAREN TOKEN_SEMICOLON

<instrucao_for> ::= TOKEN_FOR TOKEN_LPAREN <init_for> <expressao_opcional> TOKEN_SEMICOLON <expressao_opcional> TOKEN_RPAREN <instrucao>

<init_for> ::= <declaracao_variavel_local>
             | <expressao_opcional> TOKEN_SEMICOLON

<instrucao_switch> ::= TOKEN_SWITCH TOKEN_LPAREN <expressao> TOKEN_RPAREN TOKEN_LBRACE <lista_cases> TOKEN_RBRACE

<lista_cases> ::= <case_item> <lista_cases>
                | ε

<case_item> ::= TOKEN_CASE <expressao> TOKEN_COLON <lista_itens_bloco>
              | TOKEN_DEFAULT TOKEN_COLON <lista_itens_bloco>

<instrucao_break>    ::= TOKEN_BREAK    TOKEN_SEMICOLON

<instrucao_continue> ::= TOKEN_CONTINUE TOKEN_SEMICOLON

<instrucao_return> ::= TOKEN_RETURN <expressao_opcional> TOKEN_SEMICOLON
<expressao> ::= <atribuicao>

<expressao_opcional> ::= <expressao>
                       | ε
<atribuicao> ::= <condicional> <atribuicao_r>

<atribuicao_r> ::= TOKEN_ASSIGN          <atribuicao>
                 | TOKEN_PLUS_ASSIGN     <atribuicao>
                 | TOKEN_MINUS_ASSIGN    <atribuicao>
                 | TOKEN_STAR_ASSIGN     <atribuicao>
                 | TOKEN_SLASH_ASSIGN    <atribuicao>
                 | TOKEN_PERCENT_ASSIGN  <atribuicao>
                 | TOKEN_AMP_ASSIGN      <atribuicao>
                 | TOKEN_PIPE_ASSIGN     <atribuicao>
                 | TOKEN_CARET_ASSIGN    <atribuicao>
                 | TOKEN_LSHIFT_ASSIGN   <atribuicao>
                 | TOKEN_RSHIFT_ASSIGN   <atribuicao>
                 | ε
<condicional> ::= <logico_ou> TOKEN_QUESTION <expressao> TOKEN_COLON <condicional>
                | <logico_ou>
<logico_ou> ::= <logico_e> <logico_ou_r>

<logico_ou_r> ::= TOKEN_OR <logico_e> <logico_ou_r>
                | ε
<logico_e> ::= <bitwise_ou> <logico_e_r>

<logico_e_r> ::= TOKEN_AND <bitwise_ou> <logico_e_r>
               | ε
<bitwise_ou> ::= <bitwise_xor> <bitwise_ou_r>

<bitwise_ou_r> ::= TOKEN_PIPE <bitwise_xor> <bitwise_ou_r>
                 | ε
<bitwise_xor> ::= <bitwise_e> <bitwise_xor_r>

<bitwise_xor_r> ::= TOKEN_CARET <bitwise_e> <bitwise_xor_r>
                  | ε
<bitwise_e> ::= <igualdade> <bitwise_e_r>

<bitwise_e_r> ::= TOKEN_AMP <igualdade> <bitwise_e_r>
                | ε
<igualdade> ::= <relacional> <igualdade_r>

<igualdade_r> ::= TOKEN_EQ  <relacional> <igualdade_r>
                | TOKEN_NEQ <relacional> <igualdade_r>
                | ε
<relacional> ::= <shift> <relacional_r>

<relacional_r> ::= TOKEN_LT  <shift> <relacional_r>
                 | TOKEN_GT  <shift> <relacional_r>
                 | TOKEN_LEQ <shift> <relacional_r>
                 | TOKEN_GEQ <shift> <relacional_r>
                 | ε
<shift> ::= <aditivo> <shift_r>

<shift_r> ::= TOKEN_LSHIFT <aditivo> <shift_r>
            | TOKEN_RSHIFT <aditivo> <shift_r>
            | ε
<aditivo> ::= <multiplicativo> <aditivo_r>

<aditivo_r> ::= TOKEN_PLUS  <multiplicativo> <aditivo_r>
              | TOKEN_MINUS <multiplicativo> <aditivo_r>
              | ε
<multiplicativo> ::= <unario> <multiplicativo_r>

<multiplicativo_r> ::= TOKEN_STAR    <unario> <multiplicativo_r>
                     | TOKEN_SLASH   <unario> <multiplicativo_r>
                     | TOKEN_PERCENT <unario> <multiplicativo_r>
                     | ε
<unario> ::= TOKEN_NOT        <unario>
           | TOKEN_MINUS      <unario>
           | TOKEN_AMP        <unario>
           | TOKEN_STAR       <unario>
           | TOKEN_PLUS_PLUS  <unario>
           | TOKEN_MINUS_MINUS <unario>
           | TOKEN_SIZEOF     <operando_sizeof>
           | TOKEN_LPAREN <especificador_tipo> TOKEN_RPAREN <unario>
           | <pos_fixo>

<operando_sizeof> ::= TOKEN_LPAREN <corpo_sizeof> TOKEN_RPAREN
                    | <unario>

<corpo_sizeof> ::=
<pos_fixo> ::= <primario> <pos_fixo_r>

<pos_fixo_r> ::= TOKEN_LBRACKET <expressao> TOKEN_RBRACKET <pos_fixo_r>
               | TOKEN_LPAREN   <argumentos_opcionais> TOKEN_RPAREN <pos_fixo_r>
               | TOKEN_DOT      TOKEN_IDENTIFIER <pos_fixo_r>
               | TOKEN_ARROW    TOKEN_IDENTIFIER <pos_fixo_r>
               | TOKEN_PLUS_PLUS   <pos_fixo_r>
               | TOKEN_MINUS_MINUS <pos_fixo_r>
               | ε
<primario> ::= TOKEN_IDENTIFIER
             | TOKEN_INT_LITERAL
             | TOKEN_FLOAT_LITERAL
             | TOKEN_CHAR_LITERAL
             | TOKEN_STRING_LITERAL
             | TOKEN_LPAREN <expressao> TOKEN_RPAREN
<argumentos_opcionais> ::= <lista_argumentos>
                         | ε

<lista_argumentos> ::= <expressao> <mais_argumentos>

<mais_argumentos> ::= TOKEN_COMMA <expressao> <mais_argumentos>
                    | ε
```
