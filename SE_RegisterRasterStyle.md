Setting of short / long description for a Raster coverage

[--> 'List of Sql-Commands'] (Home#commands) 

[<-- 'Index Page for RasterLite2 - Commands'] (RasterLite2-Index#commands)

---

Original Documentation [[`RasterLite2 SQL functions - reference list)`|https://www.gaia-gis.it/fossil/librasterlite2/wiki?name=sql_reference_list]] 
   * SE_RegisterRasterStyle(**BLOB style**)

---

**Parameters** [*optional parameters* : **none**]:
   * **style**:  a BLOB created using XB_Create()

---

* Sample 
  * with short / long description

```sql
SELECT SE_RegisterRasterStyle
( -- The registered Style will be identified either by its unique Style ID or by its Style Name automatically retrieved from SLD/SE XML
 XB_Create
 ( -- <Name>rl2se.DIFF1.3_2012_geo_1m</Name>
  XB_LoadXML('../chm_geotiff/rl2se.DIFF1.3_2012_geo_1m.xml'),
  1, -- compression
  1  -- with validation
 )
);
```

---
2015-09-02: Mark Johnson, Berlin Germany

---