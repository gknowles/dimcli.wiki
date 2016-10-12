You use the '?' [flag](Argument Names) on an argument name to indicate that
it can be optional. Only non-booleans can have optional values, booleans just 
work off of their present or absent.

When an optional argument is not passed in the variable is left with the 
default given in the cli.arg\<T>() call. For a user to set an optional value 
on the command line it must be connected (no space) to the name, otherwise it 
is interpreted as not present and the implicit value is used instead. The 
implicit value can be changed using arg.implicitValue().

For example:

~~~ c++
int main(int argc, char * argv[]) {
    Dim::Cli cli;
    auto & v1 = cli.arg<string>("?o ?optional", "default");
    auto & v2 = cli.arg<string>("?i ?with-implicit", "default");
    v2.implicitValue("implicit");
    auto & p = cli.arg<string>("[positional]", "default");
    if (!cli.parse(cerr, argc, argv))
        return cli.exitCode();
    cout << "v1 = " << *v1 << ", v2 = " << *v2 << ", p = " << *p;
    return EX_OK;
}
~~~
What happens: 

~~~ console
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
~~~
