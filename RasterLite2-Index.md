Main RasterLite2-Index Page


---
<a name="database_designing"/>
* `Database Designing`
  * ['Basics and Terminology'] (RasterLite2---Basics-and-Terminology)

<a name="commands"/>
* `Commands`: (as of 20150830)
   * `Styles` [SE / SLD 1.1.0]:
      * `Adding/ Updating / Deleting Styles to a Database` :
         * `Raster Styles`:
            * * `Single Styles`:
               * ['SE_RegisterRasterStyle'](SE_RegisterRasterStyle)
               * ['SE_ReloadRasterStyle'](SE_ReloadRasterStyle)
            * * `Group Styles`: 
               * ['SE_RegisterGroupStyle'] (BLOB style)
                  * how to create Blob, from xml-file?
               * ['SE_ReloadGroupStyle']
               * ['SE_UnRegisterGroupStyle']
               * ['SE_RegisterStyledGroupStyle']
               * ['SE_UnRegisterStyledGroupLayer']
               * ['SE_UnRegisterStyledGroupRaster']
         * `Paint Order Styles`:
            * * `Group Raster`:
               * ['SE_SetStyledGroupRasterPaintOrder']
                  * Sets the paint order for a Raster Styled Layer within a Styled Group 
                     * String group_name, String coverage_name,Integer paint_order
            * * `Group Vector`:
               * ['SE_SetStyledGroupVectorPaintOrder']
                  * Sets the paint order for a Vector Styled Layer within a Styled Group 
                     * String group_name, String coverage_name,Integer paint_order
            * * `Group Layer`: 
               * ['SE_SetStyledGroupLayerPaintOrder']
                  * Sets the paint order for a Styled Layer within a Styled Group
                     * Integer item_id, Integer paint_order
                  * **Note**: [20150902] will probably fail - not yet implemented?
   * `Creating a Raster Coverage`:
      * ['RL2_CreateRasterCoverage'](RL2_CreateRasterCoverage)
      * ['RL2_SetRasterCoverageInfos'](RL2_SetRasterCoverageInfos)
      * `Register a Style to the Raster Coverage` :
         * ['SE_RegisterRasterStyledLayer'](SE_RegisterRasterStyledLayer)
         * ['SE_RegisterStyledGroupRaster']               
   * `Filling a Raster Coverage`:
      * ['RL2_LoadRaster'](RL2_LoadRaster)
      * ['RL2_LoadRasterFromDir'](RL2_LoadRasterFromDir)
      * ['RL2_LoadRasterFromWMS'](RL2_LoadRasterFromWMS)
   * `Copy a Raster Coverage`:
      * ['RL2_CopyRasterCoverage'](RL2_CopyRasterCoverage)
   * `Exporting from a Raster Coverage`:
      * ['RL2_WriteGeoTiff'](RL2_WriteGeoTiff)

---
<a name="cutline"/> 
* `Commands`: (as of 20150830)
   * `Styles` [SE / SLD 1.1.0]:
* `Planned cutline`: extension when Exporting from a Raster Coverage
   *['Cutline-Index'](Cutline-Index)
   *['Cutline-Test-Images'](Cutline-Test-Images)

---

2015-10-13: Mark Johnson, Berlin Germany

---