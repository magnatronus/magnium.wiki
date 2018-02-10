## Command

```
magnium-build --name {projectname} --buildtype {type} --theme {themename}
```

## Overview
There are 3 parameters that can be passed to the build command
* --name - this is mandatory and tells Magnium which project to build
* --buildtype - this is optional and denotes a full, clean build  or an app build (**full, app**)
* --theme - this is an optional param where you can specify an alternative theme file

If no *--buildtype* is specified it will default to **full**.
If no *--theme* is specified it will default to the blank *default.js* theme in the themes directory of the project


The build will assemble the Titanium classic project into the correct structure and transpile the code.  The output of this process can be found in the **titanium** workspace directory.

## Themes
A Magnium project can have 0 or more theme files associated with it. This allows  an app to be reskinned just by specifying an alternate theme file when doing the initial build.

By default a Magnium project has a default theme file called **default.js** in the project **/themes** directory. This file is initially blank but can be populated if required. 

For an example of a project that uses the theme file take a look at the [Component Demo]https://github.com/magnatronus/componentdemo) repo. This uses a theme file for skinning and setting  the common attributes for the windows used as well as the skinning of the Magnium provided components.
