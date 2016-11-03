Allows for a specific (or unlimited) number of arguments to be returned in a 
vector. Variadic arguments are declared using cli.argVec() which binds 
to a std::vector\<T>.

Example: 

~~~ cpp
// printing vectors as comma separated is annoying...
template<typename T> 
ostream & operator<< (ostream & os, const vector<T> & v) {
    auto b = v.begin();
    auto e = v.end();
    if (b != e) {
        os << *b++;
        for (; b != e; ++b) os << ", " << *b;
    }
    return os;
}

int main(int argc, char * argv[]) {
    Dim::Cli cli;
    vector<string> oranges;
    cli.argVec(&oranges, "o orange").desc("oranges");
    auto & apples = cli.argVec<string>("[apple]").desc("red fruit");
    if (!cli.parse(cerr, argc, argv)) {
        return cli.exitCode();
    }
    cout << "(" << *apples << ") and (" << *oranges << ") don't compare.";
    return EX_OK;
}
~~~
View from the command line:

~~~ console
$ a.out --help
Usage: a.out [OPTIONS] [apple...]
  apple                red fruit

Options:
  --help               Show this message and exit.
  -o, --orange STRING  oranges

$ a.out -o mandarin -onavel "red delicious" honeycrisp
(red delicious, honeycrisp) and (mandarin, navel) don't compare.
~~~
