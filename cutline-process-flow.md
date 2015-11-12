Cutline - Process flow

[--> 'List of Sql-Commands'] (Home#commands) 

[<-- 'Index Page for RasterLite2 - Commands'] (RasterLite2-Index#commands)

[<-- 'Cutline / RasterDefaults Index'] (Cutline-Index#cutline)

---

**Goal**:
* to implement, when EXPORTING, a similar functionality as GDAL
   * **cutline**
   * **crop_to_cutline**


---

**Problem 01**:
* checking for valid input parameters
   * there a about 27 functions (plus rl2tools) that export images
      * not all of which are useful / practical for Cutline support
         * but since they (later) use the common functions
            * needed to be taken into consideration
   * almost all (if not all), checked the input parameters

Thus the need arised to centralize this common checking
* *r2dbms.c* **rl2_resolve_image_sanity** was created for this purpose
  * including the extra logic used in **rl2tools**

At present, all of these functions will fail
* if no or an invalid image size is given
   * although when a valid resolution and extent is given
      * this is no problem

With **crop_to_cutline**
* it is **unrealistic** to assume
   * that a User will set a valid size based on the geometry extent

Also sanity checks for a valid cutline geometry is needed
* and to deal with that in 27+ functions 
   * would become a maintenance **nightmare**



---

[<-- 'Cutline / RasterDefaults Index'] (Cutline-Index#cutline)

---
2015-11-12: Mark Johnson, Berlin Germany

---