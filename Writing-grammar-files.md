## Writing Grammar Files

In node-xsyn, grammar files are the most common way of defining the syntax and semantic actions of a language. By conventions they use the suffix ".gra"; however this is not required and often other names are used especially when the grammar file is also serving as its own documentation (see [[Literate Programming]] feature).

The general structure of a grammar file is as follows:

---
_options_

_header code_

_grammar rules_

_footer code_

---
Except the _grammar rules_, the other parts are optional; we will cover them later.

### Lexical Conventions

In node-xsyn, there is no separate definition of a "lexer" as it is done in other approaches like ANTLR or Lex/Yacc. The reason for this is that experience has shown that the vast majority of languages anyway uses the same kind of basic lexical definitions: Identifiers, Numbers, Symbols, Parenthesis, Strings. Node-xsyn has builtin lexical definitions for all of those categories; this makes defining a language much easier. The small price to pay is that languages using non-standard token definitions cannot be defined in this framework at this point in time.

The following are the predefined token definitions that can be used in the grammar as part of a right-hand-side of a production rule:

| Notation | Description|Semantic Value|Examples|
|----------|------------|--------------|--------|
|ident| An identifier consisting of letters and numbers and the underscore '_' symbol; cannot start with a number.| The string representation of the identifier|`foo` `bar47` `b_z`|
|number|Decimal number including floating point numbers|the numeric value|`123` `3.1415`|
|string|An arbitrary sequence of characters (excluding line-breaks) enclosed in either single-quotes or double-quotes; the backslash can be used to escape the quote used for the string. (Javascript-style strings)|The string value of the string **excluding** the quotes.| <kdb>"a&nbsp;string..."</kbd> <kdb>'I&nbsp;don\'t&nbsp;know.'</kbd>|
|'_letters_'|Definition of a keyword; the symbols must be letters, digits, or underscore|The string representation of the keyword|`'if'` `'while'` `'function'`|
|'_symbols_'|Definition of a keysymbol; the symbol can consist of a combination of the following characters <kbd>&#x7E;&#x60;&#x21;@&#x23;&#x24;&#x25;&#x5E;&#x26;*_-+&#x3D;&#x7C;&#x5C;&#x3A;&#x3B;&#x3C;&#x3E;&#x2C;.&#x3F;/</kbd>|The string representation of the symbol|`'+'` `'&&'`|
|longstring|An arbitrary sequence of characters (including line-breaks) enclosed using '{%' and '%}'. Longstrings can be nested inside each other.|The string without the opening '{%' and closing '%}'.| <kbd>{% this is a<p>long string%}</kbd> <kbd>{% This is a {% nested %} long string.%}|


### Grammar Rules

A language definition consists of a sequence of production rules, each of which has the following format:

<pre>
<em>Nonterminal</em> : <em>tokens_and_nonterminals</em> {% <em>action_code</em> %}
            | <em>tokens_and_nonterminals</em> {% <em>action_code</em> %}
              ...
            ;
</pre>
The first nonterminal is used as start symbol of the grammar. Currently, the notation used to specify the grammar is BNF-like (not EBNF, no optional brackets, repetitions (* or +) etc.; in the future the EBNF notations might be added). The right-hand-sides of a production rule can be empty (i.e. epsilon productions); the _action_code_ part (including the {% %} parenthesis) is also optional.

#### Running example: A unit-aware expression language

As an example, we will use a language that allows for calculating simple expressions of values with units of measurements ('inch', 'feet', 'm', 'cm' etc.). An example input for this language would be

```
calculate 17.4 inch + 3cm in inch
```

##### Language definition without semantic actions

For simplicity, we will only support addition and subtraction. We will now define the grammar that would accept inputs like the one above. We start with the plain production rules, i.e. we will leave out the actions that calculate the expression result for now:

```
Start : 'calculate' UnitExpr
      ;

UnitExpr : Expr 'in' Unit
         ;

Expr : Term plusMinus Expr
     | Term
     ;

Term : number Unit
     | '(' Expr ')'
     ;
     
plusMinus : '+' | '-' ;

Unit : 'mm'
     | 'cm'
     | 'm'
     | 'inch'
     | 'feet'
     ;
```

The expressions consist of a sequence of additions and subtractions; each term is either a number and a unit or a nested expression enclosed in parenthesis.

Next, we will add actions to the rules that will enable the calculation of our expressions. As mentioned earlier, the {% ... %} syntax is used to attach actions to a production rule, as it is done for the first one:
```
Start : 'calculate' UnitExpr {% $$ = $2; %}
      ;
```
This action uses the $-notation to refer to the elements and the result of the rule:
<ul>
<li> The variable $<em>n</em> refers to the <em>n</em>'s element of the rule's right-hand-side, starting with index 1.
<li> The variable $$ represents the result of the rule itself; this value is passed "up" to the parent rule.
</ul>
(If now action is given then "$$ = $1;" is used as default, or "$$ = null;" if the right-hand-side of the rule is empty.)

The action in the above rule states that the result of the UnitExpr ($2) is also the result of the rule itself.

Let's now look at the actual expressions. The idea is that each of the expressions returns a number that represents the expression in some normalized unit, let's say in our case millimeters (mm). So, all the expressions are returned in that unit, so calculations become straight-forward. For that, we let the Unit nonterminal always return a number that represents the conversion factor to millimeter:

```
Unit : 'mm' {% $$ = 1.0; %}
     | 'cm' {% $$ = 10.0; %}
     | 'm'  {% $$ = 1000.0; %}
     | 'inch' {% $$ = 25.4; %}
     | 'feet' {% $$ = 304.8; %}
     ;
```

Consequently, the actions for the `Term` non-terminal are as follows:

```
Term : number Unit {% $$ = $1 * $2; %}
     | '(' Expr ')' {% $$ = $2; %}
     ;
```

The action for the first production rule of `Expr` is responsible for applying the plus or minus operator. For illustration purposes, we are using the second alternative for specifying a rule action for that: a Javascript function:
```
Expr : Term plusMinus Expr {%
           function(t,op,e) {
              if (op === '+') return t + e;
              return t - e;
           }
        %}
     | Term
     ;
```
The parameters of the function must reflect the elements of the right-hand-side in the exact same order, so parameter ``t`` stands for the `Term`, `op` for `plusMinus`, and `e` for the `Expr`. The second rule above, the one that just consists of `Term` doesn't need an action attached to it, because the default action `$$ = $1;` fits here. The same is true for the rules of the `plusMinus` non-terminal.

Finally, we have to convert the normalized value into the unit that we want the result to have. This is done in the action attached to the `UnitExpr` rule:

```
UnitExpr : Expr 'in' Unit {% $$ = $1 / $3; %}
         ;
```

##### Complete Language definition (including semantic actions)

Putting it all together, we have the final language definition for our little unit-aware calculator language:

```
Start : 'calculate' UnitExpr {% $$ = $2; %}
      ;

UnitExpr : Expr 'in' Unit {% $$ = $1 / $3; %}
         ;

Expr : Term plusMinus Expr {%
           function(t,op,e) {
              if (op === '+') return t + e;
              return t - e;
           }
        %}
     | Term
     ;

Term : number Unit {% $$ = $1 * $2; %}
     | '(' Expr ')' {% $$ = $2; %}
     ;
     
plusMinus : '+' | '-' ;

Unit : 'mm' {% $$ = 1.0; %}
     | 'cm' {% $$ = 10.0; %}
     | 'm'  {% $$ = 1000.0; %}
     | 'inch' {% $$ = 25.4; %}
     | 'feet' {% $$ = 304.8; %}
     ;
```

#### Using the language in your Javascript code

Let's assume the above grammar is contained in a file name "unit_expr.gra". We can then use the language in our nodejs code as follows:

```javascript
// import the node-xsyn module:
var xsyn = require('node-xsyn');
// Load the object definition of the language:
var ExprLang = require(xsyn.languageModule('unit_expr.gra'));
// create an instance of the language:
var expr = new ExprLang();
// invoke the parser on a sample input and return the result:
var result = expr.parser.run('calculate 17.4 inch + 3cm in inch');

// print out the result of this calculation (18.58110236220472):
console.log(result);
```

### Adding custom Javascript code

The code that is generated for a language resembles a Javascript object definition; the code above shows how to create new objects and invoke the generated parser methods. In order to add custom Javascript code, the *header_code* and *footer_code* sections mentioned at the beginning of this page can be used for that in the following way:

* The **header_code** section is copied as-is at the top of the Javascript file representing the generated parser object. Typically, the header code would contain the "require" statements of any additional modules that are used in the action code of the grammar rules.
* The **footer_code** section is copied as-is *inside the constructor function* of the parser object definition. That means this section can be used to define methods, getters, and setters for the parser object. The Javascript symbol "this" is defined and hold the value of the parser instance object. An example for that can be found in the Expression Language example [[here|https://github.com/mageran/node-xsyn/blob/master/examples/expr/expr.gra]] (see the `this.processExpr()` function).

### Specifying options for the parser generator

Options to control certain aspects of the parser generation process can be given at the beginning of a grammar file. The have the format
```
%option:string
```
Currently, the only options that are recognized by the system are `codeStart` and `codeEnd`, which are used in the context of the [[Literate Programming]] feature. In order to mark those portions of the input file that are treated as input for the parser, these options are used to specify the start and the end of the code portion respectively. A common use case is the usage of html files as input and define custom tags for the code, for instance:

```
%codeStart: '<mylang>'
...
%codeEnd: '</mylang>'
```
Now, only the code in between those symbols are fed to the parser; there can be any number of those sections, which are concatenated together and fed to the generated parser. The rest of the file contents is ignored. An example of that is given [[here|https://github.com/mageran/node-xsyn/blob/master/examples/expr/expr_wcb.gra]]