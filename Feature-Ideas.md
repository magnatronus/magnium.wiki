These are some thoughts and ideas I have had for adding to the framework.

## Debugging
Probably a hard one, as this really should be a function of the IDE used. I currently use Visual Studio Code but need to figure out if a debugger can be implemented.

## IDE Plug-in
As I use VSC I have a test plugin that can be used to run the Magnium CLI as well as the beginnings of something to run the Ti build commands.

## XML/JSX like code for the view definition
I did start the generateView() method using a JSX like syntax, but that would require developing a custom babel plugin so I started just defining the UI in code.  This is the feature I would like most to see added, but it is probably the most complex to do.

I have started to look at this and branched a version of Magnium for testing [here](https://github.com/magnatronus/magnium/tree/msx)