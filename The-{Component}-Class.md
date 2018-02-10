The { Component } class included with Magnium can be extended and used to define other components, windows, Views or anything else. Basically as long as the generateView() method is defined and returns a Titanium UI component is should work fine.

Once a component has been created it exposes the Titanium UI through an attribute called **.view**. For example if you create your own button component and want to add it to an existing view the code would be similar to:

```
import MyButton from /widgets/mybutton'

// create a version on My Button
const buttonOne = new MyButton();

// to add it to an existing Ti.UI view
const testView = Ti.UI.createView();
testView.add(buttonOne.view);
```




The Component class currently has 3 points that can be used when extending it.

## beforeView()
If this method is defined in the derived class it will be run before anything else.

## generateView()
When extending **Component** this is the one method that MUST be defined. It is used to construct the component view and it MUST return a valid Ti.UI component.

```
import { Component } from '/system/magnium';

class MyButton extends Component {

   // the only method required in and extended Component
   generateView() {
     const button = Ti.U.createButton(styles.buttonStyle);
     return button;
   }

}

const styles = {
  buttonStyle: {
    title: "My Button",
    height: 45,
    width: 200 
  }
};

export default MyButton;
```

## afterView()
If this method exists in the class it is run after the view has been constructed.





