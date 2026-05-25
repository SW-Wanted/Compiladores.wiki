# 📚 Documentação

Bem-vindo à central de especificações formais do nosso compilador! 🚀 Esta secção reúne toda a fundamentação teórica e as regras sintáticas que governam o subconjunto da linguagem **C-Simplificado**, servindo como o manual de orientação para o desenvolvimento do `parser.c` e do `lexer.c`. 🛠️

---

## 📐 Gramática do Compilador

Nesta página encontras a definição formal da nossa gramática livre de contexto, fatorada e estruturada para análise preditiva descendente:

* 📑 **[C Grammar (Gramática Sintática)](https://github.com/SW-Wanted/Compiladores/wiki/Syntactic-Grammar):** Especificação completa em formato EBNF contendo todas as produções de programas, declarações, instruções de fluxo de controlo (`if`, `for`, `while`) e a árvore de precedência de expressões.

---

## 📖 Referências Teóricas e Padrões
O desenho do nosso compilador alinha-se com as especificações industriais e os padrões clássicos da arquitetura do C da Microsoft e da norma ANSI:
* 🔍 **[C Lexical Grammar (Microsoft Learn)](https://learn.microsoft.com/en-us/cpp/c-language/lexical-grammar?view=msvc-170):** Padrão de tokenização utilizado como base para mapear literais, identificadores, palavras reservadas e os operadores do nosso analisador léxico.
* 🧠 **[Phrase Structure Grammar (Microsoft Learn)](https://learn.microsoft.com/en-us/cpp/c-language/phrase-structure-grammar?view=msvc-170):** Referência de diagramas sintáticos e regras de derivação de frases estruturais que serviram de fundação para a nossa fatoração à esquerda.