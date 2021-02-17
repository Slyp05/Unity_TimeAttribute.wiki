# Description

The TimeAttribute is an attribute useable on a float fields if you want it to represent a time in seconds.  
It allow you to choose the time by frames count (a FixedUpdate frame), or select it with another unit than seconds.

# Content

* TimeAttribute.cs which define the class
* TimeAttributeDrawer.cs which define a custom drawer for the attribute

# How To Use

Simply add the attribute to a serialized float field:  
![](https://imagizer.imageshack.com/img922/8857/VT19in.png)  
You can optionally specify which unit to display in the inspector (seconds, minutes or hours), and wether the mode should default to frames count or time.

This will give you this in the inspector:  
![](https://imagizer.imageshack.com/img923/2608/iUPexG.png)  

You can then use the float exactly like you would have without the attribute.
Note that the value in your script will still be in seconds. The unit chosen is just for display.

# Author / License

This is entirely created by Lucas Sarkadi.

It's under a Creative Commons Zero v1.0 Universal licence, meaning it's free to use in any project with no need to ask permission or credits the author.



