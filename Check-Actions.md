Check actions run for each value that is successfully parsed and are a good 
place for additional work. For example, opt.range() and opt.clamp() are 
implemented as check actions. Just like parse actions the callback is any
std::function compatible object that accepts references to cli, opt, and
string parameters and returns bool. 

An option can have any number of check actions and they are called in the
order they were added.

The function should:
- check the options new value, possible in relation to other options.
- call cli.badUsage() with an error message if there's a problem.
- Return false if the program should stop, otherwise true to let processing
  continue.

The opt is fully populated, so *opt, opt.from(), etc are all available.
