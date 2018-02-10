## Command

```
magnium-build --name {projectname} --buildtype {type}
```

## Overview
There are 2 parameters that can be passed to the build command
* --name - this is mandatory and tells Magnium which project to build
* --buildtype - this is optional and denotes a full, clean build  or an app build (**full, app**)

If no *--buildtype* is specified it will default to **full**.

The build will assemble the Titanium classic project into the correct structure and transpile the code.  The output of this process can be found in the **titanium** workspace directory.