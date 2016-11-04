If you are using external varaibles you just access them directly after using 
cli.parse() to populate them.

If you use the proxy object returned from cli.arg\<T>() you can dereference it 
like a smart pointer to get at the value. In addition, you can test whether 
it was explicitly set and get the argument name that populated it.

~~~ cpp
int main(int argc, char * argv[]) {
    Dim::Cli cli;
    auto & name = cli.arg<string>("n name", "Unknown");
    if (!cli.parse(cerr, argc, argv))
        return cli.exitCode();
    if (!name) {
        cout << "Using the unknown name." << endl;
    } else {
        cout << "Name selected using " << name.from() << endl;
    }
    cout << "Hello " << *name << "!" << endl;
    return EX_OK;
}
~~~
What it does: 

~~~ console
$ a.out  
Using the unknown name.  
Hello Unknown!  
$ a.out -n John
Name selected using -n
Hello John!
$ a.out --name Mary
Name selected using --name
Hello Mary!
~~~
