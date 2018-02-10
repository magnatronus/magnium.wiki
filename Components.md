# Introduction
As part of the Magnium framework and CLI there are a small set of Magnium supplied components that can be added to a project. Theses have been developed while creating and updating Magnium and have been included to shown the use of components, one of which uses Hyperloop.

There is also a [test project available](https://github.com/magnatronus/componentdemo) that uses all of these components that can be downloaded and run for reference use.

# Using the components
To use any of the standard components just edit the projects *config.json* file (which by default is empty) and add the name of the component you want to the components array. This ensures that when the app is built the listed components are copied to the correct place and included in the project code.

```
{
  "components":[]
}

```

so to add the Loading Indicator and Stack Navigator components modify the config.json.

```
{
  "components":[
    "stacknavigator",
    "loadingindicator"
  ]
}

```

In your code you then reference a component as if it where in a /components directory, for example"

```
import LoadingIndicator from '/components/loadingindicator'
```

# Components

## Stack Navigator
 - component reference: **stacknavigator**


## Loading Indicator
- component reference: **loadingindicator**

## Button Bar
- component reference: **buttonbar**

## Android Header
- component reference: **androidheader**


## Android PDF Viewer
- component reference: **androidpdfviewer**
This is a Hyperloop based component and will require Hyperloop to be enabled for an Android build.



