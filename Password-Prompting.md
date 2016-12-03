In addition to simple prompting, when an option is left off the command line 
a prompt also has some behaviors that are controlled by flags.

| Flag           | Description                        |
|----------------|------------------------------------|
| kPromptHide    | hides the input fron the console   |
| kPromptConfirm | require the value be entered twice |

~~~ cpp
int main(int argc, char * argv[]) {
    dimcli::Cli cli;
    auto & pass = cli.opt<string>("password")
        .prompt(cli.kPromptHide | cli.kPromptConfirm);
    if (!cli.parse(cerr, argc, argv))
        return cli.exitCode();
    cout << "Password was: " << *pass;
    return EX_OK;
}
~~~
Results in:

~~~ console
$ a.out
Password: 
Enter again to confirm: 
Password was: secret
~~~
For passwords you can use opt.passwordOpt() instead of spelling it out.

~~~ cpp
auto & pass = cli.passwordOpt(/*confirm=*/true);
~~~
Which gives you:

~~~ console
$ a.out --help
usage: test [OPTIONS]

Options:
  --password=STRING  Password required for access.

  --help             Show this message and exit.
~~~
