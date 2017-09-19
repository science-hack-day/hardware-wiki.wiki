Source: [Noisebridge docs](https://www.noisebridge.net/wiki/3D_Printing)

# Monoprice Miniprinters

![Monoprice printer](https://images.monoprice.com/productlargeimages/270031.jpg)

We have a Monoprice Select Mini 3D Printer. Information on its specifications is found here: https://www.monoprice.com/product?p_id=15365.
They key thing to note is it has a 12cm cube of buildable area. [http://mpselectmini.com/](MPSelectMini.com) has a wealth of information about them.

To print your file on the Monoprice Miniprinters, you can do it one of two ways. [Full instruction manual is available](http://downloads.monoprice.com/files/manuals/15365_Manual_160415.pdf ).

* Use the THREED 3D Printer Terminal.
* Install the Slic3r software on your own computer.

If you are new to 3D printing, you can start by printing a Science Hack Day logo fridge magnet which you can [download from Thingiverse](https://www.thingiverse.com/thing:2540005).

![Science Hack Day Logo](http://sciencehackday.org/images/logos/logo.png)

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

![Slicer App logo](https://www.noisebridge.net/wiki/File:00_slicer.PNG)

2. In the slicer window, click Add...

![Slicer Window 1](https://www.noisebridge.net/wiki/File:01_slicer_window.PNG)

3. Choose the file you want to print (there is a test file in /Documents/Slic3r/noisebridgelogo2.stl which you can [http://www.thingiverse.com/thing:8751 download from Thingiverse])

![Add Documents](https://www.noisebridge.net/wiki/File:03_slicer_add_documents_slicer.PNG)

4. Select the shd logo file or your own.

![Add Documents](https://thingiverse-production-new.s3.amazonaws.com/renders/d0/af/02/48/62/f5467c8f47a4b2db963ce4a08abb8871_preview_featured.jpg)

5. The file shows up in the preview window.

![Slicer imported view](https://www.noisebridge.net/wiki/File:04_slicer_imported.PNG)

6. Click "Export G-code" to export the g-code file to the SD card (inserted in the computer).

Note: Don't use the path as shown on screen, pick the "F:" drive. Sometimes, the SD-card isn't recognized unless you take out the adapter, insert the SD-card into that and put the whole module in!

![Export G-code](https://www.noisebridge.net/wiki/File:05_export_gcode.PNG)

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
