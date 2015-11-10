`RasterDefaults` main intention

[--> 'List of Sql-Commands'] (Home#commands) 

[<-- 'Index Page for RasterLite2 - Commands'] (RasterLite2-Index#commands)

[<-- 'Cutline Index'] (Cutline-Index)

---

The intention is for a zoom base applications to retrieve information about usable zoom_levels

RasterLite2 is indented to be a Wms-based System
* where the use of Scales and Resolutions are used to maneuver around the supported area

Often such Resolutions are based on the Coordinate System being used
* as such, a common comparison is often not possible

Here Scales are more useful
* and that is what most Wms-clients use

Zoom-Levels also use Scales a base for determining the Zoom-Levels 
* *often*, but not always, **1:4000** being set as **Zoom 17**

---

Taking into consideration
* that there are many Zoom-Levels Applications exist and
* that many people essentially *know* what **Zoom 17** implies

So the major goal was to offer
* both Wms and Zoom-Level Applications
   * a range of Resolutions/Scale/Zooms-Levels
      * showing **usable** results


---
2015-11-10: Mark Johnson, Berlin Germany

---