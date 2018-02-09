# Introduction
The Magnium CLI has been built to allow the development of Titanium based mobile applications using ES6. It allows you to use classes, Promises, arrow function, spreaders and template strings.

Magnium uses the concept of a workspace that can contain 1 or more Magnium based projects. This starts with a new directory where you use

```
magnium-init
```

to set up a new Magnium workspace. This should be done once for each workspace that you set up. After that you can create as many Magnium projects within the workspace that you want.

# The Magnium Workspace

## Overview
When you set up a workspace 2 files are generated at the root of the workspace

* .magniumrc - this is a Magnium internal file and should not be edited, it holds the structure of the workspace
* tidefaults.json - this contains a set of default values used when generating a new Magnium project

## tidefaults.json
When a new Magnium project is created the data in tidefaults.json is used. You can edit this data so that each time you create a new project it will set the project values to these presets. See below for an example of the default values.

```
{
   "publisher": "SpiralArm Consulting Ltd",
   "copyright": "2018 SpiralArm Consulting Ltd",
   "hyperloop": "ios,android",
   "analytics": false,
   "appId": "uk.spiralarm.",
   "loglevel": "info",
   "platforms": "ios,android",
   "sdk": "7.0.1.GA",
   "url": "http://www.spiralarm.uk"
};
```
Most of the above should be familiar if you have already used Titanium and can be changed to suit your own projects, but additionally:

**hyperloop** - a comma separated string to allow enabling of Hyperloop for a project. The example will enable both iOS and Android, but to disable Hyperloop just set to "" (ie.  "hyperloop: "" ).

**analytics** - this will set the analytics flag in the project tiapp.xml to either true of false (as Titanium defaults it to true)

**appId** - the appId/bundleId that is added to the tiapp.xml is automatically created when generating a Magnium project. This uses a combination of the tidefaults.json appId and the name you give to the project (it just concatenates the values). So using the default settings shown above, if a new project is name **helloworld** . the initial bundle ID will become **uk.spiralarm.helloworld**


## Structure
All Magnium commands should be run from the workspace root directory as the workspace has a defined structure. This structure consists of a number of sub directories:

- **projects**  - this is where ALL the Magnium created projects are stored as sub directories. This is created when the first projects is created.
- **mag-build** - this is the Magnium intermediate build directory when a project is assembled and transpiled 
- **titanium** - this is the final output of the Magnium build process and is where the standard Tianium classic project is created when the Magnium build is finished.










