Setting of short / long description for a Raster coverage

[--> 'List of Sql-Commands'] (Home#commands) 

[<-- 'Index Page for RasterLite2 - Commands'] (RasterLite2-Index#commands)

---

Original Documentation [[`RasterLite2 SQL functions - reference list)`|https://www.gaia-gis.it/fossil/librasterlite2/wiki?name=sql_reference_list]] 
   * SE_RegisterRasterStyledLayer(**String coverage_name, Integer style_id**)
   * SE_RegisterRasterStyledLayer(**String coverage_name, Text style_name**)

---

**Parameters** [*optional parameters* : **none**]:
   * **coverage**:  chosen name of raster_coverage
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

Afterwhich the following should show:
```sql
SELECT coverage_name, style_id FROM SE_raster_styled_layers
'2010.berlin_k5_schmettau' 1
```

or

```sql
SELECT 
 coverage_name, style_id,
 name,
 title,abstract 
FROM SE_raster_styled_layers_view
'2010.berlin_k5_schmettau' 1 
'rl2se.monochrome_red' 
'Monochrome CTR Red' 'Monochrome CTR: red instead of black'
```

---

<a name="xml_style_image"/>
When showing this in WmsLibre
* using the [--> 'rl2se.monochrome_red - Raster-Style'] SE_RegisterRasterStyle#xml_style)

Zooming in to Pariser Platz:
* one sees a lot of black areas
   * that should be red

![Preview : Zoom to Pariser Platz](se_registerrasterstyle/20150902.monochrome_red_01.png)

Zooming in further:
* one still sees black areas
   * but some of what was black, is now red

![Preview : Zoom to Brandenburg Gate](se_registerrasterstyle/20150902.monochrome_red_02.png)

---
2015-09-02: Mark Johnson, Berlin Germany

---