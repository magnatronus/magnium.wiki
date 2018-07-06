## Command

```
magnium build {projectname} --theme {themename} . --ci
```

## Overview
The only required option is to pass in the name of the project to build, the other are optional.

The optional parameters are:
* --theme - this is an optional param where you can specify an alternative theme file
* --ci - this allows the build to run with a CI system such as Jenkins


If no *--theme* is specified it will default to the blank **default.js** theme in the themes directory of the project


The build will assemble the Titanium classic project into the correct structure and transpile the code.  The output of this process can be found in the **titanium** workspace directory.

### CI Building
To use the Magnium build command in a CI system just pass in the **--ci** flag. This will tell the build to run within the passed in *workspace* rather than the standard Magnium project  build directory.

A Jenkins example Shell Build command would be:

```
echo "Running Magnium Build...."
mag build {$WORKSPACE} --ci
```

This forces the transpiled build directory to be consistently created as a child directory of the workspace called **mag-build**. From here  you can then build the actual Titanium project using the *ti CLI*.



### Themes
Themes have been updated in 1.2.1 so that rather than just a **{theme}.js** file a directory is now used to provide alternate themes for a project.

This gives more control because it will also include theme specific aux & misc files during the themed build. For example if you create a theme called *production*, just create a porduction directory in the theme folder and put in you theme files. This can now include :

* theme.js - to specify different fonts/colors etc. (the project styles)
* DefaultIcon.png
* DefaultIcon-ios.png
* tiapp.xml

The png's and the xml allow different app icons, bundle id's, version numbers, even different app names.

Also substitute directories of file can be added including:

* assets
* i18n
* modules
* platform
* plugins

These are all optional and will be used only if found, and only if a build is done with that specific theme.


