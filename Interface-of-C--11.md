Interface of C++11 is pretty simple:

```c++
namespace clidoc {

extern std::map<std::string, bool> boolean_outcome;
extern std::map<std::string, std::string> string_outcome;
extern std::map<std::string, std::vector<std::string>> string_list_outcome;

void ParseArguments(const int &argc, const char *const *argv);

}  // namespace clidoc
```

As illustrated in `Quick Start`, user should invoke `ParseArguments` for input argument processing, by passing the variable `argc` and `argv` of `int main(int argc, char *argv[])` to the function.

After invoking `ParseArguments `, user could access `clidoc:: boolean_outcome`, `clidoc:: string_outcome` and `clidoc:: string_list_outcome` to obtain the result of argument processing, as described in `Language Independent Principle`.