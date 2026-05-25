# 📚 Documentação do Compilador
## 📐 Especificações do Compilador

Nesta secção encontras a definição formal dos componentes estruturais do compilador:

* 📋 **[Symbol Table (Tabela de Símbolos)](https://github.com/SW-Wanted/Compiladores/wiki/Symbol-Table):** O dicionário oficial de tokens do compilador. Contém o mapeamento exato de todas as constantes de macro (ex: `TOKEN_INT`, `TOKEN_ASSIGN`), palavras reservadas, operadores, delimitadores e a estrutura de dados utilizada para o varrimento de lexemas.
* 📑 **[Syntactic Grammar (Gramática Sintática)](https://github.com/SW-Wanted/Compiladores/wiki/Syntactic-Grammar):** A especificação formal livre de contexto em formato EBNF. Define todas as produções estruturais do programa, regras de escopo local/global, declarações de funções e a árvore hierárquica de precedência de expressões para análise preditiva descendente LL(1).

---

## 📖 Referências

O desenho e a tokenização do nosso compilador alinham-se com as especificações industriais e as convenções clássicas da arquitetura do C moderno (padrões ANSI/Microsoft):

* 🔍 **[C Lexical Grammar (Microsoft Learn)](https://learn.microsoft.com/en-us/cpp/c-language/lexical-grammar?view=msvc-170):** Referência de padrões de tokenização utilizada como base para estruturar as expressões regulares de literais, identificadores e comentários do nosso analisador léxico.
* 🧠 **[Phrase Structure Grammar (Microsoft Learn)](https://learn.microsoft.com/en-us/cpp/c-language/phrase-structure-grammar?view=msvc-170):** Documentação de diagramas sintáticos e regras de derivação de blocos que serviram de fundação teórica para aplicar a nossa fatoração à esquerda e eliminação de recursão à esquerda.