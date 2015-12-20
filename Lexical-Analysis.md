# Lexical Analysis

Node-xsyn has a built-in set of tokens and currently does not offer the definition of arbitrary, user-defined tokens. The reason for this is mostly because experience has shown that the majority of DSLs being defined more or less use the same set of token definitions, namely those resembling the ones used in standard programming languages like Java, Javascript, etc.

The following are the built-in tokens that can be used in language definitions:


|Token name|Description|Examples|
|----------|-----------|-------|
|ident|Java(Script)-like identifier (except '$' symbols)|**foo**, **x56**,**_45**|
|number|Decimal number (including decimal point, but no exponents)|**2**, **45.22**|
|string|Single- or double-quote enclosed character sequence (no line breaks)|**"this is a string"**, **'this as well'**|
|longstring| any character sequence (including new lines) enclosed in '{%' .. '%}'; longstrings can be nested; the '{%'.. '%}' pairs must be balanced within a longtring| **{% this is <br> a long string %}**, **{% this is {% a nested %} long string %}** |
|'_characterSequence_'| Keyword or key-symbol definition. The character sequence can only contain symbols from one category of symbols, the categories are defined below.| **'begin'**, **'%%'**, <br>_**not** a valid token:_ **'<--xx-->'** |

The categories for user-defined tokens are the following:
* alphanumeric symbols (letters and digits), including underscore; cannot start with a number;
* brackets '{','}','[',']','(',')'
* remaining non-letter, non-digit, non-bracket symbols like '!','#','+','-','*','/', etc.

## Custom Tokens Defined using Regular Expressions

As of version 1.13.23, it is also possible to define custom tokens using regular expression syntax. These kinds of tokens are defined using a special rule syntax that has the following format:


   **token $** _token_name_ **:** _regular_expression_string_ [ _action_code_ ] **;**

For example
```
token $ AtIdent : '@[A-Za-z][A-Za-z0-9]*' ;
```
defines a custom token `AtIdent` using the regular expression given above ('@' followed by a letter and possibly more letters or numbers). Node-xsyn is using the NodeJs/JavaScript syntax for regular expressions.
The `AtIdent` can be used in the rest of the grammar in the same way as any other non-terminal symbols, e.g.

```
...
VariableAssignment : AtIdent ':=' number
                   ;
...
```

**Caution:**

If the custom token definition includes pre-defined tokens, then the custom token definition "shadows" the builtin ones. In the above example, if the '@' would be omitted, then most of the `ident` tokens would be scanned as `AtIdent` tokens, except the ones containing an underscore (because that is not included in the custom token definition).
However, if a custom token includes an explicitly defined token, then the latter would _not_ be shadowed by the custom token.

Example: Consider the following snippet of a grammar definition:
```
...
Block : 'begin' Statements 'end' ;
Statements : ... ;
token $ IdentWithDollar : '[A-z\\$][A-z0-9\\$\]*' ;
```

Let's assume we have the following input: `begin a$1 = b + c_1 end`. The lexical analysis would do the following:
* `begin` and `end` will be recognized as keywords, although they would be a valid `IdentWithDollar`;
* `a$1` will be recognized as `IdentWithDollar`;
* `b` will be recognized as `IdentWithDollar` as well, because it matches the regular expression of the custom token;
* `c_1` will be recognized as builtin token `ident`, because it would not match the regular expression.

### Restrictions

Custom token definition cannot start with white spaces nor can they spread over several lines.

### Return Value

The return value (the value that is accessible using the '$'-notation in the action parts of the rules) of a custom token definition is the JavaScript array object that is returned by the successful call to the JavaScript 'match' function. That means that in order to access the matching string, you have to access the first element of the returned array, i.e. the element at index 0. For example,

```
VariableAssignment : AtIdent ':=' number
                     {%
                        console.log('assign ' + $3 + ' to ' + $1[0]);
                     %}
                   ;
```

Running this on input `@abc := 99` would print out `assign 99 to @abc`.

The return value of a custom token definition also contains any potential submatches of the regular expression; these sub-matches are accessed using the corresponding indexes into the array. For instance, let's assume we modify the above token definition slightly:

```
token $ AtIdent : '@([A-Za-z][A-Za-z0-9]*)' ;
```

Now, the regular expression has a sub-match, namely the matched string without the leading '@' sign. In the action code, this sub-match is accessible using index 1:

```
VariableAssignment : AtIdent ':=' number
                     {%
                        console.log('assign ' + $3 + ' to ' + $1[1]);
                     %}
                   ;
```

Running this on input `@abc := 99` would print out `assign 99 to abc`.

### Token Definition Actions

The token definitions themselves can have actions attached to them in the same way as the normal grammar rules. We could attach the following action to our token definition:

```
token $ AtIdent : '@([A-Za-z][A-Za-z0-9]*)'
                  {%
                      $$ = { fullname : $1[0], idname : $1[1] };
                  %}
                ;
```

Then the rule action would look something like this:

```
VariableAssignment : AtIdent ':=' number
                     {%
                        console.log('assign ' + $3 + ' to ' + $1.idname);
                     %}
                   ;
```



