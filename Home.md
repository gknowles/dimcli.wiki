Making command line interfaces fun.

### Main features:
- parses directly to c++ variables (or makes proxies for them)
- supports parsing to any type that is:
  - default constructable
  - assignable from std::string or has an istream extraction operator
- help page generation

### Terminology
- Argument
  - something appearing in a command line, probably typed by a user, 
    consisting of a name and/or value.
- Positional argument
  - argument identified by their position in the command line
- Named argument
  - argument identifiable by name (e.g. --name, -n)
- Variable
  - object that receives values and contains rules about what values
    can be given to it.

The command line interface (Cli) maps arguments to variables by name
and position.

### What's the programmer experience?
```C++
int main(int argc, char * argv[]) {
    Cli cli;
    auto & count = cli.arg<int>("c count", 1).desc("times to say hello");
    auto & name = cli.arg<string>("name", "Unknown").desc("who to greet");
    if (!cli.parse(cerr, argc, argv))
        return cli.exitCode();
    if (!name)
        cout << "Using the unknown name." << endl;
    for (unsigned i = 0; i < *count; ++i)
        cout << "Hello " << *name << "!" << endl;
    return EX_OK;
}
```

What it looks like when run: 
```console
$ a.out --count=3
Using the unknown name.
Hello Unknown!
Hello Unknown!
Hello Unknown!
```

It automatically generates reasonably formatted help pages:
```console
$ a.out --help
Usage: a.out [OPTIONS]

Options:
  --help               Show this message and exit.
  -c, --count INTEGER  times to say hello
  --name STRING        who to greet
```
