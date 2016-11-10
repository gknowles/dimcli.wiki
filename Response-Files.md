A response file is a collection of frequently used or generated arguments 
saved as text, often with a ".rsp" extension, that is substituted into the
command line when referenced.

What you write:

~~~ cpp
int main(int argc, char * argv[]) {
    Dim::Cli cli;
    auto & words = cli.argVec<string>("[words]").desc("Things you say.");
    if (!cli.parse(cerr, argc, argv))
        return cli.exitCode();
    cout << "Words:";
    for (auto & w : words)
        cout << " " << w;
    return EX_OK;
}
~~~
What happens later:

~~~ console
$ a.out --help
Usage: a.out [OPTIONS] [words...]
  words     Things you say.

Options:
  --help    Show this message and exit.

$ a.out a b c
Words: a b c
$ echo d >one.rsp
$ echo e >>one.rsp
$ a.out a b c @one.rsp f
Words: a b c d e f
~~~
Response files can be nested, and when a response file contains a reference 
to another response file the path is relative to the parent response file, 
not to the working directory.
