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
* remaining non-letter, non-digit, non-bracket symbols like '!','#','+','-','*','/', etc.|
