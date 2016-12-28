If generated help doesn't work for you, you can override the builtin help 
option with your own.

~~~ cpp
auto & help = cli.opt<bool>("help");
if (!cli.parse(cerr, argv, argc))
    return cli.exitCode();
if (*help)
    return printMyHelp();
~~~

This works because the last definition for named options overrides any 
previous ones.

Within your help printer you can use help functions to do some of the work:

- cli.writeHelp
- cli.writeUsage / cli.writeUsageEx
- cli.writePositionals
- cli.writeOptions
- cli.writeCommands
