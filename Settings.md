## Add Vector for Texture Scale
When enabled, a Vector Maker node will be connected to all of your Redshift textures. Useful for changing the scale of all your nodes at once.

![image](https://github.com/abrasic/redshift-material-builder/assets/43157991/467958a1-ad08-40a0-a9ad-08258524f4b7)

## Add Image Texture Node
This will add an unconnected Image Node texture to your material. It's sole purpose is to provide the color texture in the viewport when you switch to a Textured preview. Without it, your mesh will be a default color.

![image](https://github.com/abrasic/redshift-material-builder/assets/43157991/9060b41a-c9b3-4877-8292-5e36e2e97702)

## Add rsColorCorrect for Color
Connects your base color texture to a Color Correct node.

![image](https://github.com/abrasic/redshift-material-builder/assets/43157991/dc75477f-b70c-40a9-bc31-9e4936a36096)

## Delete Nodes Before Build
When enabled, RMB will delete **ALL** nodes in the active material before building. This can be useful for quickly removing clutter.

## UV Map
Specifies the UV map that will be used for all textures.

## Use UDIM
Changes your image textures to tiled if you're using UDIMs.

## Diffuse Color Space
Determines the color space of your base color texture.

## Normal Input
Determines the [input type](https://help.maxon.net/r3d/blender/en-us/index.html#html/Bump+Map.html#BumpMap-InputMapType) of your normal map.

## SSS Input
Determines if your Subsurface map will get connected to Subsurface Weight, Subsurface Color, or both
* If set to Weight, white will be used for subsurface color.
* If set to Color, a subsurface weight of 1.0 will be used.

## Alpha Input
Determines the [opacity calculation](https://help.maxon.net/r3d/blender/en-us/index.html#html/Sprite+Node.html#SpriteNode-OpacityCalculation) of your alpha map.

## Diffuse is Alpha
When enabled, your base color texture will also be used as your opacity map. This will override your specified alpha map, if any.

## Normal/Bump/Displacement Scale
These values determine the intensity/scale of their maps.

## Texture Keywords
These words are used for the auto-fill and _Set by Keywords_ functions. If your textures aren't being detected properly, you can edit those keywords here.

![image](https://github.com/abrasic/redshift-material-builder/assets/43157991/5953a12c-9ef5-430d-8310-7d6c3dca1c75)

