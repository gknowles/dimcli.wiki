C++ command line implementation toolkit for kids of all ages.

- parses directly to supplied (or implicitly created) variables
- supports parsing to any type that is:
  - default constructable
  - copyable
  - assignable from std::string or has an istream extraction operator
- help page generation
- works with (or without) exceptions and RTTI disabled

How does it feel?

~~~ cpp
#include "dimcli/cli.h"
#include <iostream>
using namespace std;

int main(int argc, char * argv[]) {
    dimcli::Cli cli;
    auto & count = cli.opt<int>("c n count", 1).desc("times to say hello");
    auto & name = cli.opt<string>("name", "Unknown").desc("who to greet");
    if (!cli.parse(cerr, argc, argv))
        return cli.exitCode();
    if (!name)
        cout << "Using the unknown name." << endl;
    for (unsigned i = 0; i < *count; ++i)
        cout << "Hello " << *name << "!" << endl;
    return 0;
}
~~~
What that does when run: 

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
