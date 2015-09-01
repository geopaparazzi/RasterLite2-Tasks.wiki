Loading a RasterLite2 Image from a Geo-Referenced File

[--> 'List of Sql-Commands'] (Home#commands) 

[<-- 'Index Page for RasterLite2 - Commands'] (RasterLite2-Index#commands)

---

Original Documentation [[`RasterLite2 SQL functions - reference list)`|https://www.gaia-gis.it/fossil/librasterlite2/wiki?name=sql_reference_list]] 
   * RL2_CreateRasterCoverage(**text coverage, text geotiff_path, int width,
              int height, BLOB geom, double horz_res** *,
              double vert_res, int with_worldfile,
              text compression, int tile_sz*)

---

**Parameters** [*optional parameters*]:
   * **coverage**:  chosen name of raster_coverage
   * **geotiff_path**: 
   * **width**:
   * **height**:
   * **geom**:
   * **horz_res**: the resolution to store the image with
      * when **vert_res** is **NOT** used
   * [*vert_res*]: 
   * [*with_worldfile*]: create a world file [0=no, 1=yes]
   * [*tile_sz*]:

---

* Sample for a GeoTiff
  * where the x/horizontal and y/vertical resolution are **the same**

```sql
SELECT RL2_WriteGeoTiff
(
 -- raster_coverage
 '1928.berlin_luftbilder_1000_bb_tor', 
 '../berlin_images/1928.berlin_luftbilder_1000_bb_tor.3068.tif', 
 -- image-width based on extent of polygon and base-resolution
 (
  (
   ST_MaxX(ST_Envelope(MakeCircle(23180.811529435785,21046.90882931085,(1000/2),3068)))-
   ST_MinX(ST_Envelope(MakeCircle(23180.811529435785,21046.90882931085,(1000/2),3068)))
  )/0.280053796298
 ),
 -- image-height based on extent of polygon and base-resolution
 (
  (
   ST_MaxY(ST_Envelope(MakeCircle(23180.811529435785,21046.90882931085,(1000/2),3068)))-
   ST_MinY(ST_Envelope(MakeCircle(23180.811529435785,21046.90882931085,(1000/2),3068)))
  )/0.280053796298
 ), 
 --- 1000 Meters around the Brandenburg Gate
 ST_Envelope(MakeCircle(23180.811529435785,21046.90882931085,(1000/2),3068)),
 -- use base-resolution
 0.280053796298,0.280053796298, 
 -- no world-file
 0, 
 -- compression
 'JPEG'
 -- tile_size
 0
);
```

* Sample for a GeoTiff
  * where the x/horizontal and y/vertical resolution are **different**

```sql
SELECT RL2_CreateRasterCoverage
(
 -- chosen name of raster_coverage
 '1926.berlin_eiskeller', 
 -- Data-Type of Image
 'UINT8', 
 -- Image-Type of Image
 'RGB', 
 -- Amount of Bands in the Image
 3, 
 -- chosen Compression to be used
 'JPEG', 
 -- quality, only used for JPEG
 80, 
 -- tile-size-x (to be stored in database)
 512, 
 -- tile-size-y (to be stored in database)
 512, 
 -- srid of Image being read
 3068, 
 -- Resolution / Pixel size.x (horizontal)
 0.613093934749288, 
 -- Resolution / Pixel size.y (vertical)
 0.613014775227916 
);
-- sqlite3_step() error: INSERT INTO raster_coverages "insert on raster_coverages violates constraint: invalid nodata_pixel"
```


```
2015-08-30: Mark Johnson, Berlin Germany

---