## Literate Programming

Literate programming refers to the style of writing application code and specifications, where the code is embedded in the documentation in contrast to traditional source code, where the documentation is embedded into the code by means of comments (e.g. /** ... */ JavaDoc style comments). Node-xsyn supports the literate programming style, because it fits very well into the general idea of using domain-specific languages (DSLs) for software development:

* One of the goals of DSLs is to make the program code more readable by, for instance, using keywords and constructs that are easy to use by domain experts, thus bringing the coding closer to the actual problem domain. The goal is to make the programs more concise and readable, and embedding the code into a document that is designed as documentation supports that goal.

* A single file can actually serve as input for different DSLs, which is a useful feature when these DSLs serve different aspects of the application. For instance, there could be a DSL that is has special syntax for data model, while another one would be dealing with presentation-related aspects. By using different "code brackets" for the DSLs, the code can be side-by-side in the same input file.


#### Usage

In order to define the so-called "code-brackets", you can define `codeStart` and `codeEnd` as options at the beginning of a grammar file. They are used to mark those portions of the input file that are treated as input for the parser; these options are used to specify the start and the end of the code portion respectively. A common use case is the usage of html files as input and define custom tags for the code, for instance:

```
%codeStart: '<mylang>'
...
%codeEnd: '</mylang>'
```
Now, only the code in between those symbols are fed to the parser; there can be any number of those sections, which are concatenated together and fed to the generated parser. The rest of the file contents is ignored. An example grammar is given [[here|https://github.com/mageran/node-xsyn/blob/master/examples/expr/expr_wcb.gra]] and an input for that language is [[here|https://github.com/mageran/node-xsyn/blob/master/examples/expr/input.html]] and formatted as html [[here|https://rawgit.com/mageran/node-xsyn/master/examples/expr/input.html]].

Some things to note:
* If a language definition contains the above code bracket definition, and the input (file) does **not** contain the respective strings, then the entirety of the file is taken as input to the parser.
* Grammar definitions themselves can be written in a literate programming style; the code-start and code-end symbols are `<grammar>` and `</grammar>`. This lends itself to writing grammars inside html files and defining special css style attributes for the grammar tag, as it is done in [[this|https://github.com/mageran/node-xsyn/blob/master/examples/expr/expr.html]] example.
