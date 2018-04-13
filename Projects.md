# Create a new project
To create a new Magnium project, just use the following command:

```
magnium-create --name helloworld
```

As long as you have first set up and initialised a Magnium Workspace, this will create a new project called **helloworld** . in the Workspace **projects** directory.

# Project Overview
![Project Directory Structure](http://images.spiralarm.uk/projectdirs.png)

There are 4 main directories in a Magnium project:
 * **support** - optional dir, see below
 * **app**  - this is where all the app source code should be put
 * **assets** - these are all the assets for the project (images, files etc.)
 * **themes** - this will have a default.js theme in and is where you can create skins for your project



## support directory
This is a *new*, optional directory that I have added. The reason for this is, in my case, to hold a distro.p12 file that I use for signing Android projects on production builds.  Any files found in this optional directoru will be copied to  the root of the final **titanium** out dir.

## app directory
This will probably be the main directory that will be used as it will contain all you Magnium source code for your project. By default it will contain 2 files

- index.js
- init.js

### init.js
This is blank and is included in the project when it is first started. You can put any initialisation stuff in this file that you need for your project.

### index.js
This file **MUST** be here for Magnium to work correctly as it is the file that is used to start and run the code that you create. Take a look at the default code that is used, as it should be easy to understand.

The important part of this file is that it MUST export a class or object derived from {Component} and it must have  at the minimum a function called **generateView()** that returns a valid Ti.UI component. The framework expects that index exports this class and that the generateView() exports a valid object as it uses this object to start the app.

For this reason the generateView() in index usually returns a window object as this is the start object of most(but not all) Titanium apps.
 
## Override the Default behaviour

### Default 
By default the project **index.js** file is used as the start up file. This is done as another framework file (**app.js**) is added to a project automatically at build time which looks for and uses **index.js**.

### Override Startup
If you want to customise how the app is started then just provide you own **app.js** at the root of your source */app* dir. As the app dir is copied *AFTER* the framework files in a build any provided **app.js** will overwrite the system provided one and give you the ability to generate your own start up sequence.


