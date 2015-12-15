
# node-xsyn
## Extensible syntax for node
(or: A DSL package for node)

This project provides the possibility to define new languages (DSLs) by means of context-free grammars. Node-xsyn works similarly as some well-known tools lex/yacc/bison by allowing to attach processing rules to each of the grammar production rules. Node-xsyn uses the LALR(1) method to generate a parser and is fully integrated into the node module system; language parsers can be compiled into node modules and re-used as needed.

* [[Getting started|Getting-Started]]
* [[Lexical Analysis|Lexical-Analysis]]
* [[Hello World Example|Hello-World-Example]]
* [[Writing grammar files]]
* Examples
  * [[Simple Expression language]]


