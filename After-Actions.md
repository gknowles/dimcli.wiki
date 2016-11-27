After actions run after all arguments have been parsed. After actions are 
used to implement opt.prompt(). Any number of after actions can be added and 
will, for each option, be called in the order they're added. 

The function should:
- Do something interesting.
- Call cli.badUsage() and return false on error.
- Return true if processing should continue.
