After inspecting args Cli::parser() returns false if it thinks the program 
should exit. Cli::exitCode() will be set to either EX_OK (because of an early 
exit like --help) or EX_USAGE for bad arguments.

```C++
int main(int argc, char * argv[]) {
    Cli cli;
    if (!cli.parse(cerr, argc, argv))
        return cli.exitCode();
    cout << "Does the apple have a worm? No!";
    return EX_OK;
}
```

And what it looks like:
```console
$ a.out --help  
Usage: a.out [OPTIONS]  

Options:  
  --help    Show this message and exit.

$ a.out
Does the apple have a worm? No!
```

The EX_* constants (along with standard values) are in sysexits.h on most 
unixes, althrough it may not be in any standard. dimcli defines them on 
Windows if they don't exist.
