There is no default help subcommand, but you can make a basic one without much
trouble.

One way to do it:

~~~ cpp
int main(int argc, char * argv[]) {
    Dim::Cli cli;
    cli.command("help");
    cli.desc("This is how you get help. There could be more details.")
    auto & cmd = cli.opt<string>("[command]").desc("Command to explain.");
    cli.action([&cmd](auto & cli) {
        return cli.printHelp(cout, {}, *cmd);
    });
    if (!cli.parse(argc, argv))
        return cli.exitCode();
    return cli.run();
}
~~~

And what you get:

~~~ console
$ a.out --help
usage: a.out [OPTIONS] command [args...]

Options:
  --help    Show this message and exit.

Commands:
  help      This is how you get help.

$ a.out help help
usage: a.out help [OPTIONS] command
This is how you get help. There could be more details.
  command   Command to explain.

Options:
  --help    Show this message and exit.
~~~
