Terrain importing is still a very early feature in FoxKit. It currently has minimal support for importing TPP-format .htre (terrain tile) files. The GZ format, used in gntn and cypr, is not supported at this time.

Before importing a terrain tile, go to FoxKit > Preferences > Terrain and enter the maximum height value for the terrain you're about to import. A number of presets have been provided. This will be automated in the future when tre2 support is added. Having a correct maximum height value is necessary to properly normalize the heightmap. The default is set to Afghanistan (755.0121).

Once you've selected a max height value, drag and drop a .htre file into Unity. Its position should be automatically assigned based on its name. Once the terrain tile asset is imported, drag it into the Hierarchy.

Be warned that bringing many terrain tiles into a Unity scene at once can have a significant impact upon editor performance.

There are still many issues to be ironed out, such as the seams between tiles, so be aware that some jankiness is to be expected.

# Tips
* Finding a specific terrain tile(s) can be difficult. To narrow it down, in Infinite Heaven, use Debug stuff menu > Show position to print the blockIndexX, blockIndexY to ih_log.txt.
* You can load the adjacent tiles into the scene by clicking the "Load neighbors" button. For this to function, the tiles must be in the Resources folder or a subfolder beneath it. Ensure that the "Folder" field has the correct path to the tiles, ending in a /. For instance, if your tiles are in "Resources/Terrain/", then the Folder field should read "Terrain/".