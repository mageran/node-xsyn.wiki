### Literate Programming



## Usage

In order to mark those portions of the input file that are treated as input for the parser, these options are used to specify the start and the end of the code portion respectively. A common use case is the usage of html files as input and define custom tags for the code, for instance:

```
%codeStart: '<mylang>'
...
%codeEnd: '</mylang>'
```
Now, only the code in between those symbols are fed to the parser; there can be any number of those sections, which are concatenated together and fed to the generated parser. The rest of the file contents is ignored. An example grammar is given [[here|https://github.com/mageran/node-xsyn/blob/master/examples/expr/expr_wcb.gra]] and an input for that language is [[here|https://github.com/mageran/node-xsyn/blob/master/examples/expr/input.html]].