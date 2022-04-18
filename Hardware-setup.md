## Printing the Part

***

First, you'll need to print the files in the [Hardware folder](https://github.com/Nathan22211/3DPrintColorizer/tree/main/Hardware) For the pen arm and holder, you'll need to print the right parts for your printer.

For a stock **ender 3** printers, there's a pen holder and arm for your specific version (1 or 2). Both are in the hardware folder. These are untested with the stock Ender 3 S1.

For an ender 3 with a **custom print head**, or for any other cartesian printer. You'll want a BLTouch mount made for your printer and print head to use as the pen holder arm. You can use your own BLTouch mount, the one that came on your print head, or one from sites like Thingiverse or Printables. You'll also need to print a fitting pen holder from [This folder](https://github.com/Nathan22211/3DPrintColorizer/tree/main/Hardware/BLTouchPenHolder). It should be far enough from the bed to where you can see the entirety of the felt part of the marker when it's touching the bed, usually about 4mm above the surface. This will probably require trial and error.

![pen_x](https://user-images.githubusercontent.com/35241068/163791031-66c9299e-802d-4d0a-bc7e-c2cada51f30d.jpg)
_Clearence needed for the X axis_
![pen_z](https://user-images.githubusercontent.com/35241068/163791372-337e6b53-2cf4-402e-9c47-6f51fd41ff03.jpg)
_Clearence needed for the Z axis_

It's advised to print the rack and the BLTouch pen holders with a brim or raft so they don't warp. For working with six colors you'll need 6 pen caps. The rack and the parts for the pen holder arm.

There are 2 variants of the pen holder, one for Sharpies only and one for Sharpies, Amazon Basics markers, and Shuttle Art markers. The latter is a bit loose for Sharpies, so it's advised to use the first one if you'll only going to use Sharpies
![PartOrientation](https://user-images.githubusercontent.com/35241068/163792217-e2812a97-6d5c-481d-91af-1982a31007f9.png)
_recommended print oreintation_

## Preparing the pens

***

To prepare the markers for printing, place the end caps on the back of the pens. It should hold it tightly and not slip off easily.
![PenCap](https://user-images.githubusercontent.com/35241068/163792435-822b3bb3-99b1-4c55-88c9-cdb55a5bd0ef.jpg)
_pen with end cap_

## Mounting the pen holder

***
# For stock ender 3s

You'll need to mount the pen holder on the extruder head first. To do so you'll need to unscrew the two screws in the picture.
![Setup1](https://user-images.githubusercontent.com/35241068/163792905-75a9f91f-002b-4b7f-b4ef-d09212b3bb18.jpg)
_location of the screws_

Now put the mounting part in place and screw everything back in. After that, you can mount the pen holder with 3 M2-sized screws.
![Setup2](https://user-images.githubusercontent.com/35241068/163793228-1ad83bd5-1612-464f-b93f-e84ef77c3fc8.jpg)
![Setup3](https://user-images.githubusercontent.com/35241068/163793328-57c5cb85-67cf-4e1f-a21f-e5f562d3dd07.jpg)
_pen holder setup_

Make sure the markers can slide out of the holder easily. If not, you may need to sand down the piece a bit.
![Setup4](https://user-images.githubusercontent.com/35241068/163793459-284b4602-e108-4582-9b67-9e7cdce6b2a2.jpg)
![Setup5](https://user-images.githubusercontent.com/35241068/163793480-a5eea27b-4ea2-4086-bd22-b66112965182.jpg)
_pen in pen holder_

## For other BLTouch compatible printers

***
In case you don't have an Ender 3 with a stock print head, you'll need to mount the pen arm using a BLtouch mount. After that, you can screw on the arm from the top as shown here. Screws sizes up to M4 have been tested for mounting the holder to the arm.
![bltouchmount](https://user-images.githubusercontent.com/35241068/163793815-fd9beb3d-8d7d-40be-ba12-9c66ab6e83a6.jpg)
_pen holder screwed to BLTouch mount_

## mounting the pen rack
The pen rack needs to be mounted to the upper t-slot profile of your printer.
![PenRack](https://user-images.githubusercontent.com/35241068/163794294-588e9d5f-1d20-47c9-9f6e-4da2778843ec.jpg)
_pen rack mounted with screws_

For an **Ender 3**, you should have 2 spare screws and t nuts you can use for that.

If you don't have those spare, or you **don't have an Ender 3**, you can mount the rack with zip ties.
![rack_ties](https://user-images.githubusercontent.com/35241068/163795297-089b2dc3-b75d-4bb7-87e4-cb554bbe0a9c.jpg)
_rack mounted with zip ties_

It's important to note that when mounting the pen rack you need to make sure that a pen sitting in the holder can be easily slid in and out of the individual holders. If not, you need to reposition the rack till it fits
![penPos1B](https://user-images.githubusercontent.com/35241068/163844692-64b5bfd9-a35d-4631-ba6f-5cd477002dc4.jpg)
_first pen position_
![penPosLast](https://user-images.githubusercontent.com/35241068/163844731-95e6190c-4c53-4adc-8993-2847b50dc017.jpg)
_last pen position_

To reduce stress on the bowden tube, it's advised to place the rack as far to the left as possible.

## Tuning the Z-axis speed

***
When changing the pens the print head does a lot of Z travel, far more than normal. To greatly speed up the painting process, it's advised to increase your printer's max Z-axis speed. Where this setting is varies by printer and firmware build but is usually under your configuration menu, make sure to save the setting as well.

It's important to note that this can cause the Z rod to squeal when moving downward. In this case, you may want to spray some WD40 on your Z rod or put some grease on it.