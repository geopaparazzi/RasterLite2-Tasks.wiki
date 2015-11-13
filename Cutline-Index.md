Cutline-Test-Images and usage of `RasterDefaults`
* including general Information about changes made in the proposed changes

[--> 'List of Sql-Commands'] (Home#commands) 

[<-- 'Index Page for Cutline'] (RasterLite2-Index#ccutline)


---
<a name="cutline"/> 

Cutline - Process flow

[--> 'General description'] (cutline-process-flow)

---

Exporting from a Raster Coverage

For the cutline logic, the following 2 images are being used for testing

[--> 'Test-Images used while developing'] (Cutline-Test-Images)

[--> 'Test-Images after using the Cutline option'] (Cutline-Images)

---

<a name="rasterdefaults"/> Usage of `RasterDefaults`

[--> 'The intention / Basics '] (RasterDefaults-Intention)
* [--> 'RL2_GetRasterCoverageDefaults'] (RL2_GetRasterCoverageDefaults)
   * command to return the set values of `RasterDefaults`
* [--> 'RL2_SetRasterCoverageDefaults'] (RL2_SetRasterCoverageDefaults)
   * command to set the values of `RasterDefaults`

<a name="librewms"/> Usage in `LibreWms` and `wmslite`
[--> 'The intention / Basics '] (RasterDefaults-Wms-General)


---

<a name="code_changes"/> 
Explanations about changes in specific areas

[--> 'GeoTiff / rl2tiff.c '] (rl2tiff-changes)


---

<a name="return_codes"/> 
Lack of proper return codes

[--> 'Return codes / Problems '] (Return-Code-Problems)

---
2015-11-12: Mark Johnson, Berlin Germany

---