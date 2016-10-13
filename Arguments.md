Dim::Cli is used by declaring variables to receive arguments. Either via pointer
to a predefined external variable or by implicitly creating the variable as 
part of declaring it.

Use cli.arg\<T>(names, defaultValue) to link argument names to a target 
variable. It returns a proxy object that can be used like a pointer (* and ->) 
to access the target directly.

~~~ c++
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
  --help          Show this message and exit.  
  --fruit STRING  

$ a.out --fruit=orange
Does the orange have a worm? No!
~~~

Add a description:

~~~ c++
auto & fruit = cli.arg<string>("fruit", "apple").desc("type of fruit");
~~~
And you get:

~~~ console
$ a.out --help
Usage: a.out [OPTIONS]

Options:
  --help          Show this message and exit.  
  --fruit STRING  type of fruit
~~~
