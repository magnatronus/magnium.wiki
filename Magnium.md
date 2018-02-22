The Magnium object can be used and referenced by importing it into a source file.

```
import Magnium from '/system/magnium'
```

**Magnium** exposes a few helper function as well as a *Global* object and an Eventing System built around backbone.js.

## Helper functions and attributes

* **isIOS** - true if running on iPhone or iPad
* **isAndroid** - true if running on an Android device
* **isTablet** - true if running on a tablet device
* **screenSize()** - this return the screen height and width as a JSON object
* **screenCaps()** - log out the *Ti.Platform.displayCaps* info

## Magnium.Globals
Somewhere to store and reference global values if you need them.

```
Magnium.Globals.username = "fred";
```

## Magnium Events
The event system is based around backbone and can be used to register, monitor and trigger events in your Magnium app. This has been done so that common eventing can be used inside an app without the need to dispatch events to the underlying OS.

This means that, if you wish, you can create a common module that handles all the monitoring and dispatching events within your app that only gets passed around within the JavaScript environment.

Events must be registered with a unique name, for example:

```
Magnium.Events.registerEvent("MY_TEST_EVENT");
```

Once this event type has been registered any other part of your code can trigger the event and pass a payload, for example:

```
Magnium.Dispatcher.trigger(Magnium.Events.evt.MY_TEST_EVENT,{id:1, "name:"fred"});
```

And any part of your code can register to listen for this event:

```
Magnium.Dispatcher.on(Magnium.Events.evt.MY_TEST_EVENT, (evt) => {
  console.log(evt.name);
});
```





