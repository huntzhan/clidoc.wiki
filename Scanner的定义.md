# Scanner 的职责

Scanner 需要对两个data source进行处理：

* 定义了 command-line rules 的 `doc`。
* 作为参数传入 program 的 arguments，如 signature of main function “int main(int argc, char **argv)” 中的 argv。以下，简称该 data source 为 `argv`。

通过预订的 rules ，Scanner 对 data source 进行 tokenize 操作，将 data source 转换为 vector of tokens(lexemes)。

# Rules 的相关陈述

制定 rules 的参考来源如下：

* [Utility Conventions](http://pubs.opengroup.org/onlinepubs/9699919799/basedefs/V1_chap12.html)
* [Standards for Command Line Interfaces](https://www.gnu.org/prep/standards/html_node/Command_002dLine-Interfaces.html)
* [Document of docopt](https://github.com/docopt/docopt/blob/master/README.rst)

每一条 rule 对应一个 token，且必须有确切的描述，可通过 regular expression 对 rule 进行表达。

# Rules for `doc`

## Keyword

```
K_L_PARENTHESIS      "("
K_R_PARENTHESIS      ")"
K_L_BRACKET          "["
K_R_BRACKET          "]"
K_EXCLUSIVE_OR       "|"
K_ELLIPSES           "..."
K_USAGE_COLON        (?i:usage:)
K_OPTIONS_COLON      (?i:options:)
K_DEFAULT_COLON      (?i:default:)
K_OPTIONS            "options"
K_UTILITY_DELIMITER  "*UTILITY_DELIMITER*"
K_DESC_DELIMITER     "*DESC_DELIMITER*"
K_DOUBLE_HYPHEN      "--"
K_EQUAL_SIGN         "="
```

第一列表示 keyword 的 id，第二列表示 keyword 的内容，其中 string literal 表示需要完全匹配 double quotes 中的内容，`(?i:xxx)` 表示 `xxx` 的匹配是 case-insensitive 的。

`K_UTILITY_DELIMITER` 与 `K_DESC_DELIMITER` 是两个特殊的 keyword，这两个 keyword 由 Preprocessor 生成。其中，`K_UTILITY_DELIMITER` 用于替代 `doc` 原有的 `utility_name` (见 [Utility Conventions](http://pubs.opengroup.org/onlinepubs/9699919799/basedefs/V1_chap12.html) 中的 example）；Preprocessor 会将 `K_DESC_DELIMITER` 插入到 `Options Section` 的每一个 logical line 之后。下面是一个示例：

```C++
TEST(parser_proxy, preprocess_all_in_one) {
  string input = ("Usage  :\n"
                  "   some_program.py this is line one.\n"
                  "     # brbrbr.\n"
                  "   some_program.py this is line two.\n"
                  "\n\t \n\n"
                  "Options \t:\n"
                  "   this is line one.\n"
                  "   this is line two.\n"
                  "\n\n\n");

  string expect = ("Usage:\n"
                   "*UTILITY_DELIMITER* this is line one.\n"
                   "*UTILITY_DELIMITER* this is line two.\n"
                   "Options:\n"
                   "this is line one.\n*DESC_DELIMITER*"
                   "this is line two.\n*DESC_DELIMITER*");
  ParserProxy proxy;
  EXPECT_EQ(expect, proxy.PreprocessRawDoc(input));
}
```

## Terminals

以下将对 terminal 的定义与 regular expression 进行说明。在说明之前，先引入一组公共的 regular expression。

```
DIGIT                [0-9]
LOWERCASE            [a-z]
UPPERCASE            [A-Z]
NON_SPACE            [^ \t\r\n\v\f]
HYPHEN               "-"
LOWERCASE_DIGIT      {LOWERCASE}|{DIGIT}
UPPERCASE_DIGIT      {UPPERCASE}|{DIGIT}
ALNUM                {LOWERCASE}|{UPPERCASE}|{DIGIT}
```

### POSIX_OPTION

`POSIX_OPTION` 用于描述 POSIX 中描述的 option。

`POSIX_OPTION` 的 regular expression ：`{HYPHEN}{ALNUM}`。也就是说，可以通过**一个连字符**拼接**一个alnum**的方式表达，如`-a`。

### GROUPED_OPTIONS

`GROUPED_OPTIONS` 用于表示一组 POSIX options。

`GROUPED_OPTIONS` 的 regular expression ：`{HYPHEN}{ALNUM}{2,}`。也就是说，可以通过**一个连字符**拼接**两个以上的alnum**的方式表达，如`-abcDG`。

### GNU_OPTION

`GNU_OPTION` 用于表达 GNU extended long option。

`GNU_OPTION` 的 regular expression ：`{HYPHEN}{2}{ALNUM}({ALNUM}|{HYPHEN})+`。也就是说，可以通过**两个连字符**拼接**alnum与连字符混合的字符串（第一个字符必须是alnum）**的方式表达，如`--output-file`。

### ARGUEMENT

`ARGUMENT` 可以用于描述两种不同的元素：

* 与 option （`POSIX_OPTION` 或 `GNU_OPTION`） 绑定的 argument。
* 不与任何 option 绑定的 argument，即为 operand。

`ARGUMENT` 的 regular expression ：
```
ARGUMENT_FORM_ONE    <[^>\n]+>
ARGUMENT_FORM_TWO    {UPPERCASE_DIGIT}({UPPERCASE_DIGIT}|{HYPHEN})*
ARGUEMENT            {ARGUMENT_FORM_ONE}|{ARGUMENT_FORM_TWO}
```
也就是说，`ARGUMENT` 可为 **<>** 包围的任意字符（其中不允许出现“>”与换行符），如 `<this is argument>`；或通过大写字母与连字符混合而得（第一个字符必须为大写字母），如 `FILE-PATH`。

### DEFAULT_VALUE

`DEFAULT_VALUE` 用于描述某个 argument 的默认值，于 `Options Section` 中出现。

`DEFAULT_VALUE` 的 regular expression ：`\".*\"`。这与 C/C++ 中的 string literal 的规则是一样的，如 `"42"`。


### COMMAND

`COMMAND` 用来表达一些既非 option 又非 argument 的指令，如 `git checkout master` 中的 `checkout`。实际上，POSIX 与 GNU command-line interface 的相关文档中并没有这一类指令的描述，但由于已经有大量的程序采用了这类指令，所以其实际上已经是 de facto standard 了。

`COMMAND` 的 regular expression ：`{NON_SPACE}+`。这一特殊的 re 需要在上述的 re 都失效的情况下才会被考虑 match，意味任意 non-space 的字符串。

# Rules for `argv`

`argv` 的处理比 `doc` 的处理要简单很多，其规则是 `doc` 规则的子集加上 `GENERAL_ELEMENT` 的规则。

## Subset Of Rules In `doc`

`argv` 的大部分来源于 `doc`，以下是具体包含的条目，其定义与 `doc` 中的一致：
```
K_DOUBLE_HYPHEN
K_EQUAL_SIGN   

POSIX_OPTION   
GROUPED_OPTIONS
GNU_OPTION     
```

## Terminals

### GENERAL_ELEMENT

`GENERAL_ELEMENT` 用于表示 `argv` 中非 option 非“--”非“=”的非空字符串，其定义与 `COMMAND` 相似。

`GENERAL_ELEMENT` 的 regular expression ：`{NON_SPACE}+`。举个例子，在 `-I/path/to/include/dir` 中，`/path/to/include/dir` 会被识别为 `GENERAL_ELEMENT`。事实上这种定义存在歧义的风险，譬如某些应被识别为 `POSIX_OPTION` + `GENERAL_ELEMENT` 的字符串会被识别成 `GROUPED_OPTIONS`，如 `-oFILE`，这些内容会在下一小节进行说明，在此不作详述。


# Attention of Ambiguity

Ambiguity 的主要原因在于 `COMMAND` 与 `GENERAL_ELEMENT` 的定义，以及 Flex 对 regular expression 的 match 机制。Flex 的 [pattern match](http://flex.sourceforge.net/manual/Matching.html#Matching) 机制如下：

> If it finds more than one match, it takes the one matching the most text (for trailing context rules, this includes the length of the trailing part, even though it will then be returned to the input). If it finds two or more matches of the same length, the rule listed first in the flex input file is chosen. 

由此，考虑这样一个文本 ：`[options]`。我们希望 scanner 可以从中解析出三个 tokens，分别为 `K_L_BRACKET`，`K_OPTIONS` 与 `K_R_BRACKET`，但实际上由于 `COMMAND` 的 regular expression 与 Flex 的 matching 规则， scanner 只会从中解析出一个 `COMMAND` token。

为了解决这种情况，编译器需要在 Preprocess 阶段，在每个 keyword 的起始处与结尾处插入空格（insert one space into both sides of every keyword），譬如 `[options] => [ options ] `。在插入时还需要考虑 `--` 的影响，毕竟处于 `--` 之后的每一个元素都会被视为一个 option，往这些元素中插入空格是不合理的。

需要注意的是，当前的空格插入策略较为简单，会在下列字符串两端插入空格：
```
"(",
")",
"[",
"]",
"|",
"...",
"=",
"options",
"*UTILITY_DELIMITER*",
"*DESC_DELIMITER*" ,
```
这意味着，如果用户在 angle bracket surrounded argument 或者 operands after `--` 中使用了这些 keywords，那么空格插入策略也会被错误地应用于这些 keywords。在实际处理时，需要事先对这些元素进行备份，然后再插入操作之后执行恢复操作。

除此之外，还需要考虑由于信息缺失而导致的 Ambiguity。在建立 parsing tree 的时候，对于 `-oFILE`，parser 无法判断其究竟是一个 `GROUPED_OPTIONS`，还是 `POSIX_OPTION` + `ARGUMENT` 的组合。这类的 Ambiguity，需要在建立好 parsing tree 之后，根据收集到的 `Options Section` 中的信息，对 parsing tree 进行消除歧义的操作。