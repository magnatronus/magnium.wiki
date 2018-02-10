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