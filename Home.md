# CLI Introduction
The Magnium CLI has been built to allow the development of Titanium based mobile applications using ES6. It allows you to use classes, Promises, arrow function, spreaders and template strings.

Magnium uses the concept of a [workspace](https://github.com/magnatronus/magnium/wiki/Workspace) that can contain 1 or more Magnium based projects. This starts with a new directory where you use

```
magnium init
```

to set up a new Magnium workspace. This should be done once for each workspace that you set up. After that you can create as many Magnium projects within the workspace that you want.

# Framework Overview
The Magnium framework  has been developed to be small and lightweight, but with some built in features to help with development.

It comes with a few standard built in modules (such as moment and underscore) as well as the main Magnium module that defines the default [Magnium](https://github.com/magnatronus/magnium/wiki/Magnium) object as well as the [Component class](https://github.com/magnatronus/magnium/wiki/The-%7BComponent%7D-Class).


## Available Modules
There a a few built in modules that are available in Magnium that can be referenced and used throughout an app.

### moment.js
To use moment just import and use as shown in the snippet below.

```
import moment from '/system/static/moment'

const now = new moment();
```
### underscore.js

```
import _ from '/system/static/underscore'
```

### Promises
Magnium uses the Bluebird promises module - ** this module will be deprecated in the near future . as it is not required - Promises will work out of the box **

```
import Promise from '/system/promises.core.min'; // this line is NO longer needed

class API {

  exampleGet() {
     return new Promise( (resolve, reject) => {
        resolve({"ok": true});
     });
  }
 
}

export default API;
```




### Backbone
Magnium uses Backbone to provides a JavaScript based Eventing system for use throughout a Magnium app.  An example of this eventing system can be seen used in the Magnium Stack Navigator component and the Button Bar components.

Basically it provides a mechanism to register custom events that can then be monitored by any code within a Magnium app and acted on as required.  A very quick overview is shown in the snippet below.

```
import Magnium from '/system/magnium'

// We register an event in the Magnium event register
Magnium.Events.registerEvent('THIS_IS_MY_CUSTOM_EVENT');

// Set up a listener for the registered event
Magnium.Dispatcher.on(Magnium.Events.evt.THIS_IS_MY_CUSTOM_EVENT, (evt) => {
  console.log("Do something with the event here");
});

// And to trigger the event (passing a JSON based payload)
Magnium.Dispatcher.trigger(Magnium.Events.evt.THIS_IS_MY_CUSTOM_EVENT, {});
```

The registerEvent command tracks unique event names and will not keep multiple copies of events, i.e. if you register 2 events with the same name the last will replace the first.

Also for the system to work an event **MUST** be registered before it is referenced.




