Setting of short / long description for a Raster coverage

[--> 'List of Sql-Commands'] (Home#commands) 

[<-- 'Index Page for RasterLite2 - Commands'] (RasterLite2-Index#commands)

---

Original Documentation [[`RasterLite2 SQL functions - reference list)`|https://www.gaia-gis.it/fossil/librasterlite2/wiki?name=sql_reference_list]] 
   * SE_RegisterRasterStyledLayer(**String coverage_name, Integer style_id**)
   * SE_RegisterRasterStyledLayer(**String coverage_name, Text style_name**)

---

**Parameters** [*optional parameters* : **none**]:
   * **style_id**: the **style_id** found in `SE_raster_styles`
   * **style_name**: the **style_name** found in `SE_raster_styles`
 
```sql
SELECT style_id,style_name FROM SE_raster_styles
```

---

* Sample 
  * The registered Style will be identified either by 
     * its unique Style ID or 
     * by its Style Name 
  * automatically retrieved from SLD/SE XML

```sql
SELECT SE_RegisterRasterStyledLayer
(
 -- chosen name of raster_coverage
 '2010.berlin_k5_schmettau',
 -- the style-name to use
 'rl2se.monochrome_red'
);
```


---
2015-09-02: Mark Johnson, Berlin Germany

---