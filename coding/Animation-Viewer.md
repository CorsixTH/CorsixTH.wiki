![Screenshot of CorsixTH in action](http://www.corsix.org/TH/AnimView01.png)

Included in CorsixTH is a tool called AnimView, which can be used to view the animation files of the original Theme Hospital game (or the demo version).

#### Running AnimView

When you open this program you first see a dialog that asks if you want to launch animation view.  If you select no it will open the sprite viewer, so select Yes.  
You then have to select the directory for the theme hospital data, typically this will be in Hospital\Data or Hosp\Data.  Use the browse button to navigate to this location or just type it in the box.  Now you can cycle through all the available animations, you can play around ticking different options to see the effects - don't worry as you cannot break anything.

#### AnimView crashes when trying to load animation files from the Theme Hospital folder

If you have performed the export function in AnimView in the past then this could be the problem as the animation viewer will now want to load those files it created. If you want to revert back to just loading the standard files from theme hospital (and resolve this problem) you need to remove the file VSPR-0.xml from the Theme Hospital folder. You can find this file in Hospital\Data or Hosp\Data. When you find this file you can either delete it or move it to another folder.  Then try to use AnimView and it should revert back to loading the theme hospital animations and resolve this issue. See [issue 1579](http://code.google.com/p/corsix-th/issues/detail?id=1579).

#### Compilation

#### Linux

You will need wxWidgets and specifically the tool `wx-config`, which can be found in the `libwxgtk2.8-dev` package. With this installed, simply compile and run:
    cd AnimView
    make
    ./AnimView