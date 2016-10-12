Names are passed in as a space separated list of argument names that look 
like these:

| Type of name                        | Example      |
|-------------------------------------|--------------|
| short name (single character)       | f            |
| long name (more than one character) | file         |
| optional positional                 | \[file name] |
| required positional                 | \<file\>     |

Names for positionals (inside angled or square brackets) may contain spaces, 
and all names may be preceded by modifier flags:

| Flag | Description                                                     |
|------|-----------------------------------------------------------------|
| !    | for boolean values, when setting the value it is first inverted |
| ?    | for non-boolean named arguments, makes the value [optional](Optional Values) |

Long names for boolean values get a second "no-" version implicitly
created for them.

For example:

~~~ c++
int main(int argc, char * argv[]) {
    Dim::Cli cli;
    cli.arg<string>("a apple [apple]").desc("apples are red");
    cli.arg<bool>("!o orange").desc("oranges are orange");
    cli.arg<string>("<pear>").desc("pears are yellow");
    cli.parse(cerr, argc, argv);
    return EX_OK;
}
~~~
Ends up looking like this (note: required positionals are **always** placed 
before any optional ones):

~~~ console
$ a.out --help  
Usage: a.out [OPTIONS] <pear> [apple]  
  pear      pears are yellow
  apple     apples are red

Options:  
  --help              Show this message and exit.  
  -a, --apple STRING  apples are red
  -o, --[no-]orange   oranges are orange
~~~

When named arguments are added they replace any previous rule with the same 
name, therefore these args declare '-n' an inverted bool:

~~~ c++
cli.arg<bool>("n !n");
~~~
But with these it becomes '-n STRING', a string:

~~~ c++
cli.arg<bool>("n !n");
cli.arg<string>("n");
~~~
