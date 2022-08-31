# Controls Summary

- **Left Mouse Button**: Click or drag to paint tiles on to the map using the current brush.
- **Right Mouse Button**: Click or drag to set the brush to the tile(s) under the cursor. 
- **3rd Mouse Button**: Click and drag to scroll the map.
- **Arrow keys**: Move around the map while you are working on it at the Map Editor.

# Basic Map Editor Usage (Floors)

When you launch the map editor, you should initially see something like the following:

![First load](https://user-images.githubusercontent.com/22282491/186958210-a8a31081-1254-4802-89c9-aa0ef2055981.png)

The map can be scrolled by holding down the middle/3rd mouse button and dragging, or by using the arrow keys on the keyboard. The floating window is the tool panel. It can also be moved around the screen by clicking and holding the left mouse button.

To begin making a map, switch to the "Inside" tab, click on one of the tiles in the gallery, and then click a tile or drag out a rectangle on the map (using the left mouse button). The result should be something along the lines of:

![Floor Example](https://user-images.githubusercontent.com/22282491/186958643-b175bb1a-9af9-4a0f-86a0-4b34dffe4e17.png)

The same click or click-and-drag technique is how all floor tiles are placed. This applies to the Inside, Outside, Foliage, Hedgerow, Pond and Road tabs.

# Painting Walls

Walls are painted in a similar way to floors: switch to the "North wall" or "West wall" tab, pick a wall tile from one of the galleries, and then you can click to place a single wall tile or click and drag it in a line that matches the orientation of the wall. However, unlike floors, you cannot draw rectangles with walls and must switch between the North and West facing walls.

![Wall Example](https://user-images.githubusercontent.com/22282491/186959612-380e2960-ed5e-4d62-98fd-c3b048dc4ecf.png)

# Removing Walls
To delete a wall, select "Delete walls" from the lower half of the tool window. You can now click or and click-and-drag in the same way that the wall was painted. Make sure that you are clicking on the tile below the wall and not the wall itself.

![Delete Wall](https://user-images.githubusercontent.com/22282491/186960615-86378070-04bd-4d0e-8bc9-4e2fd0352394.png)


# Entrance Doors

No hospital looks complete without a set of entrance doors. Slightly counter-intuitively, entrance doors do not appear in the tool window. Instead, they appear as two small wall pieces, and the doors themselves will be automatically created between them. 

When you place an entrance you MUST place it over 3-tile gap in the walls instead of trying to place it over existing walls, otherwise there will be a piece of wall in the middle that will break your entrance.

![Entrance](https://user-images.githubusercontent.com/22282491/186960798-a0b11eb0-d726-4901-81d3-22543e272546.png)


# Helipads

To allow for in-game emergencies to happen on your own maps, there must be the helipad on the map for the emergency helicopter to land at. A helipad is a 5x5 region of the map made up of two distinct floor tiles in an "H" pattern. Fortunately, the editor provides a shortcut for you that allows you to create the exact pattern required.

![Heliport](https://user-images.githubusercontent.com/22282491/186961754-1137bfa0-a5f7-48db-baa1-a55eeed26f51.png)

There is a second stage that is required to make the helipad work. You must tell the game which helipad belongs to which player. This is primarily to support multiplayer maps, but is still required for single player maps. All you need to do is select the "Heliport 1" tab and then click in the middle of the already placed helipad.

![Heliport 2](https://user-images.githubusercontent.com/22282491/186966460-80ee9ea2-ffc3-49b0-b88f-454179abd015.png)

Be careful: If you still have the "Heliport 1" tab selected when interacting with the top menu you might accidentally place the helipad locator tile out on the grass somewhere. It is best to select another tool before saving your map.

You can probably guess that the same steps must be followed to place the helipad locator tiles for other players for multiplayer maps, but you need to remember to adjust the "Player Count" using the top menu.

![Player Count](https://user-images.githubusercontent.com/22282491/186966942-eeb2a6d3-15a2-44ae-9fe1-3075d30ca2c4.png)

WARNING: In versions prior to 0.67 setting the player count to 4 will make map unable to be loaded again. Stick with solo player maps in earlier versions of the game.

Don't forget to connect your helipad to the hospital using the path tiles too, otherwise the emergencies won't work.


# Default Camera Position

When a map is loaded, either in-game or in the editor, the camera will be set to a certain camera position. You can, and should, tell the game where you want the camera to be positioned. You do this using the "Camera" tabs. There are four of them, one for each player in a multiplayer game. To set the camera position simply select a Camera tab and then click a location in the map. It doesn't have to be inside the first plot of land, but that is usually a good idea.

![Camera](https://user-images.githubusercontent.com/22282491/186968841-f185ada2-957a-479c-a17a-aaead3a1b16b.png)


# Parcels of Land

One important, but invisible, part of a map are the purchasable parcels of land. Each tile in the map has a parcel number associated with it. Parcel number 0 is considered the outside, parcel number 1 is player 1's initial piece of the hospital site, and other parcels are purchasable pieces of land. For a map to be playable, part of it must be painted as parcel number 1, and for a map to be interesting, other parts should be painted as supplementary parcels. Parcels are made visible when you select any of the Parcel tools. Any tiles belonging to Parcel 0 (outside) are not labelled with a 0, so if there's no number on a tile then it is considered outside.

![Parcels](https://user-images.githubusercontent.com/22282491/186969492-198cb2c3-9171-49e8-9e1c-0fefde34ce59.png)


# Road decoration

The roads that run down the sides of a lot of levels are completely optional. Patients and VIPs will treat them like any other outdoor tile. You are free to experiment with the layouts of the roads and all of the associated tiles, but if you want to copy the original game's road design then it looks something like this:

![image](https://user-images.githubusercontent.com/22282491/187748019-d6d88230-8f1f-4fb3-a632-ca1eb5f77a95.png)


# Final Checks

A valid game map needs to have some outdoor path connecting the edge of the map to your hospital entrance. Here's a quick list of other things you can check to make sure your map plays as smoothly as possible:

* Parcel 1 has been set on every square of the main hospital building
* Additional parcel numbers are set on every square of additional hospital buildings that the player can purchase
* The default camera position has been set correctly, ideally near the main entrance.
* A valid helipad that connects to the path that leads to the Parcel 1 building.
* The helipad has the Heliport 1 flag assigned to it.
* Additional helipads for a multiplayer map, if applicable, are set up in the same way


# Playing your new map

Once you've saved your map you will have a new .map file in the folder you chose to save it to. To turn that map into a fully playable level you should follow the guide to creating [Custom Levels](https://github.com/CorsixTH/CorsixTH/wiki/Custom-Levels)


# Advanced Painting

To set the brush without explicitly choosing a tile from the gallery, right click on a tile in the map. This will set the brush to the tile under the cursor. You can use this to quickly correct mistakes or to save yourself from having to look through the menus to find a tile you have already placed.

You can also click and hold the right mouse button to drag out a rectangle of tiles to select. This allows you to copy and paste larger areas at once, which can be very helpful for alternating floor patterns or outdoor decoration.

![Repeat](https://user-images.githubusercontent.com/22282491/186967544-3066282c-5934-4c18-9fa8-4013b4f79288.png)

If you have started painting, but decide that you want to cancel the paint, then you can. To do this, expand the paint rectangle to larger than just a single tile, then reduce it back down to a single tile, and then return the mouse cursor to the middle of the tile. This will reduce the paint rectangle to an empty rectangle, at which point the left mouse button can be released and no painting will be done.

To paint patterns, a feature called repeat-interval can be used. To use this, start painting a rectangle, and then with the left mouse button still held down, click the right mouse button. The distance (in whole tiles) between the origin of the paint rectangle and the position of the right click determines the repeat interval.


## Standard Grass Pattern

To paint a region of grass in the same style as the original game, start by painting a rectangle of one grass tile then paint over the same rectangle with a different grass tile, but using the repeat interval feature. To do this, start the rectangle in the same place, then with the left mouse button still held, right click in an adjacent tile, then proceed to drag to the opposite corner of the rectangle, then release the left mouse button:

![Alternate2a](https://user-images.githubusercontent.com/22282491/187023278-81a6116e-38a2-43a9-bcc5-aa911df26c81.png)
![Alternate2b](https://user-images.githubusercontent.com/22282491/187023589-f288d3c9-0c28-42c9-93ef-ed4560c70ecf.png)



## Alternating Floor Pattern

Another possible use of the repeat-interval feature is to create a pattern of alternating floor tiles. To do this, place any number of tiles in whatever shape you wish to repeat and then click and hold the right mouse button to select all of them:

![GridA](https://user-images.githubusercontent.com/22282491/187026121-26f617a1-2a0c-4704-b5f5-786a3b28d582.png)

Then, starting from anywhere in the map but in this case starting from the top corner, click and hold the left mouse button as you drag over the area you want to paint over

![GridB](https://user-images.githubusercontent.com/22282491/187026148-97119dd4-f0ad-4668-acd6-00f0cf361727.png)

Finally complete the pattern by releasing the left mouse button.

![GridC](https://user-images.githubusercontent.com/22282491/187026155-95b81d94-7be3-4738-a8ae-4afec6b9059c.png)

This can be used on any rectangular set of tiles, which means it can also make it easy to replicate the two-toned grass pattern if you need to put that back in.