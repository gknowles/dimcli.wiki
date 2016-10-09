When an optional argument is not passed in the variable is still set to the 
default in the Cli::arg() call. In order to set an optional value it must be 
connected (no space) to the name, otherwise it is interpreted as not present 
and the implicit value is used instead. The implicit value can be set in the 
same Arg<T>::optional() call you use to make it optional.

For example:
```C++
int main(int argc, char * argv[]) {
    Cli cli;
    auto & v1 = cli.arg<string>("o optional", "default").optional();
    auto & v2 = cli.arg<string>("i with-implicit", "default");
    v2.optional("implicit");
    auto & p = cli.arg<string>("[positional]", "default");
    if (!cli.parse(cerr, argc, argv))
        return cli.exitCode();
    cout << "v1 = " << *v1 << ", v2 = " << *v2 << ", p = " << *p;
    return EX_OK;
}
```
What happens: 
```console
$ a.out
v1 = default, v2 = default, p = default
$ a.out -oone -i two
v1 = one, v2 = implicit, p = two
$ a.out -o one -itwo
v1 =, v2 = two, p = one
$ a.out --optional=one --with-implicit two
v1 = one, v2 = implicit, p = two
$ a.out --optional one --with-implicit=two
v1 =, v2 = two, p = one
```
