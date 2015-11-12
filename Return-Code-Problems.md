`Return code` Problems caused by lack of proper Return code support in internal functions

[--> 'List of Sql-Commands'] (Home#commands) 

[<-- 'Index Page for RasterLite2 - Commands'] (RasterLite2-Index#commands)

[<-- 'Cutline / RasterDefaults Index'] (Cutline-Index)

---

A major problem while
* searching for errors
* understanding the flow of the Library

is the lack of a meaningful return code when errors occur
*  1 : success
*  0 : failed
* -1 : general parameter error, otherwise not known

is, as a general rule, all that is returned.

Due to the complexity of tasks being completed
* through checks are being done
   * but the true cause is not being stored or being reported

The time spent in searching for such errors
* is very high
   * so often I have build in errors codes
      * and **i_rc** variable with a default value of 0
      * each error determined (in the order found)
        * receives a minus value, starting with `-1`, `-2`  etc. 
           * before the *horrid* **goto error** was called
        * or grouped according to some function typical logic
           * in the sample below, the groups are data-types
              * `*_BIT`, `INT*`, `UINT*` etc.
           * in combination with 
              * `RGB`, `GRAYSCALE`, `PALETTE`, `MULTIBAND` etc.

One sample in **rl2tiff.c**
* **check_tiff_origin_pixel_conversion**
   * this function **determined** an error
   * `RL2_LoadRaster` had failed with `-1`
      * 2-3 hours later, I found that the error was **determined** here
         * the **cause** of the error was elsewhere
   * there are about **25** different error possibilities
      * to **resolve** the problem, you must know which
   * In this case it was a 1_BIT, MONOCHROME, **bitsPerSample** error
     * with a value of **16604**
---




---
2015-11-12: Mark Johnson, Berlin Germany

---