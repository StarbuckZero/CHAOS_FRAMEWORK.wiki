# Setup

## Getting Started

You can install the CHAOS Framework with the following command `haxelib install chaos-framework`. 

## Create Project

Make sure you have OpenFL installed, if you don't then run the following command in your Terminal or Windows Command Line.

`haxelib install openfl`

Next create the project using the following command.

`openfl create project <name of project>`

Now go into your project.xml file and make sure you import the CHAOS Framework and Actuate Tween library.

`<haxelib name="chaos-framework" />`

`<haxelib name="actuate" />`

## Create a button

Now that you have the framework setup we'll start by creating a simple button. First you'll need to make sure you import the button class. Do this by going to your Main.hx file in your new project and add the following line to the top.

`import com.chaos.ui.Button;`

Now it's time to create a simple button. 

`var button:Button = new Button({"width":300,"height":30,"text":"My Button"});`

Then the only thing left to do is add it to the display.

`addChild(backButton)`;


This is what your code should look like once it's all said and done:

```
package;

import com.chaos.ui.Button;
import openfl.display.Sprite;

class Main extends Sprite {

    public function new () {

        super ();

        var button:Button = new Button({"width":300,"height":30,"text":"My Button"});
        addChild(backButton);
    }

}
```

There you go, that is all you need to display a UI Component on the screen. As you can see the Button class take an object in the constructor. The reason for this is to cut back on redrawing the component every time something is changed. Next I'll go into detail on how the components work and how you can update more properties. 