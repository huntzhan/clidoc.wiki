CFG of `doc` is defined as followed:

```
doc                : usage_section options_section
;
usage_section      : K_USAGE_COLON utilities
;
utilities          : utilities single_utility
                   | single_utility
;
single_utility     : K_UTILITY_DELIMITER xor_exprs
;
xor_exprs          : xor_exprs K_EXCLUSIVE_OR seqs
                   | seqs
;
seqs               : seqs single_seq
                   | single_seq
;
single_seq         : atom
                   | atom K_ELLIPSES
;
atom               : K_L_PARENTHESIS xor_exprs K_R_PARENTHESIS
                   | K_L_BRACKET xor_exprs K_R_BRACKET
                   | posix_option_unit
                   | gnu_option_unit
                   | ARGUMENT
                   | COMMAND
                   | K_OPTIONS
                   | K_DOUBLE_HYPHEN
;
posix_option_unit  : POSIX_OPTION
                   | GROUPED_OPTIONS
;
gnu_option_unit    : GNU_OPTION
                   | GNU_OPTION K_EQUAL_SIGN ARGUMENT
;
options_section    : K_OPTIONS_COLON descriptions
                   | %empty
;
single_description : bindings default_value K_DESC_DELIMITER
;
default_value      : K_L_BRACKET K_DEFAULT_COLON DEFAULT_VALUE K_R_BRACKET
;
bindings           : bindings single_binding
                   | single_binding
;
single_binding     : POSIX_OPTION
                   | GNU_OPTION
                   | POSIX_OPTION ARGUMENT
                   | GNU_OPTION ARGUMENT
                   | GNU_OPTION K_EQUAL_SIGN ARGUMENT
;
```

Previous CFGs is extracted from `parser.y`, which guides parser generator `Bison` to generate the parser for `clidoc`.

In this section, we will talk about the syntax of `doc` by walking through the CFGs.

### Root of `doc`

As mentioned in `Preprocessing Strategy`:
> A doc file is composed of two sections:
> 
> * The Usage Section, which is required to exist.
> * The Options Section, which is optional.

And here's the corresponding CFGs:

```
doc                : usage_section options_section
;
...
options_section    : K_OPTIONS_COLON descriptions
                   | %empty
;
```

### Utilities

Following CFGs express that the `Usage Section` starts with `K_USAGE_COLON`(`Usage:`), followed by one or more utility descriptions:

```
usage_section      : K_USAGE_COLON utilities
;
utilities          : utilities single_utility
                   | single_utility
;
```

And each utility description starts with `K_UTILITY_DELIMITER`, which is transform from the utility name of your program:

```
single_utility     : K_UTILITY_DELIMITER xor_exprs
;
```

Utility descriptions are mutually-exclusive, as descripted in [POSIX.1-2008][]:
> Arguments separated by the '|' ( <vertical-line>) bar notation are mutually-exclusive. Conforming applications shall not include the '|' symbol in data submitted to the utility. Alternatively, mutually-exclusive options and operands may be listed with multiple synopsis lines.
> For example:
>
> `utility_name -d[-a][-c option_argument][operand...]utility_name[-a][-b][operand...]`
>
> When multiple synopsis lines are given for a utility, it is an indication that the utility has mutually-exclusive arguments. 

### Atom Sequence

Production of `xor_exprs` states that `|`(`K_EXCLUSIVE_OR`) can be used to represent the exclusive-or(XOR) relations between sequences of atoms:

```
xor_exprs          : xor_exprs K_EXCLUSIVE_OR seqs
                   | seqs
;
```

And the production of `single_seq` states that an `atom` can be marked by `...`(`K_ELLIPSES`). It means the form of `atom` can be match multiple times:

```
seqs               : seqs single_seq
                   | single_seq
;
single_seq         : atom
                   | atom K_ELLIPSES
;
```

For instance:

```
usage: example <file>...
```

express that user can pass one or more `<file>` to the `example` program.

Similar description in [POSIX.1-2008][]:

> Ellipses ( "..." ) are used to denote that one or more occurrences of an operand are allowed. When an option or an operand followed by ellipses is enclosed in brackets, zero or more options or operands can be specified. The form:
>
> `utility_name [-g option_argument]...[operand...]`
>
> indicates that multiple occurrences of the option and its option-argument preceding the ellipses are valid, with semantics as indicated in the OPTIONS section of the utility. (See also Guideline 11 in Utility Syntax Guidelines .)
>
> The form:
>
> `utility_name -f option_argument [-f option_argument]... [operand...]`
> 
> indicates that the -f option is required to appear at least once and may appear multiple times.

### Atom Relation And Category

Following production states that `xor_exprs` can be quoted by parentheses(`(`, `)`), meaning the quoted `xor_exprs` is required to matched. If `xor_exprs` is quoted by curly brackets(`[`, `]`), it means the quoted `xor_exprs` is optional and could be omited:

```
atom               : K_L_PARENTHESIS xor_exprs K_R_PARENTHESIS
                   | K_L_BRACKET xor_exprs K_R_BRACKET
                   ...
```

For instances, `example [-f]` do not require option `-f` to be matched, while `example (-f)` required option `-f` to be matched. By default, if a lexeme is not     quoted by parentheses or curly brackets(i.e. `-f` in `example -f`), such lexeme is required to be matched. In other word, `example -f` is equivalent to `example (-f)`.

Production of `atom` indicates there are several kinds of atoms:

```
atom               ...
                   | posix_option_unit
                   | gnu_option_unit
                   | ARGUMENT
                   | COMMAND
                   | K_OPTIONS
                   | K_DOUBLE_HYPHEN
;
posix_option_unit  : POSIX_OPTION
                   | GROUPED_OPTIONS
;
gnu_option_unit    : GNU_OPTION
                   | GNU_OPTION K_EQUAL_SIGN ARGUMENT
;
```

where an `atom` can derives:

* `POSIX_OPTION`, `GROUPED_OPTIONS` or `GROUPED_OPTIONS`.
* `GNU_OPTION K_EQUAL_SIGN ARGUMENT`(i.e. `--output=FILE`).
*  `ARGUMENT`, `COMMAND`, `K_OPTIONS` or `K_DOUBLE_HYPHEN`.

`GNU_OPTION K_EQUAL_SIGN ARGUMENT` is a special atom derivation, in which a binding is crated between `ARGUMENT` and `GNU_OPTION`.

**Warning**: Although `K_OPTIONS` is included by CFGs of `v0.1`, but the logic of processing `K_OPTIONS` is not implemented yet. For now, usage of `options` is not supported.

### Options Descriptions

`Options Section` starts with `K_OPTIONS_COLON`(`Options:`), followed by one or more option binding descriptions.

```
options_section    : K_OPTIONS_COLON descriptions
                   | %empty
;
```

"option binding description" means:

> Each non-empty line of `Option Section` is regarded as an option binding description, which defines:
>
> * relation of option and option argument.
> * synonym form of option.
> * default value of option.

as mentioned in `Preprocessing Strategy`.

### Description Structure

Following production shows the structure of an option binding description:

```
single_description : bindings default_value K_DESC_DELIMITER
;
```

The idea of option binding is:

* to define a representative option, and the synonyms of the representative option.
* to bind an argument to a representative option.
* to define a default value for an bound argument.

For example, suppose we have a `doc` like this:

```
Usage:  example -h | --help
```
where the program accept `-h` or `--help` as input argument. In practice, many command-line program accept both `-h` and `--help`, and with the same effect: the program prints a simplyfied user manual. 

Processing options with identical meanings can be simplified by `clidoc`:

```
Usage:
  example -h | --help
  
Options:
  -h --help
```

Here we defines a option binding description, `-h --help`, which defines `--help` to be the representative option, and defines `-h` to be a synonym of `--help`. After that, all appearance of `-h` would be treated as `--help`(`./example -h` is  equivalent to `./example --help`).

Rules of selecting representative option would be discussed in upcoming section. But first, let's talk abount the default value:

```
Usage:
  example -n NUMBER
  
Options:
  -n NUMBER [default: "10"]
```
where `-n NUMBER [default: "10]` binds argument `NUMBER` to option `-n`, and defines the default value of `NUMBER` to be `"10"`.

The formal grammer of default value is as followed:

```
default_value      : K_L_BRACKET K_DEFAULT_COLON DEFAULT_VALUE K_R_BRACKET
;
```


### Bindings

The form of option binding is as followed:

```
bindings           : bindings single_binding
                   | single_binding
;
single_binding     : POSIX_OPTION
                   | GNU_OPTION
                   | POSIX_OPTION ARGUMENT
                   | GNU_OPTION ARGUMENT
                   | GNU_OPTION K_EQUAL_SIGN ARGUMENT
;
```

where a single binding in the option binding list can derives:

* unbound `POSIX_OPTION` or `GNU_OPTION`, which means the option is not bound to any arguments.
* a pair of (option, argument), meaning the argument is bound to the option.

Following rules is applied for finding the representative option of an option binding list:

* if none of the options is recorded, select the first appearance of `GNU_OPTION` as the representative option.
* if one or more than one options is recorded, find the representative option of the first recorded option, let's say `rep_option`, and treats `rep_option` as the representative option of current option binding list.
* otherwise, the first `POSIX_OPTION` will be selected.

For exmaple:

```
Options:
  -a -b --charlie  # representative option: --charlie
  -a -c -d         # -a is recorded, representative option: --charlie
  -e -f -g         # representative option: -e
```

[docopt]: https://github.com/docopt/docopt "docopt creates beautiful command-line interfaces."
[POSIX.1-2008]: http://pubs.opengroup.org/onlinepubs/9699919799/basedefs/V1_chap12.html "IEEE Std 1003.1, 2013 Edition: 12. Utility Conventions"
[AST]: http://en.wikipedia.org/wiki/Abstract_syntax_tree "Abstract syntax tree - Wikipedia, the free encyclopedia"