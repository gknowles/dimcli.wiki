Making command line interface implementation fun for kids of all ages.

- contained completely within namespace "Dim"
- parses directly to supplied (or implicitly created) variables
- supports parsing to any type that is:
  - default constructable
  - copyable
  - assignable from std::string or has an istream extraction operator
- help page generation

How does it feel?

~~~ cpp
#include "dim/cli.h"
#include <iostream>
#include <sysexits.h>
using namespace std;

int main(int argc, char * argv[]) {
    Dim::Cli cli;
    auto & count = cli.arg<int>("c n count", 1).desc("times to say hello");
    auto & name = cli.arg<string>("name", "Unknown").desc("who to greet");
    if (!cli.parse(cerr, argc, argv))
        return cli.exitCode();
    if (!name)
        cout << "Using the unknown name." << endl;
    for (unsigned i = 0; i < *count; ++i)
        cout << "Hello " << *name << "!" << endl;
    return EX_OK;
}
~~~

What it looks like when run: 

~~~ console
$ a.out --help
Usage: a.out [OPTIONS]

Options:
  -c, -n, --count INTEGER  times to say hello
  --name STRING            who to greet

  --help                   Show this message and exit.

$ a.out --count=3
Using the unknown name.
Hello Unknown!
Hello Unknown!
Hello Unknown!
~~~
