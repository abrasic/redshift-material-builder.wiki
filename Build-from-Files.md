# Build from Files
> This panel allows you to build Redshift materials from textures you specify that are on your machine.

<img src='https://github.com/abrasic/redshift-material-builder/assets/43157991/aa1ec552-f097-4d14-b3b4-19b1726b0d8c' height='350'>

## Usage
Specify a `Folder` that all of your textures are located in. Once you `Accept`, **RMB** will attempt to automatically determine the texture type based on their filename (i.e. any files containing the key words 'albedo', 'color', etc.) will be marked as a **Base Color** texture. This function is _not recursive_; folders that inside of the specified folders will not be scanned thru.

It's not perfect; so consider checking that your textures are properly specified before you build. Otherwise you can modify each texture type manually or [add your own keywords](https://github.com/abrasic/redshift-material-builder/wiki/Settings#texture-keywords) in the Settings panel.

## Filtering
The filter allows you to type out additional [keywords](https://github.com/abrasic/redshift-material-builder/wiki/Settings#texture-keywords) where only the filenames matching them will be returned. Useful if you have several different sets of textures in the same folder.

![filter](https://github.com/abrasic/redshift-material-builder/assets/43157991/0c96dede-05a2-4b8e-b3ba-277487f65171)