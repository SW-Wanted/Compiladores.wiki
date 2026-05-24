## Gramática Sintática C Simplificada
Esta especificação define a gramática sintática livre de contexto para um subconjunto da linguagem C. 

```ebnf
<programa> ::= <lista_declaracoes_globais>

<lista_declaracoes_globais> ::= <declaracao_global> <lista_declaracoes_globais>
                              | ε

<declaracao_global> ::= <diretiva_include>
                      | <diretiva_define>
                      | <declaracao_typedef>
                      | <declaracao_geral>

<prefixo_include> ::= TOKEN_INCLUDE

<prefixo_define>  ::= TOKEN_DEFINE

<diretiva_include> ::= <prefixo_include> TOKEN_LT <nome_ficheiro> TOKEN_GT
                     | <prefixo_include> "\"" <nome_ficheiro> "\""

<nome_ficheiro> ::= <componente_caminho> <resto_nome_ficheiro>

<resto_nome_ficheiro> ::= TOKEN_SLASH <componente_caminho> <resto_nome_ficheiro>
                        | "." <extensao>

<componente_caminho> ::= <segmento_puro>
                       | TOKEN_DOT <ponto_opcional>

<ponto_opcional> ::= TOKEN_DOT
                   | ε

<segmento_puro> ::= <simbolo_identificador> <cauda_segmento_opcional>

<cauda_segmento_opcional> ::= <simbolo_identificador> <cauda_segmento_opcional>
                            | ε

<extensao> ::= "h"
             | "c"

<diretiva_define> ::= <prefixo_define> <identificador> <resto_define>

<resto_define> ::= <valor_define>
                 | ε

<valor_define> ::= <literal_inteiro>
                 | <literal_real>
                 | <literal_string>
                 | <identificador>

<especificador_tipo> ::= TOKEN_INT
                       | TOKEN_FLOAT
                       | TOKEN_CHAR
                       | TOKEN_VOID
                       | TOKEN_STRUCT <nome_ou_corpo_struct>
                       | "union"  <nome_ou_corpo_union>

<nome_ou_corpo_struct> ::= <identificador> <corpo_campos_opcional>
                         | <corpo_campos>

<nome_ou_corpo_union> ::= <identificador> <corpo_campos_opcional>
                        | <corpo_campos>

<corpo_campos_opcional> ::= <corpo_campos>
                          | ε

<corpo_campos> ::= "{" <lista_campos> "}"

<lista_campos> ::= <campo> <resto_lista_campos>

<resto_lista_campos> ::= <lista_campos>
                       | ε

<campo> ::= <especificador_tipo> <lista_declaradores_campo> TOKEN_SEMICOLON

<lista_declaradores_campo> ::= <asteriscos> <identificador> <sufixo_array_opcional> <mais_declaradores_campo>

<mais_declaradores_campo> ::= TOKEN_COMMA <asteriscos> <identificador> <sufixo_array_opcional> <mais_declaradores_campo>
                            | ε

<declaracao_typedef> ::= "typedef" <especificador_tipo> <asteriscos> <identificador> <sufixo_array_opcional> ";"

<declaracao_geral> ::= <especificador_tipo> <resto_declaracao_geral>

<resto_declaracao_geral> ::= TOKEN_SEMICOLON
                           | <asteriscos> <identificador> <cauda_declaracao_geral>

<cauda_declaracao_geral> ::= TOKEN_LPAREN <parametros_opcionais> TOKEN_RPAREN <bloco>
                           | <sufixo_array_opcional> <inicializacao_opcional> <mais_declaradores> ";"

<asteriscos> ::= TOKEN_STAR <asteriscos>
               | ε

<sufixo_array_opcional> ::= TOKEN_LBRACKET <expressao> TOKEN_RBRACKET <sufixo_array_opcional>
                          | ε

<inicializacao_opcional> ::= TOKEN_ASSIGN <expressao>
                           | ε

<mais_declaradores> ::= TOKEN_COMMA <asteriscos> <identificador> <sufixo_array_opcional> <inicializacao_opcional> <mais_declaradores>
                      | ε

<parametros_opcionais> ::= TOKEN_VOID
                         | <lista_parametros>
                         | ε

<lista_parametros> ::= <parametro> <mais_parametros>

<mais_parametros> ::= TOKEN_COMMA <parametro> <mais_parametros>
                    | ε

<parametro> ::= <especificador_tipo> <resto_parametro>

<resto_parametro> ::= <asteriscos> <identificador> <sufixo_array_opcional>
                    | ε

<bloco> ::= TOKEN_LBRACE <lista_itens_bloco> TOKEN_RBRACE

<lista_itens_bloco> ::= <item_bloco> <lista_itens_bloco>
                      | ε

<item_bloco> ::= <declaracao_variavel_local>
               | <instrucao>

<declaracao_variavel_local> ::= <especificador_tipo> <asteriscos> <identificador> <sufixo_array_opcional> <inicializacao_opcional> <mais_declaradores> TOKEN_SEMICOLON

<instrucao> ::= <instrucao_simples>
              | <instrucao_if>
              | <bloco>
              | TOKEN_SEMICOLON

<instrucao_simples> ::= <instrucao_expressao>
                      | <instrucao_switch>
                      | <instrucao_return>
                      | <instrucao_break>
                      | <instrucao_continue>

<instrucao_expressao> ::= <expressao> TOKEN_SEMICOLON

<cabeca_if>     ::= "if" TOKEN_LPAREN <expressao> TOKEN_RPAREN
<cabeca_while>  ::= "while" TOKEN_LPAREN <expressao> TOKEN_RPAREN
<cabeca_for>    ::= "for" TOKEN_LPAREN <expressao_opcional> TOKEN_SEMICOLON <expressao_opcional> TOKEN_SEMICOLON <expressao_opcional> TOKEN_RPAREN
<cabeca_switch> ::= "switch" TOKEN_LPAREN <expressao> TOKEN_RPAREN

<instrucao_if> ::= <instrucao_aberta>
                 | <instrucao_fechada>

<instrucao_fechada> ::= <cabeca_if> <instrucao_fechada> TOKEN_ELSE <instrucao_fechada>
                      | <cabeca_while> <instrucao_fechada>
                      | "do" <instrucao_fechada> <cabeca_while> TOKEN_SEMICOLON
                      | <cabeca_for> <instrucao_fechada>
                      | <instrucao_simples>
                      | <bloco>
                      | TOKEN_SEMICOLON

<instrucao_aberta> ::= <cabeca_if> <instrucao>
                     | <cabeca_if> <instrucao_fechada> "else" <instrucao_aberta>
                     | <cabeca_while> <instrucao_aberta>
                     | <cabeca_for> <instrucao_aberta>

<expressao_opcional> ::= <expressao>
                       | ε

<instrucao_switch> ::= <cabeca_switch> "{" <lista_cases> "}"

<lista_cases> ::= <case_item> <lista_cases>
                | ε

<case_item> ::= "case" <literal_inteiro> ":" <lista_instrucoes_case>
              | "default" ":" <lista_instrucoes_case>

<lista_instrucoes_case> ::= <instrucao> <lista_instrucoes_case>
                          | ε

<instrucao_return> ::= "return" <expressao_opcional> ";"

<instrucao_break> ::= "break" ";"

<instrucao_continue> ::= "continue" ";"

<expressao> ::= <atribuicao>

<atribuicao> ::= <logico_ou> <atribuicao_r>

<atribuicao_r> ::= "="  <atribuicao>
                 | "+=" <atribuicao>
                 | "-=" <atribuicao>
                 | "*=" <atribuicao>
                 | "/=" <atribuicao>
                 | "%=" <atribuicao>
                 | ε

<logico_ou> ::= <logico_e> <logico_ou_r>

<logico_ou_r> ::= "||" <logico_e> <logico_ou_r>
                | ε

<logico_e> ::= <igualdade> <logico_e_r>

<logico_e_r> ::= "&&" <igualdade> <logico_e_r>
               | ε

<igualdade> ::= <relacional> <igualdade_r>

<igualdade_r> ::= "==" <relacional> <igualdade_r>
                | "!=" <relacional> <igualdade_r>
                | ε

<relacional> ::= <aditivo> <relacional_r>

<relacional_r> ::= "<"  <aditivo> <relacional_r>
                 | ">"  <aditivo> <relacional_r>
                 | "<=" <aditivo> <relacional_r>
                 | ">=" <aditivo> <relacional_r>
                 | ε

<aditivo> ::= <multiplicativo> <aditivo_r>

<aditivo_r> ::= "+" <multiplicativo> <aditivo_r>
              | "-" <multiplicativo> <aditivo_r>
              | ε

<multiplicativo> ::= <unario> <multiplicativo_r>

<multiplicativo_r> ::= "*" <unario> <multiplicativo_r>
                     | "/" <unario> <multiplicativo_r>
                     | "%" <unario> <multiplicativo_r>
                     | ε

<unario> ::= "!"  <unario>
           | "-"  <unario>
           | "++" <unario>
           | "--" <unario>
           | "&"  <unario>
           | "*"  <unario>
           | <pos_fixo>

<pos_fixo> ::= <primario> <pos_fixo_r>

<pos_fixo_r> ::= "++" <pos_fixo_r>
               | "--" <pos_fixo_r>
               | "[" <expressao> "]" <pos_fixo_r>
               | "." <identificador> <pos_fixo_r>
               | "->" <identificador> <pos_fixo_r>
               | "(" <argumentos_opcionais> TOKEN_RPAREN <pos_fixo_r>
               | ε

<primario> ::= <identificador>
             | <literal_inteiro>
             | <literal_real>
             | <literal_char>
             | <literal_string>
             | "(" <expressao> TOKEN_RPAREN

<argumentos_opcionais> ::= <lista_argumentos>
                         | ε

<lista_argumentos> ::= <expressao> <mais_argumentos>

<mais_argumentos> ::= "," <expressao> <mais_argumentos>
                    | ε

<literal_inteiro> ::= <digito> <resto_literal_inteiro>

<resto_literal_inteiro> ::= <literal_inteiro>
                          | ε

<literal_real> ::= <literal_inteiro> "." <literal_inteiro>

<literal_char> ::= "'" <caractere> "'"

<literal_string> ::= "\"" <lista_caracteres> "\""

<lista_caracteres> ::= <caractere> <lista_caracteres>
                     | ε

<caractere> ::= <letra>
              | <digito>
              | <simbolo>
              | <escape>

<simbolo> ::= " " | "!" | "#" | "$" | "%" | "&" | "(" | ")" | "*" | "+"
            | "," | "-" | "." | "/" | ":" | ";" | "<" | "=" | ">" | "?"
            | "@" | "[" | "]" | "^" | "_" | "`" | "{" | "|" | "}" | "~"

<escape> ::= "\" "n"
           | "\" "t"
           | "\" "r"
           | "\" "0"
           | "\" "\\"
           | "\" "'"
           | "\" "\""

<identificador> ::= <inicio_identificador> <cauda_identificador_opcional>

<cauda_identificador_opcional> ::= <cauda_identificador>
                                 | ε

<inicio_identificador> ::= <letra>
                         | "_"

<cauda_identificador> ::= <simbolo_identificador> <cauda_identificador_opcional>

<simbolo_identificador> ::= <letra>
                          | <digito>
                          | "_"

<letra_ou_digito> ::= <letra>
                    | <digito>

<letra> ::= <letra_minuscula>
          | <letra_maiuscula>

<letra_minuscula> ::= "a" | "b" | "c" | "d" | "e" | "f" | "g" | "h" | "i" | "j"
                    | "k" | "l" | "m" | "n" | "o" | "p" | "q" | "r" | "s" | "t"
                    | "u" | "v" | "w" | "x" | "y" | "z"

<letra_maiuscula> ::= "A" | "B" | "C" | "D" | "E" | "F" | "G" | "H" | "I" | "J"
                    | "K" | "L" | "M" | "N" | "O" | "P" | "Q" | "R" | "S" | "T"
                    | "U" | "V" | "W" | "X" | "Y" | "Z"

<digito> ::= "0" | "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8" | "9"
```