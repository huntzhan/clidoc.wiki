# Scanner 的职责

Scanner 需要对两个data source进行处理：

* 定义了 command-line rules 的 `doc`。
* 作为参数传入 program 的 arguments，如 signature of main function “int main(int argc, char **argv)” 中的 argv。以下，简称该 data source 为 `argv`。

通过预订的规则，Scanner 对 data source 进行 tokenize 操作，将 data source 转换为 vector of tokens(lexemes)。

# Rules for `doc`

# Rules for `argv`

# Attention of Ambiguity