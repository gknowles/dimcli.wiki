You can modify the implicitly create --help option. Use cli.helpOpt() to get
a reference and then go to town. The most likely thing would be to change the 
desciption or option group, but since you get back an Opt\<T> you can use any 
of the standard functions.

~~~ cpp
int main(int argc, char * argv[]) {
    dimcli::Cli cli;
    cli.helpOpt().desc("What you see is what you get.");
    if (!cli.parse(cerr, argc, argv))
        return cli.exitCode();
    return EX_OK;
}
~~~

And when run...
~~~ console
$ a.out --help
usage: a.out [OPTIONS]

Options:
  --help    What you see is what you get.
~~~
