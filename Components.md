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
 - style override: **stackNavigatorStyle**

Registered Events
 - **MAGNIUM_STACKNAV_OPEN**
 - **MAGNIUM_STACKNAV_CLOSE**

This is a cross platform component (Android and iOS) that maintains a stack of window objects for application navigation. The iOS version is based on Titanium.UI.iOS.NavigationWindow and the Android version maintains a stack of windows.

To add a window to the Stack Navigator and open it just dispatch a **MAGNIUM_STACKNAV_OPEN** event and pass in the window class to use.

for example

```
Magnium.Dispatcher.trigger(Magnium.Events.evt.MAGNIUM_STACKNAV_OPEN, {window: ChildScreen}); 
```

where ChildScreen is a reference to a class defining a window.


## Loading Indicator
- component reference: **loadingindicator**
- style override: ** loadingIndicatorStyle**

This is an iOS/Android component that displays a message to the user to inform them something is happening. It does this by opening a window with a transparent background over the top of the running app and displays a customisable message.

An example of using this is shown below.

```
import LoadingIndicator from '/components/loadingindicator'
```

then in code somewhere it could be used 

```
const loader = new LoadingIndicator({text:"Loading Preferences Screen. Please Wait....."}).view;
loader.open();
// do something here that take a while
loader.close();
```

 

## Button Bar
- component reference: **buttonbar**

## Android Header
- component reference: **androidheader**


## Android PDF Viewer
- component reference: **androidpdfviewer**
This is a Hyperloop based component and will require Hyperloop to be enabled for an Android build.



