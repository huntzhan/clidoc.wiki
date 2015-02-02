After scanning and parsing phrases, an [AST][] is built for `doc`. Normal user of `clidoc` should not worried about the structure of AST. But here, for better understanding of the syntax and semantic of `doc`, we will talk abount some procedures of AST post processing logic.

### Split `GROUPED_OPTIONS`

As mentioned before, `GROUPED_OPTIONS` would be interpreted as a group of `POSIX_OPTION`. But according to [POSIX.1-2008][], there is a special case of `GROUPED_OPTIONS` should be considered carefully. [POSIX.1-2008][] describes such case as followed:

> The Utility Syntax Guidelines in Utility Syntax Guidelines require that the option be a separate argument from its option-argument and that option-arguments not be optional, but there are some exceptions in POSIX.1-2008 to ensure continued operation of historical applications:
> 
> * a. If the SYNOPSIS of a standard utility shows an option with a mandatory option-argument (as with [ -c option_argument] in the example), a conforming application shall use separate arguments for that option and its option-argument. **However, a conforming implementation shall also permit applications to specify the option and option-argument in the same argument string without intervening <blank> characters**.

An exmple is introduced to explain the case:

```
Usage:
  example -oFILE
    
Options:
  -o FILE
```

After parsing the `doc` of example, `-oFILE` would be regonized as a `GROUPED_OPTIONS`. Since the compiler finds option binding `-o FILE` in `Options Section`, it knows that `-oFILE` should be split into `-o` and `FILE` instead of `-o`, `-F`, `-I`, `-L`, `-E`.

The strategy of splitting `GROUPED_OPTIONS` is as followed:

* Try to find the first character represents a argument bound `POSIX_OPTION` in `GROUPED_OPTIONS`, with the property that the character is not the last character of `GROUPED_OPTIONS`. If character is found, say `c`, check the rest of `GROUPED_OPTIONS` with bound argument, make sure they have the same argument name. After that, characters before `c`(including `c`) would be transformed to a list of `POSIX_OPTION`, followed by the bound argument.
* If such character is not found, `GROUPED_OPTIONS` would be transformed to a list of `POSIX_OPTION`, with each character of `GROUPED_OPTIONS` as a `POSIX_OPTION`.

For instance:

```
Usage:
  example -abcoFILE
    
Options:
  -o FILE
```

where `-abcoFILE` would be transformed to `-a`, `-b`, `-c`, `-d` and `FILE`.

Relation of elements in generated `POSIX_OPTION` is `LogicOr`, meaning that one or more elements should be matched. Use `doc` of `ls` program for illustration:

```
usage: ls [-ABCFGHLOPRSTUWabcdefghiklmnopqrstuwx1] [file ...]
```

User can pass zero or more options(because of the curly brackets) to `ls` program, such as `ls`(zero option), `ls -l`, `ls -A -l`.

### Handle Double Hyphens

Double hyphens(`--`) has special meaning in `doc`, as described in [POSIX.1-2008][]:

> Guideline 10:
> 
>    The first -- argument that is not an option-argument **should be accepted as a delimiter indicating the end of options**. Any following arguments should be treated as operands, even if they begin with the '-' character.

For example:

```
Usage: example -a -- -b --charlie
```
where `-a` is a `POSIX_OPTION`, while the type of `-b` and `--charlie` is `ARGUMENT`.

Formally, for every utility description, each space separated textual unit after `K_DOUBLE_HYPHEN` until the end of utility description, will be treated as `ARGUMENT`.

### Collect Focused Elements

Fucused elements of `doc` are the elements that the user of `clidoc` should focuse on. There are six kinds of focused elements:

* **bound option**: `POSIX_OPTION` or `GNU_OPTION` that is bound with an argument.
* **unbound option**: `POSIX_OPTION` or `GNU_OPTION` that is not bound with argument.
* **argument**: `ARGUMENT` that is not bound with any options.
* **command**: element with the type of `COMMAND`.
* **oom bound option**: `POSIX_OPTION` or `GNU_OPTION` that is bound with OOM marked `ARGUMENT`.
* **oom argument**: OOM marked `ARGUMENT` that is not bound with any options.

Meaning of binding is explained in `Bingdings` section. Element is OOM(abbreviatio of "one or more") if the element is followed by `K_ELLIPSES`(`...`), i.e. `-f <arg>...`, `[-f <arg>]...`.

Focused elements will be used to guide the procedure of handling input arguments of shell.

[docopt]: https://github.com/docopt/docopt "docopt creates beautiful command-line interfaces."
[POSIX.1-2008]: http://pubs.opengroup.org/onlinepubs/9699919799/basedefs/V1_chap12.html "IEEE Std 1003.1, 2013 Edition: 12. Utility Conventions"
[AST]: http://en.wikipedia.org/wiki/Abstract_syntax_tree "Abstract syntax tree - Wikipedia, the free encyclopedia"