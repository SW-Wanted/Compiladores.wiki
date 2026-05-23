```ebnf
<programa> ::= <lista_global>

<lista_global> ::= <global> <lista_global>
                 | ε


<global> ::= <include>
           | <define>
           | <typedef_decl>
           | <declaracao_externa>



/* =======================
   PREPROCESSADOR
   ======================= */

<include> ::= "#include" HEADER_NAME

<define> ::= "#define" IDENTIFICADOR <macro_corpo> NEWLINE

<macro_opcional> ::= <macro_corpo>
                    | ε

<macro_corpo> ::= TOKEN <macro_corpo>
                | ε



/* =======================
   TIPOS
   ======================= */

<tipo> ::= "int"
         | "float"
         | "char"
         | "void"
         | TYPE_NAME
         | "struct" <struct_union_corpo>
         | "union" <struct_union_corpo>


<struct_union_corpo> ::= IDENTIFICADOR <corpo_opcional>
                       | <corpo_struct>

<corpo_opcional> ::= <corpo_struct>
                    | ε

<corpo_struct> ::= "{"
                    <lista_campos>
                   "}"

<lista_campos> ::= <campo> <lista_campos>
                 | ε

<campo> ::= <tipo>
            <lista_decl_campo>
            ";"

<lista_decl_campo> ::= <decl_campo>
                      <mais_decl_campo>

<mais_decl_campo> ::= ","
                      <decl_campo>
                      <mais_decl_campo>

                    | ε

<decl_campo> ::= <ponteiros>
                 IDENTIFICADOR
                 <array_opcional>



/* =======================
   TYPEDEF
   ======================= */

<typedef_decl> ::=
        "typedef"
        <tipo>
        <ponteiros>
        IDENTIFICADOR
        <array_opcional>
        ";"



/* =======================
   DECLARAÇÕES EXTERNAS
   ======================= */

<declaracao_externa> ::= <tipo>
                         <externa_resto>

<externa_resto> ::= ";"

                    | <ponteiros>
                      IDENTIFICADOR
                      <externa_cauda>


<externa_cauda> ::= "("
                     <parametros_opcional>
                    ")"
                    <bloco>

                  | <array_opcional>
                    <init_opcional>
                    <mais_declaradores>
                    ";"


<mais_declaradores> ::= ","
                        <ponteiros>
                        IDENTIFICADOR
                        <array_opcional>
                        <init_opcional>
                        <mais_declaradores>

                      | ε


<ponteiros> ::= "*"
                <ponteiros>

              | ε


<array_opcional> ::= "["
                      <expr_opcional>
                     "]"
                     <array_opcional>

                   | ε


<init_opcional> ::= "=" <expressao>
                   | ε



/* =======================
   PARÂMETROS
   ======================= */

<parametros_opcional> ::= "void"
                        | <lista_param>
                        | ε

<lista_param> ::= <param>
                  <mais_param>

<mais_param> ::= ","
                 <param>
                 <mais_param>

               | ε

<param> ::= <tipo>
            <param_resto>

<param_resto> ::= <ponteiros>
                  IDENTIFICADOR
                  <array_opcional>

                | ε



/***********************
 BLOCO
************************/

<bloco> ::= "{"
            <lista_bloco>
            "}"

<lista_bloco> ::= <item_bloco>
                  <lista_bloco>

                | ε

<item_bloco> ::= <decl_local>
               | <instrucao>



/***********************
 DECLARAÇÕES LOCAIS
************************/

<decl_local> ::= <tipo>
                 <ponteiros>
                 IDENTIFICADOR
                 <array_opcional>
                 <init_opcional>
                 <mais_declaradores>
                 ";"


/***********************
 INSTRUÇÕES
************************/

<instrucao> ::= <instrucao_aberta>
              | <instrucao_fechada>


<instrucao_fechada> ::=

      <cabeca_if>
      <instrucao_fechada>
      "else"
      <instrucao_fechada>

    | <cabeca_while>
      <instrucao_fechada>

    | "do"
      <instrucao_fechada>
      <cabeca_while>
      ";"

    | <cabeca_for>
      <instrucao_fechada>

    | <simples>

    | <bloco>

    | ";"


<instrucao_aberta> ::=

      <cabeca_if>
      <instrucao>

    | <cabeca_if>
      <instrucao_fechada>
      "else"
      <instrucao_aberta>

    | <cabeca_while>
      <instrucao_aberta>

    | <cabeca_for>
      <instrucao_aberta>



<cabeca_if> ::=
    "if"
    "("
    <expressao>
    ")"

<cabeca_while> ::=
    "while"
    "("
    <expressao>
    ")"


<cabeca_for> ::=
     "for"
     "("
     <for_init>
     ";"
     <expr_opcional>
     ";"
     <expr_opcional>
     ")"


<for_init> ::= <decl_local_for>
             | <expr_opcional>

<decl_local_for> ::=
      <tipo>
      <ponteiros>
      IDENTIFICADOR
      <init_opcional>


<simples> ::= <expr_stmt>
            | <switch>
            | <return>
            | <break>
            | <continue>


<expr_stmt> ::= <expressao>
                ";"

<return> ::= "return"
             <expr_opcional>
             ";"

<break> ::= "break" ";"

<continue> ::= "continue" ";"


<expr_opcional> ::= <expressao>
                   | ε



/* ======================
   SWITCH
   ====================== */

<switch> ::= "switch"
             "("
             <expressao>
             ")"
             "{"
             <cases>
             "}"


<cases> ::= <case>
            <cases>

          | ε

<case> ::= "case"
           <expressao_const>
           ":"
           <lista_case>

         | "default"
           ":"
           <lista_case>

<lista_case> ::= <instrucao>
                 <lista_case>

               | ε

<expressao_const> ::= <expressao>

/***********************
 EXPRESSÕES
************************/

<expressao> ::= <atrib>

<atrib> ::= <condicional>
            <atrib_r>

<atrib_r> ::= "=" <atrib>
            | "+=" <atrib>
            | "-=" <atrib>
            | "*=" <atrib>
            | "/=" <atrib>
            | "%=" <atrib>
            | "&=" <atrib>
            | "|=" <atrib>
            | "^=" <atrib>
            | "<<=" <atrib>
            | ">>=" <atrib>
            | ε


<condicional> ::= <ou_logico>
                  <cond_r>

<cond_r> ::= "?"
             <expressao>
             ":"
             <condicional>

           | ε


<ou_logico> ::= <e_logico>
                <ou_logico_r>

<ou_logico_r> ::= "||"
                  <e_logico>
                  <ou_logico_r>

                | ε


<e_logico> ::= <ou_bit>
               <e_logico_r>

<e_logico_r> ::= "&&"
                 <ou_bit>
                 <e_logico_r>

               | ε


<ou_bit> ::= <xor_bit>
             <ou_bit_r>

<ou_bit_r> ::= "|"
               <xor_bit>
               <ou_bit_r>

             | ε


<xor_bit> ::= <e_bit>
              <xor_bit_r>

<xor_bit_r> ::= "^"
                <e_bit>
                <xor_bit_r>

              | ε


<e_bit> ::= <igualdade>
            <e_bit_r>

<e_bit_r> ::= "&"
              <igualdade>
              <e_bit_r>

            | ε


<igualdade> ::= <relacional>
                <igualdade_r>

<igualdade_r> ::= "=="
                  <relacional>
                  <igualdade_r>

                | "!="
                  <relacional>
                  <igualdade_r>

                | ε


<relacional> ::= <shift>
                 <relacional_r>

<relacional_r> ::= "<"
                   <shift>
                   <relacional_r>

                 | ">"
                   <shift>
                   <relacional_r>

                 | "<="
                   <shift>
                   <relacional_r>

                 | ">="
                   <shift>
                   <relacional_r>

                 | ε


<shift> ::= <aditivo>
            <shift_r>

<shift_r> ::= "<<"
              <aditivo>
              <shift_r>

            | ">>"
              <aditivo>
              <shift_r>

            | ε


<aditivo> ::= <mult>
              <aditivo_r>

<aditivo_r> ::= "+"
                <mult>
                <aditivo_r>

              | "-"
                <mult>
                <aditivo_r>

              | ε


<mult> ::= <unario>
           <mult_r>

<mult_r> ::= "*"
             <unario>
             <mult_r>

           | "/"
             <unario>
             <mult_r>

           | "%"
             <unario>
             <mult_r>

           | ε


<unario> ::=
      "!"
      <unario>

    | "~"
      <unario>

    | "-"
      <unario>

    | "+"
      <unario>

    | "++"
      <unario>

    | "--"
      <unario>

    | "&"
      <unario>

    | "*"
      <unario>

    | "sizeof"
      <unario>

    | "("
      <tipo>
      ")"
      <unario>

    | <posfixo>


<posfixo> ::= <primario>
              <posfixo_r>


<posfixo_r> ::= "++" <posfixo_r>
              | "--" <posfixo_r>
              | "[" <expressao> "]" <posfixo_r>
              | "." IDENTIFICADOR <posfixo_r>
              | "->" IDENTIFICADOR <posfixo_r>
              | "(" <args_opcional> ")" <posfixo_r>
              | ε


<primario> ::= IDENTIFICADOR
             | INT_LITERAL
             | FLOAT_LITERAL
             | CHAR_LITERAL
             | STRING_LITERAL
             | "(" <expressao> ")"


<args_opcional> ::= <lista_args>
                   | ε


<lista_args> ::= <expressao>
                 <mais_args>

<mais_args> ::= ","
                <expressao>
                <mais_args>

              | ε
```