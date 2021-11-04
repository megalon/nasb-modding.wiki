# How I got Helga into Blender

Note: This assumes some Blender knowledge! This guide is aimed at 3d modelers and texture artists.

![Finished export](https://cdn.discordapp.com/attachments/486077828404609035/898452998156611604/unknown.png)

Tools used
* [AssetStudioGUI](https://github.com/Perfare/AssetStudio/releases/tag/v0.15.47) `v0.15.47`
* [Blender](https://www.blender.org/download/) `v2.93.1`

***NOTE:** AssetStudio `v0.16.0` has a bug that can cause the export to fail! Use `v0.15.47` for now!*

## Step 1. Extract

Each character has their own "sharedassets#.assets" file. You can find the character ID you are looking for in the [Character ID list](https://github.com/megalon/nasb-modding/wiki/SharedAsset-IDs-Guide#characters). This may change in future game updates!

Helga is currently number `67`, so open AssetStudioGUI and load `sharedassets67.assets`

Find `char_rival`, and export with `Model -> Export Selected Objects (split)`

![AssetStudioGUI](https://cdn.discordapp.com/attachments/486077828404609035/898442168983756830/unknown.png)

***This might take a long time!***

When it's done, it should say `Finished exporting char_rival` and you should have an FBX file and all of the textures in the folder you selected.


## Step 2. Import
Import FBX into Blender with `Import` -> `FBX .fbx`
It won't show a progress bar or anything, so just wait.
It took about a minute on my desktop.
When it's done, you'll see a mess of empties and lines.

![Initial Import](https://cdn.discordapp.com/attachments/486077828404609035/898442937170559006/unknown.png)

You can hide them in the `Viewport Overlays` dropdown by turning off `Extras` and `Relationship Lines`

![Hide Extras and Relationship Lines](https://cdn.discordapp.com/attachments/486077828404609035/898444097981923368/unknown.png)

## Step 3. Reset pose
Select one of the bones, then go to the Object Data Properties and in the Skeleton section, click on `Rest Position` button.

![Reset pose to Rest Pose](https://cdn.discordapp.com/attachments/486077828404609035/898443468274290718/unknown.png)

## Step 4. Materials
Hide the armature so we can only see the model.
Switch the viewport shading to `Material Preview`, so we can see the textures on the model.
At this point it looks like the normals are flipped, but they're actually fine, just wait.

![Materials make normals look broken in current state](https://cdn.discordapp.com/attachments/486077828404609035/898443819387858964/unknown.png)

Click on the model and then go to the `Material Properties` then do as follows
1. Scroll down to the `Settings` section, and turn `Show Backface` off.
1. Scroll back up and lower the `Metallic` to something around `0.5` or lower
1. Increase the `Roughness`. `1` works fine.
1. Set the `Emission Strength` to `0`.
1. Click the arrow next to `Normal`, and set the Normal's `Strength` to `0`

Helga's props have a separate material, so click on one of the prop objects, then follow the same steps above.

![Material settings](https://cdn.discordapp.com/attachments/486077828404609035/898446059112644628/unknown.png)

## Step 5. Cleanup
Helga has multiple faces, so on import they are stacked on top of eachother.
I believe `headgeo` is the default head. You can hide all of the others.
All of the prop objects are stacked on top of eachother at `0,0,0`, so you can carefully move those away to get a better look at them. Try not to accidentally move the legs or shoes in the process.

![Finished import](https://cdn.discordapp.com/attachments/486077828404609035/898446791824007188/unknown.png)

That's it! You should now be able to mess with the model and textures in Blender!
