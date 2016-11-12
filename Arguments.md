Dim::Cli is used by declaring variables to receive arguments. Either via pointer
to a predefined external variable or by implicitly creating the variable as 
part of declaring it.

Use cli.arg\<T>(names, defaultValue) to link argument names to a target 
variable. It returns a proxy object that can be used like a pointer (* and ->) 
to access the target directly.

~~~ cpp
int main(int argc, char * argv[]) {
    Dim::Cli cli;
    auto & fruit = cli.arg<string>("fruit", "apple");
    if (!cli.parse(cerr, argc, argv)) {
        return cli.exitCode();
    }
    cout << "Does the " << *fruit << " have a worm? No!";
    return EX_OK;
}
~~~

And what you get:

~~~ console
$ a.out --help  
Usage: a.out [OPTIONS]  

Options:  
  --fruit STRING  

  --help          Show this message and exit.  

$ a.out --fruit=orange
Does the orange have a worm? No!
~~~

Add a description and change the value's name in the description:

~~~ cpp
auto & fruit = cli.arg<string>("fruit", "apple")
    .desc("type of fruit")
    .valueDesc("FRUIT");
~~~
And you get:

~~~ console
$ a.out --help
Usage: a.out [OPTIONS]

Options:
  --fruit FRUIT  type of fruit

  --help         Show this message and exit.  
~~~
