The Magnium object can be used and references by importing it into a source file.

```
import Magnium from '/system/magnium'
```

**Magnium** exposes a few helper function as well as a *Global* object and an Eventing System built around backbone.js.

## Helper functions and attributes

* **isIOS** - true if running on iPhone or iPad
* **isAndroid** - true if running on an Android device
* **isTablet** - true if running on a tablet device
* **screenSize()** - this return the screen height and width as a JSON object

## Magnium.Globals
Somewhere to store and reference global values if you need them.

```
Magnium.Globals.username = "fred";
```

