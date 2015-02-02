In this section, the rules of writing `doc` would be presented in bottom-up method. We will tall about the preprocessing strategy of `doc`, then the rules to define lexems in `doc`, and finally the context-free grammer to build a parser tree of `doc`. Currently the parsing tree of `doc` is built up with Flex/Bison generated code.

Syntax of `doc` is designed to be [POSIX.1-2008][] compatiable, besides, it supports some popular features of the "de facto standard"(i.e. gnu long option).

It's recommended to read the documentation of [docopt][] first, because the syntax of `clidoc` is pretty similar to `docopt`, and it is easy to understand.

There are three upcomming sub-sections:

* [Preprocessing Strategy][].
* [Lexical Rules][].
* [Context-free Grammer of `doc`][].

[docopt]: https://github.com/docopt/docopt "docopt creates beautiful command-line interfaces."
[POSIX.1-2008]: http://pubs.opengroup.org/onlinepubs/9699919799/basedefs/V1_chap12.html "IEEE Std 1003.1, 2013 Edition: 12. Utility Conventions"
[AST]: http://en.wikipedia.org/wiki/Abstract_syntax_tree "Abstract syntax tree - Wikipedia, the free encyclopedia"
[Preprocessing Strategy]: https://github.com/haoxun/clidoc/wiki/Preprocessing-Strategy
[Lexical Rules]: https://github.com/haoxun/clidoc/wiki/Lexical-Rules
[Context-free Grammer of `doc`]: https://github.com/haoxun/clidoc/wiki/Context-free-Grammer-of-%60doc%60