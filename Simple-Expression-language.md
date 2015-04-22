### Basic usage

This directory [[examples/expr|https://github.com/mageran/node-xsyn/tree/master/examples/expr]] contains several versions of a language for simple arithmetic expressions.
The usage is as following (inside a nodejs application):

```javascript
var xsyn = require('node-xsyn'); // load the node-xsyn package
...
var ExprLang = require(xsyn.languageModule('expr.gra'));
...
var expr = new ExprLang();
console.log(expr.parser.run('(5 + 1) * 4')); // outputs 24

```

### Using 'code brackets'

The language in file [[expr_wcb.gra|https://github.com/mageran/node-xsyn/blob/master/examples/expr/expr_wcb.gra]] illustrates the use of so-called <em>code-brackets</em>. This concept allows for integrating documentation and source code in a seamless fashion; check out [[input.html|https://github.com/mageran/node-xsyn/blob/master/examples/expr/input.html]] as an example that serves both as an input for the parser and as documentation file.
The usage of this file for the parser is only slightly different from the 'plain' version:
```javascript
var xsyn = require('node-xsyn'); // load the node-xsyn package
...
var ExprLang = require(xsyn.languageModule('expr_wcb.gra'));
...
var expr = new ExprLang();
console.log(expr.parser.run({inputFile : 'input.html'}));
```

### Code brackets in grammar files

As the grammar definition syntax is bootstrapped using node-xsyn, the grammar definitions themselves can be
written in the same way by integrating code and documentation. The code brackets for grammar files are <kbd>&lt;grammar&gt;...&lt;/grammar&gt;</kbd>; see [[expr.html|https://github.com/mageran/node-xsyn/blob/master/examples/expr/expr.html]] as an example.