If you are using external varaibles you can just access them directly after 
using Cli::parse() to populate them.

If you use the argument object returned from Cli::arg() you dereference it 
like a smart pointer to get at the value. In addition, you can test whether 
it was explicitly set and get the name that was used.

```C++
int main(int argc, char * argv[]) {
    Cli cli;
    auto & name = cli.arg<string>("n name", "Unknown");
    if (!cli.parse(cerr, argc, argv))
        return cli.exitCode();
    if (!name) {
        cout << "Using the unknown name." << endl;
    } else {
        cout << "Name selected using " << name << endl;
    }
    cout << "Hello " << *name << "!" << endl;
    return EX_OK;
}
```
What it does: 
```console
$ a.out  
Using the unknown name.  
Hello Unknown!  
$ a.out -n John
Name selected using -n
Hello John!
$ a.out --name Mary
Name selected using --name
Hello Mary!
```
