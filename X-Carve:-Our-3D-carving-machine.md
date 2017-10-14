# X-carve

We have a X-Carve, a 3D carving machine. Information on its specifications is found here: https://www.inventables.com/technologies/x-carve.

The full instruction manual is found here: http://x-carve-instructions.inventables.com/1000mm/

They key thing to note is it has 750mm by 750mm by 65mm block of buildable area.

If you are new to CNC machining, you can start by checking out some sample projects that have been made on the X-Carve to get a better sense of what you can make: https://www.inventables.com/projects.

## Designing your piece
X-Carve comes with free software, [Easel](http://easel.inventables.com/), for designing and powering the machine.
Designing for the X-Carve generally involves designing a series of 2D shapes, and then determining how you want the X-Carve to cut out each shape.

### Drawing 2D shapes
Here's a good tutorial on how to draw shapes in Easel:
https://discuss.inventables.com/t/easel-101-video/34085

You can also draw 2D shapes in a vector graphics software, such as [Inkscape](https://inkscape.org/en/), and import the [.SVG](https://en.wikipedia.org/wiki/Scalable_Vector_Graphics) file into Easel.

### Selecting Cut Type

You can either _fill the whole interior of a shape_, or

![Fill Cut](https://github.com/science-hack-day/hardware-wiki/blob/master/images/Cut%20fill.png?raw=true)

cut the _outline of a shape_

![Outline Cut](https://github.com/science-hack-day/hardware-wiki/blob/master/images/Cut%20outline.png?raw=true)

The default bit has a width of 1/4". This means when the X-Carve is cutting, which means that the cut path will 1/4" wide.

#### Fill Cut
When you're doing a fill cut, this usually means the corners of your cut will have a 1/4" radius to it. 

<img alt="Fill cut example" src="https://github.com/science-hack-day/hardware-wiki/blob/master/images/rounded%20star.png?raw=true" width="40%">

#### Outline Cut
When you're doing an outline cut, there are three options available:

1. Cutting along the path: (Black line shows the material that is cut away; blue path is the 2D shape you drew)

<img alt="Cutting along path example" src="https://github.com/science-hack-day/hardware-wiki/blob/master/images/on-path.png?raw=true" width="40%">

2. Cutting outside the path:

<img alt="Cutting outside path example" src="https://github.com/science-hack-day/hardware-wiki/blob/master/images/outline-outside.png?raw=true" width="40%">

3. Cutting inside the path:

<img alt="Cutting inside path example" src="https://github.com/science-hack-day/hardware-wiki/blob/master/images/outline-inside.png?raw=true" width="40%">

### Selecting Depth of Cut

Then you can select the depth of the cut. The thickness of the material will determine the maximum cut depth you have.

For instance, if your wooden board is 1" thick, then you can cut the material up to 1" depth, otherwise, you'll start cutting into the table beneath.

You can adjust the depth of your cut by first selecting the shape you're cutting, then using this slider to adjust to the depth you want:

<img alt="Depth Slider" src="https://github.com/science-hack-day/hardware-wiki/blob/master/images/depth%20slider.png?raw=true" width="40%">


As you can see here, selecting the maximum cut depth will mean cutting all the way through the material:

<img alt="Depth Slider Full View" src="https://github.com/science-hack-day/hardware-wiki/blob/master/images/Depth%20slider%20full%20view.png?raw=true">

### Setting the right Material, Bit, and Cut settings

Before you start carving, you should make sure you have the correct settings.

On the top right corner, you can see a line of buttons for doing just that:<br/><br/>
<img alt="Material, Bit, Cut Settings" src="https://github.com/science-hack-day/hardware-wiki/blob/master/images/pre-carve%20settings.png?raw=true" width="75%">

Be sure to select the right material you're using:<br/><br/>
<img alt="Material Selection" src="https://github.com/science-hack-day/hardware-wiki/blob/master/images/Material%20settings.png?raw=true" width="50%">

And the bit size, the default bit we have available is 1/4" wide:<br/><br/>
<img alt="Bit Size selection" src="https://github.com/science-hack-day/hardware-wiki/blob/master/images/bit%20settings.png?raw=true" width="50%">

And lastly, cut settings. I recommend sticking with the default settings, but if you have done CNC milling before, feel free to adjust the settings:<br/><br/>
<img alt="Cut Size selection" src="https://github.com/science-hack-day/hardware-wiki/blob/master/images/cut%20settings.png?raw=true" width="25%">

### Ready to Carve??!!

1. To use the X-Carve, you might have to [install some drivers first](http://x-carve-instructions.inventables.com/xcarve2015/step16/) if you are using Windows.
If you're a Mac user, you're all set to go!

2. Plug in the USB cord from the X-Carve controller into your laptop:

3. Turn on the controller by pressing flipping this switch:

4. Click the 'Carve' button on the top left corner:
<img alt="Carve btn" src="https://github.com/science-hack-day/hardware-wiki/blob/master/images/carve%20btn.png?raw=true" width="50%">
 
***

5. Measure your material

When you get to this screen, measure the width of your material, and enter the thickness and material type in the fields.

<img alt="Measure material" src="https://github.com/science-hack-day/hardware-wiki/blob/master/images/XCarve%20-%20Measure%20material.png?raw=true" width="100%">

To measure the material thickness, you can [use a caliper](https://makezine.com/2015/11/13/how-to-use-your-digital-calipers-7-tips/):

<img alt="Caliper" src="https://i0.wp.com/makezine.com/wp-content/uploads/2015/11/Store-Tool-FowlerCalipers-CloseUp.jpg?w=612&ssl=1" width="50%">

***

6. Secure your materal

Next, you should make sure your material is properly secured onto the work surface.

![Clamp material screen](https://github.com/science-hack-day/hardware-wiki/blob/master/images/XCarve%20-%20Clamp.png?raw=true)

Make sure your material does not budge when you move it, and the router is not going to run into the clamps when it starts

![Clamp down material](https://github.com/science-hack-day/hardware-wiki/blob/master/images/XCarve%20Securing.JPG?raw=true)

***

7. Confirm the type of bit you will be using for your cut

![Confirm bit screen](https://github.com/science-hack-day/hardware-wiki/blob/master/images/XCarve%20-%20Confirm%20the%20bit.png?raw=true)

Our default bit is usually the 1/4" straight cut bit, which looks like this:

![1/4 bit](https://ballewsaw.com/media/catalog/product/cache/1/image/265x265/9df78eab33525d08d6e5fb8d27136e95/4/8/48-006.jpg)

You can use a pair of calipers to confirm the width of the bit if you are not sure.

***

8. Zeroing your machine

![Zeroing machine](https://github.com/science-hack-day/hardware-wiki/blob/master/images/XCarve%20zero%20machine.png?raw=true)

Use the arrows on the right side of the screen to move the router to the start position (bottom left corner) of your cut. Take care to choose a smaller step interval as the router moves closer and closer to the material, or else you might slam the router into the material, and throw off your calibration.

A properly homed router looks like this:
![zeroed](https://github.com/science-hack-day/hardware-wiki/blob/master/images/X-Carve%20Homing.JPG?raw=true)

***

9. Start Carving!

![Start Carving](https://github.com/science-hack-day/hardware-wiki/blob/master/images/XCarve%20start%20carving.png?raw=true)

Click on 'Raise Bit'.

Turn on the spindle:
![Turn on Router](https://github.com/science-hack-day/hardware-wiki/blob/master/images/XCarve%20On%20Off.JPG?raw=true)

Click 'Carve'!


## If BAD THINGS HAPPEN!

Pause the Carve from your laptop, Do Not Turn Off The Spindle before stopping the X-Carve!