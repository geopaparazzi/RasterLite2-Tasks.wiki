Filling a Raster Coverage from a WMS service

[--> 'List of Sql-Commands'] (Home#commands) 

[<-- 'Index Page for RasterLite2 - Commands'] (RasterLite2-Index#commands)

---

Original Documentation [[`RasterLite2 SQL functions - reference list)`|https://www.gaia-gis.it/fossil/librasterlite2/wiki?name=sql_reference_list]] 
   * RL2_LoadRasterFromWMS(**text coverage, text section, text getmap_url,
                   BLOB geom, text wms_version, text wms_layer, 
                   text wms_style, text wms_format, double horz_res** *,
                   double vert_res,  int opaque, int swap_xy, 
                   text proxy, int transaction*)

---

**Parameters** [*optional parameters*]:
   * **coverage**: chosen name of raster_coverage
   * **section**: section name
      * A NULL section always implies processing the whole Coverage
   * **getmap_url**: 
   * **geom**: to define the area to retrieve
   * **wms_version**: **1.1.1** of **1.3.0*
   * **wms_layer**:
   * **wms_style**: when empty, 'default' will be used
   * **horz_res**: the resolution to store the image in the database
      * when **vert_res** is **NOT** used
   * [*vert_res*]: 
   * [*opaque*]:
   * [*swap_xy*]:
   * [*proxy*]:
   * [*transaction*]:

---

* Sample to retrieve a specific area around a specific point
  * 1000 Meters around the Brandeburg Gate

```sql
SELECT RL2_LoadRasterFromWMS
(
 -- coverageName = Table-Name
 '1928.berlin_luftbilder_1000_bb_tor', 
 -- sectionName
 --- A NULL sectionName always implies processing the whole Coverage
 '1928.Berlin_Luftbilder.0250.3068',
 -- getMapUrl 
 'http://fbinter.stadt-berlin.de/fb/wms/senstadt/k_luftbild1928',
 --- 1000 Meters around the Brandeburger Gate
 ST_Envelope(MakeCircle(23180.811529435785,21046.90882931085,(1000/2),3068)),
 -- wmsVersion 1.3.0 or '1.1.1',
 '1.1.1',
 -- wmsLayerName CASTORE_WMS
 '0',
 -- wmsLayerStyle <Name>default</Name>
 'default',
 -- wmsImageFormat 
 'image/jpeg',
 -- wmsHorzPixelResolution
 0.280053796298,
 -- wmsVertPixelResolution
 0.280053796298,
 -- opaque
 0,
 -- swap_xy
 0,
 -- proxy
 '',
 -- transaction
 0
);
```

---
2015-09-01: Mark Johnson, Berlin Germany

---