Changes made in **rl2tiff.c**

[--> 'List of Sql-Commands'] (Home#commands) 

[<-- 'Index Page for RasterLite2 - Commands'] (RasterLite2-Index#commands)

[<-- 'Cutline / RasterDefaults Index'] (Cutline-Index#code_changes)

---

* **init_tiff_origin**
   * in cases where `TIFFGetFieldDefaulted` 
      * will return (without a need to check the return code) a default value
         * `TIFFGetField` was replaced with `TIFFGetFieldDefaulted` 
   * otherwise
      * `TIFFGetField` with the checking of the return code is used

---

* **TIFFTAG_GDAL_NODATA**
   * User/ Custom defined TIFFTAG support has been added
      * this enables the use of 
         * `TIFFGetField` and `TIFFSetField`
   * a read and write function has been created
      * to `translate` a GDAL_NODATA to a RL2-NODATA
         * **fetch_gdal_nodata**
            * reads a `rl2PixelPtr` and fills a string with the found value
               * used when creating a GeoTiff with TIFFTAG_GDAL_NODATA
         * **rl2_set_gdal_nodata**
            * creates a `rl2PixelPtr` from a string received from TIFFTAG_GDAL_NODATA
               * which can be used to set the raster_coverage nodata value
                 * **each** band receives the same value
      * a major difference between the 2 is
         * that a GDAL-NODATA is use for **all** bands
         * where as RL2-NODATA can have a **different** value for each
            * the above insure that these rules are applied

---

[<-- 'Cutline / RasterDefaults Index'] (Cutline-Index#code_changes)

---
2015-11-12: Mark Johnson, Berlin Germany

---
