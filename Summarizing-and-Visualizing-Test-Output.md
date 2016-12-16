The [flag review](https://github.com/lnazzaro/glider-qc/tree/master/flag_review) page includes two functions to summarize and visualize QC flag output derived from the [test functions](https://github.com/lnazzaro/glider-qc/tree/master/tests) and added to the dbd group. Both functions assume the flags are stored in the dbd group under the format [field '_' test '_flag'] where field is the sensor as it is named in dgroup, and test is formatted as it is in the function name (for example, the rate of change flag for temperature would have to be stored as 'drv_sea_water_temperature_rate_of_change_flag'). These functions are only set up for the gross range, climatology, spike, rate of change, and flat line tests, not the monotonic pressure test.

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


More coming soon.