Source: [Noisebridge docs](https://www.noisebridge.net/wiki/3D_Printing)

# Monoprice Miniprinter

![Monoprice printer](https://images.monoprice.com/productlargeimages/270031.jpg)

We have a Monoprice Select Mini 3D Printer.
Information on its specifications is found here:
https://www.monoprice.com/product?p_id=15365.

The full instruction manual is found here:
http://downloads.monoprice.com/files/manuals/15365_Manual_160415.pdf

They key thing to note is it has a 12cm cube of buildable area. [http://mpselectmini.com/](MPSelectMini.com) has a wealth of information about them.

If you are new to 3D printing, you can start by printing a Science Hack Day logo fridge magnet which you can [download from Thingiverse](https://www.thingiverse.com/thing:2540005).

![Science Hack Day Logo rendering](https://github.com/science-hack-day/hardware-wiki/blob/master/images/shd%20thingiverse.jpg?raw=true)

## Installing Software on your laptop
* Install [Slicer](http://slic3r.org/).
* Download the [Monoprice printer configuration file](https://drive.google.com/file/d/0ByPjSf143rlyNXRLeTFMbWR2NHM/view).
* Open Slicer and click File Menu --> Load Config Bundle..
* Select the previously downloaded config file.
* Verify important settings like (see [manual](http://downloads.monoprice.com/files/manuals/15365_Manual_160415.pdf) for more recommendations):
    * Printer Settings tab > bed size: 120mm x 120mm
    * Printer Settings tab > print size: 60mm x 60mm
* Turn your STL file into a GCODE file with the MONOPRICE settings before putting the GCODE onto an SD card and putting it into the monoprice printer.

## Running the Print on your Laptop

1. Open the Slicer app

![Slic3r logo](https://github.com/science-hack-day/hardware-wiki/blob/master/images/1.Slic3r%20app%20logo.png?raw=true)

2. In the slicer window, click Add...

![Slicer Window 1](https://www.noisebridge.net/images/1/1e/01_slicer_window.PNG)

3. Choose the file (.STL format) you want to print (there is a [test file](https://www.thingiverse.com/thing:2540005) you can download from Thingiverse, or you can select your own)

![Add Documents](https://github.com/science-hack-day/hardware-wiki/blob/master/images/select%20file.png?raw=true)

4. The file shows up in the preview window.

![Slicer imported view](https://github.com/science-hack-day/hardware-wiki/blob/master/images/preview%20file.png?raw=true)

5. Click "Export G-code" to export the g-code file to the SD card (inserted in the computer).

Note: Don't use the path as shown on screen, pick the "F:" drive. Sometimes, the SD-card isn't recognized unless you take out the adapter, insert the SD-card into that and put the whole module in!

![Export G-code](https://github.com/science-hack-day/hardware-wiki/blob/master/images/export%20g-code.png?raw=true)

7. Remove the SD card from the micro SD card adapter in the Threed computer.

8. Insert SD card gently into a slot on the right side of the 3D printer.

9. Move the knob till it points at Print and push it like a button.

9. Turn the knob to Choose the file you want to print and push it like a button.

10. Push the button to print.

11. Watch the progress screen till the temperatures heat up the extruder and platform to the target temperatures (this will take a while so be patient).

12. The printer will start printing.

13. Wait for it to finish and enjoy your finished item by scraping it off the build platform with a thin piece of metal.

14. If the blue masking tape is damaged in the process, remove it and apply some fresh masking tape to the printer surface.

## Filaments
There are many colors of filament spools to use for printing projects. Take note of which plastic type your filament is and choose settings appropriately. The wrong plastic can damage the printer and make your prints look look like drek.

### ABS Plastic
* Feedrate: 80
* Travel feedrate: 80
* Temperature: 230 degrees C
* Print on yellow kapton tape
* Smells like cancer

### PLA Plastic
* Feedrate: 80
* Travel feedrate: 100
* Temperature: 180 degrees C
* Print on blue painter's tape
* Smells like Canadian maple syrup

## 3D Modeling Software
* [Inkscape](https://inkscape.org/en/): for making 2D dxf files
* [OpenSCAD](http://www.openscad.org/): for making 3D STL files
* [Tutorial for converting 2D dxf files to 3D extrusions](http://repraprip.blogspot.com/2011/05/inkscape-to-openscad-dxf-tutorial.html)
* [Useful Slic3r Settings](http://manual.slic3r.org/simple-mode/simple-mode)
