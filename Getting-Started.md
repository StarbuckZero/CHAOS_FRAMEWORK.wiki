# Setup

## Getting Started

As of right now the framework is still in beta and I will update this page once it's not. The goal is to make it so you can do an `haxelib install chaosframework` but right now you'll have to clone or download the latest build from master. Now I make it a point to make sure nothing is broken before pushing anything to master. So I think it would be wise to pull down from the master branch over downloading a zip file. 

## Create Project

Make sure you have OpenFL installed, if you don't then run the following command in your Terminal or Windows Command Line.

`haxelib install openfl`

Next create the project using the following command.

`openfl create project <name of project>`

Just make sure you replace _<name of project>_ with the name of your new project. Then go into your project.xml file and make sure you import the CHAOS Framework. The following is the path I use for my projects.

`<source path="../FRAMEWORK/CHAOS_FRAMEWORK" />`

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