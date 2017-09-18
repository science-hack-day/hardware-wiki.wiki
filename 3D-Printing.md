Source: [Noisebridge docs](https://www.noisebridge.net/wiki/3D_Printing)

== Monoprice Miniprinters ==

![Monoprice printer](https://images.monoprice.com/productlargeimages/270031.jpg)

We have a Monoprice Select Mini 3D Printer. Information on its specifications is found here: https://www.monoprice.com/product?p_id=15365. They key thing to note is it has a 12cm cube of buildable area. [http://mpselectmini.com/](MPSelectMini.com) has a wealth of information about them.

To print your file on the Monoprice Miniprinters, you can do it one of two ways. [http://downloads.monoprice.com/files/manuals/15365_Manual_160415.pdf Full instruction manual is available].

# Use the THREED 3D Printer Terminal.
# Install the Slic3r software on your own computer.

If you are new to 3D printing, you can start by printing a Science Hack Day logo fridge magnet which you can [https://www.thingiverse.com/thing:2540005 download from Thingiverse].

[[File:Noisebridge_logo.jpg]]

=== Printing on your own computer ===
* Install [http://slic3r.org/ Slicer].
* Download the [https://drive.google.com/file/d/0ByPjSf143rlyNXRLeTFMbWR2NHM/view Monoprice printer configuration file].
* Open Slicer and click File Menu --> Load Config Bundle..
* Select the previously downloaded config file.
* Verify important settings like (see [http://downloads.monoprice.com/files/manuals/15365_Manual_160415.pdf] of manual for more recommendation):
    * Printer Settings tab > bed size: 120mm x 120mm
    * Printer Settings tab > print size: 60mm x 60mm
* Turn your STL file into a GCODE file with the MONOPRICE settings before putting the GCODE onto an SD card and putting it into the monoprice printer.

=== Printing on the Threed ===

1. Open the Slicer app

[[File:00_slicer.PNG]]

2. In the slicer window, click Add...

[[File:01_slicer_window.PNG]]

3. Choose the file you want to print (there is a test file in /Documents/Slic3r/noisebridgelogo2.stl which you can [http://www.thingiverse.com/thing:8751 download from Thingiverse])

[[File:03_slicer_add_documents_slicer.PNG]]

4. Select the noisebridge logo file or your own.

[[File:04_noisebridge_logo_file.PNG]]

5. The file shows up in the preview window.

[[File:04_slicer_imported.PNG]]

6. Click "Export G-code" to export the g-code file to the SD card (inserted in the computer).

Note: Don't use the path as shown on screen, pick the "F:" drive. Sometimes, the SD-card isn't recognized unless you take out the adapter, insert the SD-card into that and put the whole module in!

[[File:05_export_gcode.PNG]]

7. Remove the SD card from the micro SD card adapter in the Threed computer.

8. Insert SD card gently into a slot on the right side of the 3D printer.

9. Move the knob till it points at Print and push it like a button.

9. Turn the knob to Choose the file you want to print and push it like a button.

10. Push the button to print.

11. Watch the progress screen till the temperatures heat up the extruder and platform to the target temperatures (this will take a while so be patient).

12. The printer will start printing.

13. Wait for it to finish and enjoy your finished item by scraping it off the build platform with a thin piece of metal.

14. If the blue masking tape is damaged in the process, remove it and apply some fresh masking tape to the printer surface.

=== Printing from your own laptop ===
# Software Installation
## Download and install [http://www.ftdichip.com/Drivers/VCP.htm FTDI Drivers].
## Download and install [http://replicat.org/download ReplicatorG].
# Software Configuration
## Open ReplicatorG.
## Choose the menu '''File > Open...''' and select the STL file you want to print (It will probably be in your downloads folder if you got it from a web site like Thingiverse.).
## Choose the menu '''Machine > Machine Type > The Replicator Dual'''.
## Choose the menu '''Machine > Connection (Serial port) > /dev/tty.usbmodem1411'''.
## 
# Generate GCode from your STL file.
# Click Connect to device. (If you have trouble, see Connection Troubleshooting below.)

* Connection Troubleshooting
** Connection error: The serial port named '/dev/tty.usbmodem1411' could not be found.
*** It may not be turned on and plugged in.
* Printing Troubleshooting
** It stops printing midway through.
*** Are you browsing the Internet memes with Replicator in the background? It can't print very far in the background. Alt-tab/command-tab to bring ReplicatorG to foreground every time it stops and it will resume. This is one of the main reasons to start using the SD card to print: You can use your computer for other things without slowing down or stopping prints.

=== Printing from an SD card ===
# Put files ending in .gcode on an SD card
# Insert SD card into the side-facing slot on the front right side of the case. 
# Press DOWN ARROW till you reach Print from SD card
# Press CENTER SELECT


=== Printing from the [[Threed]] printstation PC ===
A [[Threed]] printer computer station is connected to the printer.

=== Filaments ===
There are many colors of filament spools to use for printing projects. Take note of which plastic type your filament is and choose settings appropriately. The wrong plastic can damage the printer and make your prints look look like drek.

==== ABS Plastic ====
* Feedrate: 80
* Travel feedrate: 80
* Temperature: 230 degrees C
* Print on yellow kapton tape
* Smells like cancer

==== PLA Plastic ====
* Feedrate: 80
* Travel feedrate: 100
* Temperature: 180 degrees C
* Print on blue painter's tape
* Smells like Canadian maple syrup
