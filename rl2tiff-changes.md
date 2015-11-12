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


---

[<-- 'Cutline / RasterDefaults Index'] (Cutline-Index#code_changes)

---
2015-11-12: Mark Johnson, Berlin Germany

---
