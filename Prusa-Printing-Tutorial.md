This is a tutorial on using Prusa 3D printers for multi-material printing.
The information here is based on a training attended by Tomáš and Luis.

## 0. What the heck?

* To turn on the printer, use the black 0/1 switch on the side.
* To use the menu, use the orange button (called **knob**) on the front: press to select, move (counter)clockwise to go up/down in the menu.

## 1. Setting up a printer (for 1<sup>st</sup> use / after moving)

1. **Clean** the printing bed (floor) with isopropyl alcohol or a window cleaner.
1. Clean the nozzle, i.e., remove any dried filament from the nozzle.
1. Calibrate: turn on the printer, go to menu, select **Calibrate Z** (calibrating X/Y is not necessary).
1. Preheat the printer: go to menu, select **Preheat**, select **PLA** (or whichever filament type you want to un/load, the filament type should be written on the side of the coil!).
1. Wait until the **correct temperatures** are met!
1. If there is already a filament inserted and you want to remove it: go to menu, select **Unload filament ##** (numbered from left to right), remove the filament.
1. Load new filaments one by one: use pliers to create an arrow-like tip on the end of the filament, then go to menu, select **Load filament ##**, slowly push the filament into the input (should be located on the bottom of the black&orange boxes on the top of the printer) and wait until the motor loads the filament.

## 2. Printing a file

When the printer is set up according to the previous steps, we can proceed to print a file.

1. Make sure the printing bed is clean and all necessary filaments are loaded, if not, you can follow some of the steps from the previous section.
1. The file to be printed has to be copied on an SD card (included in the printer).
1. Go to the menu of the printer, select **Print from SD**, select the file. There are already a few files preincluded on the card, there should be a time necessary to print them included in the file names.
1. Always verify the quality of the first printed layer: while printing, go to menu, select **Live Adjust Z**, and adjust the Z height in runtime so that the first layer is smooth as shown in the picture. Once you are satisfied, leave the printer finish printing the rest of the object. In case the first layer is too bad, press the orange **X** button to cancel and reset the printer. Then repeat the printing from the beginning.
![First layer quality](https://www.prusaprinters.org/wp-content/uploads/2018/04/first_layer.jpg)

## 3. Using the Slicer
TODO