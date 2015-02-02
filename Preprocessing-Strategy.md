Before scanning and parsing, the `doc` needs to be preprocessed for two main reasons:

* remove irrelevant textual elements, such as comments.
* disambiguate some textual elements for lexical analysis.

Generally, there are five steps in `doc` preprocessing:

1. Remove comment, empty line and tailing whitespace.
1. Detect utility name in usage section, then replace it with `K_UTILITY_DELIMITER`.
1. Insert `K_DESC_DELIMITER` after each newline character in option section.
1. Disambiguate textual elements by inserting spaces to both sides of every keyword.

Related details will be covered in following sub-sections.

### Structure of `doc`

A `doc` file is composed of two sections:

1. The `Usage Section`, which is **required to exist**.
2. The `Options Section`, which is **optional**.

`Usage Section` starts with the string `Usage:`(case-insensitive), followed by one of more utility descriptions. `Options Section` starts with the string `Options:`(case-insensitive), followed by one or more option bindings. Here's a simple example mentioned in `Quick Start`:

```
# begin of `Usage Section`.
Usage:
  example --hello-world
  example --output-file=<filename>
  example -n <names>...
# end of `Usage Section`.

# begin of `Options Section`.
Options:
  -n <names>  # bind -n with <names>
# end of `Options Section`.
```

### Comment

Comments would be removed at the first step of preprocessing. A comment starts with `#` and ends with newline character, just like Pyhton.

### Utility Name

`clidoc` would search for the first non-spaces textual element after `Usage:`(i.e. the `example` in previous example). Such element is treated as the utility name of the program. Hence, you can name the utility name of your program whatever you can think of, as long as it does not contain any space.

For disambigutation, `clidoc` will replace all appearances of utility name in `Usage Section` with `K_UTILITY_DELIMITER`.

### Option Bindings

Each non-empty line of `Option Section` is regarded as an option binding description, which defines:

* relation of option and option argument.
* synonym form of option.
* default value of option.

Syntax of option binding will be covered later. For now, the preprocessor only needs split up lines of `Option Section`, by inserting `K_DESC_DELIMITER` after each newline character.

### Insert Spaces

For the reason we will discuss in `Lexical Rules` section, `clidoc` must insert spaces to both sides of some keywords for disambiguation. Related keywords are as followed:

```
K_L_PARENTHESIS      "("
K_R_PARENTHESIS      ")"
K_L_BRACKET          "["
K_R_BRACKET          "]"
K_EXCLUSIVE_OR       "|"
K_ELLIPSES           "..."
K_EQUAL_SIGN         "="
K_OPTIONS            "options"
K_UTILITY_DELIMITER  "*UTILITY_DELIMITER*"
K_DESC_DELIMITER     "*DESC_DELIMITER*"
```

Notice that textual elements follows `--`, or elements quoted by angle brackets(`<`, `>`), or elements quoted by double quotes(`"`, `"`), will not be inserted spaces. Meaning of these elements will be explained later.

[docopt]: https://github.com/docopt/docopt "docopt creates beautiful command-line interfaces."
[POSIX.1-2008]: http://pubs.opengroup.org/onlinepubs/9699919799/basedefs/V1_chap12.html "IEEE Std 1003.1, 2013 Edition: 12. Utility Conventions"
[AST]: http://en.wikipedia.org/wiki/Abstract_syntax_tree "Abstract syntax tree - Wikipedia, the free encyclopedia"