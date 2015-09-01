Filling a Raster coverage with a specific (single) Image from a Geo-Referenced File

[--> 'List of Sql-Commands'] (Home#commands) 

[<-- 'Index Page for RasterLite2 - Commands'] (RasterLite2-Index#commands)

---

Original Documentation [[`RasterLite2 SQL functions - reference list)`|https://www.gaia-gis.it/fossil/librasterlite2/wiki?name=sql_reference_list]] 
   * RL2_LoadRaster(text coverage, text path_to_raster, int with_worldfile,
            int force_srid, int pyramidize, int transaction)

---

**Parameters** [*optional parameters*]:
   * **coverage**:  chosen name of raster_coverage
   * **path_to_raster**: path to file to be loaded
   * [*with_worldfile*]:  (0= if geotiff, 1= if worldfile)
   * [*force_srid*]: (0= if geotiff, 1= if worldfile)
      * world files have no srid support build in
         * this value will set the srid to be used
      * geotiff, **without** a world file
         * will ignore this value (can be 0)
   * [*pyramidize*]: calls `RL2_Pyramidize` (not `RL2_PyramidizeMonolithic`)
   * [*transaction*]:

---

* Sample for a GeoTiff
  * **without** a world-file

```sql
SELECT RL2_LoadRaster
(
 -- chosen name of raster_coverage
 '1750.berlin_schmettau', 
 -- path to file to be loaded
 '../berlin_images/1750.Berlin_Plan_de_la_ville_Schmettau.4333.3068.tif' 
);
```

* Sample for a GeoTiff
  * **with** a world-file

```sql
SELECT RL2_LoadRaster
(
  -- chosen name of raster_coverage
 '1926.berlin_eiskeller',
 -- path to file to be loaded
 '../berlin_images/1926.berlin_eiskeller.4000.tif', 
 -- with_worldfile (0= if geotiff, 1= if worldfile)
 1, 
  -- force srid (mainly needed when using world_files - where the srid is not included)
 3068,
 -- pyramidize
 0, 
 -- transaction
 1 
);
```

---
2015-09-01: Mark Johnson, Berlin Germany

---