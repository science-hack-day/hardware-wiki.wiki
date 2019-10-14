Source: [Noisebridge docs](https://www.noisebridge.net/wiki/3D_Printing)

# Qidi X-max 3D Printer

![Qidi X-max 3D Printer](https://images-na.ssl-images-amazon.com/images/I/61mH21b3wcL._SL1000_.jpg)

We have a Qidi X-max 3D Printer.
Information on its specifications is found here:
https://www.amazon.com/Large-Intelligent-Industrial-Grade-Printer/dp/B07JBXVCWG.

The full instruction manual is found in the plastic envelope next to the printer.

They key thing to note is it has 11.8''x9.8''x11.8''(300x250x300mm) of buildable area.

If you are new to 3D printing, you can start by printing a Science Hack Day logo fridge magnet which you can [download from Thingiverse](https://www.thingiverse.com/thing:2540005).

![Science Hack Day Logo rendering](https://github.com/science-hack-day/hardware-wiki/blob/master/images/shd%20thingiverse.jpg?raw=true)

## Installing Software on your laptop, 
Download the following software, decompress the zip file, and install the application.
* For Macs:
  * Download this file: https://www.dropbox.com/s/tle6df2f2j8l36h/QIDI-Print%205.1.18.zip?dl=0
  * Detailed instructions here: https://www.dropbox.com/s/fs5r5xn08b0c92b/X-max%28Software%29Mac.pdf?dl=0

* For Windows:
  * Download this file: https://www.dropbox.com/s/99e03ksti38e597/Qidi%20Setup%205.1.18.exe?dl=0
  * Detailed instructions here: https://www.dropbox.com/s/s3j1fddk5cnva1l/X-max%28Software%29.pdf?dl=0

* Double-click the zip file to decompress and install.

![Decompress the File](https://github.com/science-hack-day/hardware-wiki/raw/master/images/x-max/1.Decompress.03.18%20PM.png)

## Running the Print on your Laptop

1. Double-click the QIDI-Print icon to open the app; Select "X-MAX" Printer:

![Double Click App and Select Printer](https://github.com/science-hack-day/hardware-wiki/raw/master/images/x-max/2.Select%20Printer.05.00%20PM.png)

2. Import the file (.STL format) you want to print (there is a [test file](https://www.thingiverse.com/thing:2540005) you can download from Thingiverse, or you can select your own) by clicking on the File icon on the top left corner, and selecting your file.

![Import File](https://github.com/science-hack-day/hardware-wiki/raw/master/images/x-max/Import%20your%20file.png)

3. Select the following settings:
  * Material: PLA
  * Config: Fine
  * Layer Height: 0.2 mm
  * Infill: 15%
  * Add Support: Leave unchecked unless your print has any over-hanging elements.

  You probably don't need to tweak any of the rest of the settings.

![Select Settings](https://github.com/science-hack-day/hardware-wiki/raw/master/images/x-max/Print%20Settings.png)

5. Click Prepare on the bottom-right corner

![Click Prepare](https://github.com/science-hack-day/hardware-wiki/raw/master/images/x-max/Click%20Prepare.png)

6. Click the Wifi icon on the bottom-left corner, enter the following credentials, and click the Paper Airplane Icon:
IP Address: [Insert IP]
Choose Name: [Insert Name]

![Send to Wifi](https://github.com/science-hack-day/hardware-wiki/raw/master/images/x-max/Send%20to%20Wifi.png)

## Additional Features:

(A) Introduction of Mouse Function:
- Left Button: Click to select and drag the model for operations

[Mouse Guide](https://github.com/science-hack-day/hardware-wiki/raw/master/images/x-max/3.Mouse%20Guide.05.41%20PM.png)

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

### ABS Plastic - We're not allowing ABS at this venue, as there isn't good venting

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
