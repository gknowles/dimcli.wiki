Using flag arguments, feature switches are implemented by setting multiple
variables that reference the same target and marking them flag values.

To set the default, pass in a value of true to the flagValue() function of 
the option that should be the default.

```C++
int main(int argc, char * argv[]) {
    Cli cli;
    string fruit;
    cli.arg(&fruit, "o orange", "orange").desc("oranges").flagValue();
    cli.arg(&fruit, "a", "apple").desc("red fruit").flagValue(true); 
    if (!cli.parse(cerr, argc, argv)) {
        return cli.exitCode();
    }
    cout << "Does the " << fruit << " have a worm? No!";
    return EX_OK;
}
```
Which looks like:
```console
$ a.out --help
Usage: a.out [OPTIONS]

Options:
  -a            red fruit
  -o, --orange  oranges

  --help        Show this message and exit.

$ a.out
Does the apple have a worm? No!
$ a.out -o
Does the orange have a worm? No!
```
