# Settings

These settings can change how you use **RMB** and how **RMB** builds nodes.

## Delete Nodes Before Build
When enabled, RMB will delete **ALL** nodes in the active material before building. This can be useful for quickly removing clutter.

## Add Vector for Texture Scale
When enabled, a Vector Maker node will be connected to all of your Redshift textures. Useful for changing the scale of all your nodes at once.

![image](https://github.com/abrasic/redshift-material-builder/assets/43157991/467958a1-ad08-40a0-a9ad-08258524f4b7)

## Add rsColorCorrect for Color
Connects your base color texture to a Color Correct node.

![image](https://github.com/abrasic/redshift-material-builder/assets/43157991/dc75477f-b70c-40a9-bc31-9e4936a36096)

## UV Map
Specifies the UV map that will be used for all textures. Do note that this setting will change to the current UV map of the active object automatically when using auto-fill or setting textures by keywords.

## Use UDIM
Changes your image textures to tiled if you're using UDIMs.

## Diffuse Color Space
Determines the color space of your base color texture.

## Normal Input
Determines the [input type](https://help.maxon.net/r3d/blender/en-us/index.html#html/Bump+Map.html#BumpMap-InputMapType) of your normal map.

## Alpha Input
Determines the [opacity calculation](https://help.maxon.net/r3d/blender/en-us/index.html#html/Sprite+Node.html#SpriteNode-OpacityCalculation) of your alpha map.

## Diffuse is Alpha
When enabled, your base color texture will also be used as your opacity map. This will override your specified alpha map, if any.

## Normal/Bump/Displacement Scale
These values determine the intensity/scale of their maps.

## Texture Keywords
These words are used for the auto-fill and _Set by Keywords_ functions. If your textures aren't being detected properly, you can edit those keywords here.

![image](https://github.com/abrasic/redshift-material-builder/assets/43157991/5953a12c-9ef5-430d-8310-7d6c3dca1c75)

