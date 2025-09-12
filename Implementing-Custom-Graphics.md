This page teaches you how to add custom graphics to the CorsixTH.

* [Required Files](#req)
* [Converting the image](#converting)
* [Inserting BMP in the binary file](#insertbmp)
  - [Inserting graphics into aux_ui.dat](#auxuibinary)
  - [Creating your own binary graphics files](#custombinary) 
* [Viewing custom graphics](#view)

<a name="req"></a>
# Required applications and files

<a name="editor"></a>
1. Any bitmap editor that supports binary .pal files. I will use [Usenti](https://www.coranac.com/projects/usenti/) in this tutorial.
<a name="pal"></a>
2. [Binary palette](https://drive.google.com/file/d/1ctRAE9N-8fI-fjrwUXoB__bRbdiue6vY/view?usp=sharing) that includes Theme Hospital colors

<a name="converting"></a>
# Converting the image
Keep in mind maximum image size is 255x255.

I will use this image as an example:

![Graphics](https://github.com/user-attachments/assets/c9dad5fe-0853-4333-bcb2-fe7667956159)

1.1. If your image has transparent pixels in it, you should replace them with RGB(255,0,255) color, like that:

![Graphics](https://github.com/user-attachments/assets/02300cba-41c9-46e2-a3cc-8257e14d7170)

1.2. Open usenti, open your image and copy it in the clipboard.

1.3. Click Image → Import, then select [palette](#pal) that you has downloaded. It should be named `themehospital.pal`. 

1.4. Make sure your imported palette looks same as this, then click OK:

![PaletteImport](https://github.com/user-attachments/assets/1c3b9d7f-e357-4d9a-849e-a4ac714c336d)

1.5. Colors may appear glitched. If that happened, paste your image from clipboard and colors will get proper again
 Keep in mind they will be thresholded unless they already are).

Output

![GraphicsFinished](https://github.com/user-attachments/files/22306709/graphics_ready.bmp)

1.7. Save your image as BMP. This window will pop up, values must be same as these:

![BMPExport](https://github.com/user-attachments/assets/da4d9aac-eac6-409e-9e0a-0031dab923a5)

<a name="insertbmp"></a>
# Inserting BMP in the binary file

Once you done with bmp, it is time to make binary.

2.1. Make a new directory for creating binary files (I am going to name it CTH Graphics), and another directory inside called `Bitmap`.

Now i am going to show you process of creating graphics for both `aux_ui.dat` (File for most of CTH custom graphics) and your own.

<a name="auxuibinary"></a>
## Aux_ui

2.2.1. Download every single image file and `aux_ui.spec` file from CTH Github and paste it all in `<CTH Graphics>/Bitmap`.
Dont forget to paste your graphics in this folder, too.

2.2.2. Add your graphics filename in `aux_ui.spec`. It should look like this:
  
```
  < ... >
  sprites = { -- one bmp per line
    < ... >
    "map_cell_outline_west.bmp",
    "toolbar_machinemenu_idle.bmp",
    "toolbar_machinemenu_pressed.bmp",
    "your_graphics.bmp",
  },
  < ... >
```
<a name="custombinary"></a>
## Custom binary graphics
2.3.1. Download `example.spec` file from CTH Github and paste it in `<CTH Graphics>/Bitmap`.
You can rename it as you wish.

2.3.2. Add your graphics filename in your spec file. You can also rename `output_tab` and `output_dat`.
```
  < ... >
  sprites = { -- one bmp per line
    "your_graphics.bmp",
  },
  < ... >
  output_tab = "example.tab"
  output_dat = "example.dat"
```

2.4. Run script in the root folder
```lua
makeSheet("bitmap/your.spec")
```

2.5. Copy .dat and .tab files into CTH root. Now you can use them!

<a name="view"></a>
# Viewing custom graphics
To check if everything is good with custom sprite, you can use sprite viewers.
In this article i will use sprite viewer which is accessible via CTH in-game menu (Debug → Sprite viewer).
It shows graphic files from TH so you will have to copy paste your .dat and .tab files in `<TH Root>/Data>` before
going in sprite viewer.

Last one is our image, as you can see everything worked perfectly.
![SpriteViewerWithNewGraphics](https://github.com/user-attachments/assets/b5e1e4af-4580-4639-b743-4e5a66a87f76)