In very rare circumstances, it is interesting to use repetition to increase
an integer. There is no special handling for it, but counting can be done
easily enough with a vector. This can be used for verbosity flags, for instance:
```C++
int main(int argc, char * argv[]) {
    Cli cli;
    auto & v = cli.argVec<bool>("v verbose");
    if (!cli.parse(cerr, argc, argv))
        return cli.exitCode();
    cout << "Verbosity: " << v.size();
    return EX_OK;
}
```
And on the command line:
```console
$ a.out -vvv
Verbosity: 3
```
