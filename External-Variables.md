In addition to using the variable proxies you can bind the arguments directly 
to predefined variables. This can be used to set a global flag, or populate an
options struct that you access later.

For example:

~~~ cpp
int main(int argc, char * argv[]) {
    bool worm;
    Dim::Cli cli;
    cli.arg(&worm, "w worm").desc("make it icky");
    auto & fruit = cli.arg<string>("fruit", "apple").desc("type of fruit");
    if (!cli.parse(cerr, argc, argv))
        return cli.exitCode();
    cout << "Does the " << *fruit << " have a worm? " 
        << worm ? "Yes :(" : "No!";
    return EX_OK;
}
~~~
And what it looks like:

~~~ console
$ a.out --help  
Usage: a.out [OPTIONS]  

Options:  
  --help          Show this message and exit.  
  --fruit STRING  type of fruit
  -w, --worm      make it icky

$ a.out --fruit=orange
Does the orange have a worm? No!
$ a.out -w
Does the apple have a worm? Yes :(
~~~

You can also point multiple arguments at the same variable, as is common with
[feature switches](#feature-switches).
