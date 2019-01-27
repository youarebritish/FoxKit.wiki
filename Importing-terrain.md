Terrain importing is still a very early feature in FoxKit. It currently has minimal support for importing TPP-format and GZ-format .htre (TerrainTileAsset) files, as well as TPP-format .tre2 (TerrainAsset) files. While GZ-format .htre files are supported, terrain from Ground Zeroes cannot currently be imported as its .tre2 format is currently unsupported.

Before any terrain tiles are imported, their corresponding .tre2 file must be imported first, as it contains data vital to processing the .htre file's heightmaps. There is one .tre2 file for each location, typically called something like cuba_common_terrain.tre2.

Once a TerrainAsset has been imported, you can now import its .htre files. There is a large number of these, so importing them can take a long time.

The last step is to stitch together all of the terrain tiles into one master terrain asset. Select the TerrainAsset and click the "Stitch terrain tiles" button. This will search for all of the TerrainAsset's tiles and combine them together into a single prefab. **This will take a very long time!**

# Tips
* To increase viewport performance, the terrain shader uses dynamic tessellation, where the terrain's vertex density decreases with distance from the camera. To increase the quality of the terrain rendering, go to the terrain prefab's material and reduce the Tessellation Edge Length parameter.