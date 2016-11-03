After inspecting args cli.parse() returns false if it thinks the program 
should exit, in which case cli.exitCode() is either EX_OK (because of an 
early exit like --help) or EX_USAGE for bad arguments. Otherwise the command 
line was valid, arguments have been parsed to their variables, and 
cli.exitCode() is EX_OK.

~~~ cpp
#include "dim/cli.h"
#include <iostream>
using namespace std;

int main(int argc, char * argv[]) {
    Dim::Cli cli;
    if (!cli.parse(cerr, argc, argv))
        return cli.exitCode();
    cout << "Does the apple have a worm? No!";
    return EX_OK;
}
~~~

And what it looks like:

~~~ console
$ a.out --help  
Usage: a.out [OPTIONS]  

Options:  
  --help    Show this message and exit.

$ a.out
Does the apple have a worm? No!
~~~

The EX_* constants (along with standard values) are in sysexits.h on most 
unixes, althrough it may not be in any standard. dimcli defines them on 
Windows if they don't exist.
