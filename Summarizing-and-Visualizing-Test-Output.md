The [flag review](https://github.com/lnazzaro/glider-qc/tree/master/flag_review) page includes two functions to summarize and visualize QC flag output derived from the [test functions](https://github.com/lnazzaro/glider-qc/tree/master/tests) and added to the dbd group. Both functions assume the flags are stored in the dbd group under the format [field '_' test '_flag'] where field is the sensor as it is named in dgroup, and test is formatted as it is in the function name (for example, the rate of change flag for temperature would have to be stored as 'drv_sea_water_temperature_rate_of_change_flag'). The functions also access the thresholds for each test, as they are output from the test functions, from the scratch section of each dbd segment, under

dgroup.dbds(n).scratch.thresholds.(sensor).(test)

dgroup.dbds(1).scratch.thresholds.drv_sea_water_temperature.gross_range should be the same as the thresholds structured array that is output by gross_range_test performed on 'drv_sea_water_temperature'.

These functions are only set up for the gross range, climatology, spike, rate of change, and flat line tests, not the monotonic pressure test.

**Summarizing Test Output**

DbdFlagSummary.m will output a structured array that describes the number of data points of each flag value in each dbd instance for a single test of a single sensor.

dbdsummary=DbdFlagSummary(dgroup,field,test);

The output structure will have the following fields:
* field: the sensor/variable name
* test: the QC test name being summarized
* starttime: an array the length of the number of dbd segments containing the start time of each segment (matlab time)
* endtime: an array the length of the number of dbd segments containing the end time of each segment (matlab time)
* numprofiles: an array the length of the number of dbd segments containing the total number of profiles in each segment
* totalpts: an array the length of the number of dbd segments containing the total number of data points in each segment
* flag1: an array the length of the number of dbd segments containing the number of data points with a passing flag (1) in each segment
* flag2: an array the length of the number of dbd segments containing the number of data points with a not-evaluated flag (2) in each segment
* flag3: an array the length of the number of dbd segments containing the number of data points with a suspect flag (3) in each segment
* flag4: an array the length of the number of dbd segments containing the number of data points with a failing flag (4) in each segment
* flag9: an array the length of the number of dbd segments containing the number of data points with a missing-data flag (9) in each segment

`dbdsummary=DbdFlagSummary(dgroup,'drv_sea_water_temperature','flat_line');`

will output the above structure containing the number of flags for each category in each segment for only the flat line test on temperature.

Because the gross range test, climatology test, and rate of change test should never have a not evaluated flag, dbdsummary.flag2 should be all zeroes for this test; same for dbdsummary.flag4 for the climatology and rate of change test.

**Visualizing Test Output**

CheckDbdFlags.m creates figures for a single test of a single sensor/variable in a single dbd segment. This can be useful if the output from DbdFlagSummary.m identifies a segment with many data points flagged as suspect or failing.

CheckDbdFlags(dbd,field,test,xseconly);

The function plots a cross-section of the sensor data for the given dbd segment, and plots additional black x-marks at data points that have not been evaluated (flag=2), magenta x-marks at data points flagged as suspect (flag=3), red x-marks at data points flagged as failing (flag=4), and gray x-marks at points with missing data (flag=9). It plots additional figures depending on the test (described below). 'xseconly' is an optional argument that, when set to true, plots only the initial cross-section just described and does not make any of the additional plots. If this argument is not provided, by default it is set to false and all images are created.

`CheckDbdFlags(dgroup.dbds(340),'drv_sea_water_temperature','spike',true)`
would create an image like the following for dbd segment 340 of a deployment.

![](https://marine.rutgers.edu/~nazzaro/wiki_figs/spike_xsec.png)

An similar image is created for each test, with x-markers replaced by the flags for that specific test. The additional images created for each test, assuming xseconly is set to false, are described below:

_Gross Range Test:_

This creates an image of sensor measurements vs. time for the dbd segment. Passing data points are plotted in blue, suspect data points are plotted in magenta, failing data points are plotted in red, and not evaluated data points (which shouldn't exist) are plotted in black. Suspect thresholds (if available) are plotted as magenta lines, and failing thresholds (if available) are plotted as red lines.

`CheckDbdFlags(dgroup.dbds(1),'drv_sea_water_temperature','gross_range')`

![](https://marine.rutgers.edu/~nazzaro/wiki_figs/grossrange_additional.png)

_Climatology Test:_

This creates an image of sensor measurements vs. time for the dbd segment. Passing data points are plotted in blue, suspect data points are plotted in magenta, and not evaluated data points (which shouldn't exist) are plotted in black. Suspect thresholds (any that are available) are plotted as magenta lines.

`CheckDbdFlags(dgroup.dbds(1),'drv_sea_water_temperature','climatological')`

![](https://marine.rutgers.edu/~nazzaro/wiki_figs/climatology_additional.png)

_Spike Test:_

This creates an 4-panel image for each individual profile in the segment. Passing data points are plotted in blue, suspect data points are plotted in magenta, failing data points are plotted in red, and not evaluated data points are plotted in black. The first panel is a profile with depth as the y-axis, and the third panel is a profile with time as the y-axis (for up profiles time increases vertically and for down profiles time decreases vertically). The second subplot shows rate of change plotted against depth on the y-axis, and the fourth shows rate of change plotted against time on the y-axis. Suspect thresholds are plotted as vertical magenta lines and failing thresholds as vertical red lines; measurements are flagged as suspect if they pass over a magenta line and the immediately following point in time passes over the opposite magenta line; to fail, successive points must pass over opposite red lines.

`CheckDbdFlags(dgroup.dbds(281),'drv_sea_water_salinity','spike')`

![](https://marine.rutgers.edu/~nazzaro/wiki_figs/spike_additional.png)

_Rate of Change Test:_

This creates an 4-panel image for each individual profile in the segment. Passing data points are plotted in blue, suspect data points are plotted in magenta, and not evaluated data points (which shouldn't exist) are plotted in black. The first panel is a profile with depth as the y-axis, and the third panel is a profile with time as the y-axis (for up profiles time increases vertically and for down profiles time decreases vertically). The second subplot shows rate of change plotted against depth on the y-axis, and the fourth shows rate of change plotted against time on the y-axis. Rate of change thresholds are plotted as vertical magenta lines; measurements are flagged as suspect if they pass over that threshold or occur immediately previous to a point that exceeds that threshold (the "rate" would have been calculated between those two points).

`CheckDbdFlags(dgroup.dbds(281),'drv_sea_water_temperature','rate_of_change')`

![](https://marine.rutgers.edu/~nazzaro/wiki_figs/roc_additional.png)

_Flat Line Test:_

This creates an 2-panel image for each individual profile in the segment. Passing data points are plotted in blue, suspect data points are plotted in magenta, failing data points are plotted in red, and not evaluated data points are plotted in black. The first panel is a profile with depth as the y-axis, and the second panel is a profile with time as the y-axis (for up profiles time increases vertically and for down profiles time decreases vertically). Thresholds are listed in the title, with the "resolution" to count as a lack of change shown as "eps=".

`CheckDbdFlags(dgroup.dbds(66),'drv_sea_water_temperature','flat_line')`

![](https://marine.rutgers.edu/~nazzaro/wiki_figs/flatline_additional.png)
