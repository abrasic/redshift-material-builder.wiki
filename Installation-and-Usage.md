**RMB** is installed just like any other common addon.
1. Download the script [here](https://raw.githubusercontent.com/abrasic/redshift-material-builder/main/redshift-material-builder.py).
2. Open Blender. Go to `Edit > Preferences...`. Select the `Add-ons` tab. Click `Install...` on the top right of the window.
3. Select the downloaded `redshift-material-builder.py` file.
4. Tick the box next to the script to enable it.

# Usage

### Finding RMB
To use **RMB**, an active object must be selected and should have at least one material assigned to it. If both are the case, you should see an `RMB` tab on the N-Panel of your Shader Editor.

<img src='https://github.com/abrasic/redshift-material-builder/assets/43157991/1be00565-2552-4182-a54f-395e658411ed' height='350'>

### Using RMB

There are two ways to build nodes into Redshift, **Building from Files** or **Building from Nodes**.
* **[Building from Files](https://github.com/abrasic/redshift-material-builder/wiki/Build-from-Files)** allows you to specify textures installed on your machine.
* **[Building from Nodes](https://github.com/abrasic/redshift-material-builder/wiki/Build-from-Nodes)** allows you to assign texture types to Image Textures nodes on the active material.

When you're done, click `Build` and a Redshift material is created for you based on the textures provided.

