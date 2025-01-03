Part of the DHGR ToolKit, DHGRRGB is the RGB image converter capable of converting true color 24 BPP images and displaying them on the 128K Apple IIe and //c DHGR screen as a close facsimile to the original. Of course it isn't possible to truly display full color images on the Apple's DHGR screen, but with a clever algorithm we can get pretty good results.

First, you will find the DHGRRGB conversion tool in the `dhgr.tk/utils` directory. There are some sample images already converted into a format digestible to DHGRRGB. But, should you want to format your own image for conversion, here are the simple steps to follow:

## Converting A Source Image

1. Download and install [The Gimp](https://www.gimp.org/) on your modern computer.
2. Find a digital image you want to convert.
3. Load image into The Gimp.
4. Do whatever photo editing operations you want to get the image you want to display, such as cropping. Remember the Apple IIe has a 4:3 aspect ration screen, so don't pick a portrait photo to convert without cropping it first.
5. Go to the image scaling dialog box from the `Image==>Scale Image...` drop down menu item.
6. Set the Width to 560 pixels.
7. Click the link icon between Width and Height so the image can be scaled to an arbitrary dimension.
8. Set the Height to 192 pixels.
9. Click the `Scale` button to re-scale the image. The image *must* be this dimension or it won't convert.
10. Make sure the pixel precision is 8 bits from the menu: `Image==>Precision`
11. From the menu: `File==>Export As...` to open the dialog box to export the image.
12. Enter a filename with `.PNM` extension.
13. Ensure the formatting is `Raw` when the `Export as PNM` dialog is displayed.

Let's take this image:

![Original](https://github.com/dschmenk/SHR-NTSC/blob/master/images/racecar.JPG)

It will be scaled to:

![Scaled](https://github.com/dschmenk/PLASMA/blob/master/doc/racecar-scaled.JPG)

## Importing Image into Apple

1. Import the `.PNM` image file into a ProDOS disk image. You will need at least an 800K image as the file size is larger than will fit on a 140K 5 1/4 floppy. 
2. Use one of the many tools to place the `.PNM` image file. For this tutorial, `/PLASMA2/DHGR.TK/UTILS/SAMPLES` in the [PLASMA-2.20.po](https://github.com/dschmenk/PLASMA/blob/master/images/apple/PLASMA-2.20.po) disk image.