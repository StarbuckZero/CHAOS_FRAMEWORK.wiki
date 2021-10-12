# Using Components

When using components all you have to do is pass in the default values through the constructor as an object. I'm sure you want to know what to pass in? Well that is simple, any property the component have can be passed in as it's default value. That not only include the width or height but also the x and y location as well. I'll use an Button for this example:

`var button:Button = new Button({"text":"Push Me", "width":100, "height":20, "x":20, "y":20});`

As you can see this also update the x and y location being passed in as well so there is no need to set any of that stuff once it's been added to the display with `addChild(button:Button);` which makes things a little easier on you.

# Updating Components

Once the component has been added to the screen you might want to update it. How do you do that you might add? Well that is simple, just update the properties on the component.

```
button.text = "Don't Push";
button.textBold = true;
button.width = 200;
button.height = 30;
```

If you like passing in an object much like you would when creating the component for the first time you just use **setCompoentData** like so:

`button.setComponentData({"text":"Don't Push", "textBold":true, "width":200, "height":30});`


Now if you run your project you might see that nothing has change. Well that is because you have to call the draw method to update everything.

`button.draw();`

The reason for this so there isn't a draw call every time a value is changed. The only thing that will update on the fly is the x and y location. Now if you're going to animate the size of any of the components you could set the **drawOnResize** property but you'll still need to call the draw method on any of the core properties a component has.

# Showcase

I wanted you to get a better understanding of how the components really work check out the [SHOWCASE](https://github.com/StarbuckZero/CHAOS_SHOWCASE). There is an example of just about every component that you copy and paste. 


