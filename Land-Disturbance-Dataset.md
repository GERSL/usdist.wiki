The disturbance dataset covers 427 Landsat Analysis Ready Data (ARD) tiles. Each tile follows a standardized format with:
* Spatial resolution: 30 meters
* Spatial extent: 150 km × 150 km (5000 × 5000 pixels)
* Projection: Albers Equal Area Conic

For each tile, the dataset provides annual product layers in GeoTIFF format, including:

* **Disturbance Time:** Day of Year (DOY) of the disturbance.<br><br>
Delivered file name:<br>
*_TIME.tif<br><br>
Pixel value:<br>
0: Non-break<br>
1-366: DOY of disturbance <br>
65535: Filled (out of CONUS territory, following NLCD)<br>

* **Disturbance Agent**: Disturbance agent class (see their definitions in [this page](https://github.com/GERSL/usdist/wiki/Land-Disturbance-Agent)).<br><br>
Delivered file name:<br>
*_AGENT.tif<br><br>
Pixel value:<br>
0: Non-break<br>
1: Logging<br>
2: Construction<br>
3: Agricultural disturbance<br>
4: Stress<br>
5: Wind/geohazard<br>
6: Fire<br>
7: Water disturbance<br>
8: Other<br>
255: Filled (out of CONUS territory, following NLCD)<br>

* **Disturbance Agent Classification Confidence**: Classification probability of the disturbance agent, as predicted by the random forest model.<br><br>
Delivered file name:<br>
*_AGENTCONF.tif<br><br>
Pixel value:<br>
0-100: Classification probability in percent
255: Filled (out of CONUS territory, following NLCD)<br>

* **Disturbance Magnitude**: Disturbance magnitude between actual observations and model predictions, calculated as the square root of the sum of the squared per-band change magnitude, which is calculated by the median differences (excluding the blue and thermal infrared bands) of the consecutive reflectance differences at the time of a detected break.<br><br>
Delivered file name:<br>
*_MAG.tif<br><br>
Pixel value:<br>
0-10000

* **Disturbance Severity**: Measurement of the impact of each individual disturbance patch, derived by normalizing the disturbance magnitude using quarter-percentile values across all detected disturbances. This standardized severity metric is provided only for disturbances with identified agents, excluding those labeled as "other", to enable meaningful comparisons across different disturbance agents.<br><br>
Delivered file name:<br>
 *_SEVERITY.tif<br><br>
Pixel value:<br>
1: Low<br>
2: Medium<br>
3: High<br>
4: Very high<br>
