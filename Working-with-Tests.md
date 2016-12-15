**QARTOD**  

[QARTOD](https://ioos.noaa.gov/wp-content/uploads/2015/10/Manual-for-QC-of-Glider-Data_05_09_16.pdf) defines nine tests that it either requires or strongly recommends:

Test 1: Timing/Gap Test (Required)  
Test 2: Syntax Test (Required)  
Test 3: Location Test (Required)  
Test 4: Gross Range Test (Required)  
Test 5: Pressure Test (Required)  
Test 6: Climatology Test (Strongly Recommended)  
Test 7: Spike Test (Strongly Recommended)  
Test 8: Rate of Change Test (Strongly Recommended)  
Test 9: Flat Line Test (Strongly Recommended) 

Tests 1-3 are generally done on-board the glider, and data failing any of those tests will not even make it to this point in the processing. This toolbox focuses on tests 4-9. QARTOD suggests five more additional tests that are higher-level and more advanced, making them far more difficult to implement in real-time. Those tests are not yet being used.

QARTOD defines 5 possible flag options:  
1: Pass  
2: Not Evaluated  
3: Suspect Quality  
4: Fail  
9: Missing/No Data

**Using DbdGroup Data**

For all tests except the monotonic pressure test, the data to be tested will need to be pulled out of a dbdgroup before being used as input to the test function. This can be done using the toArray function from the SPT toolbox. toArray will output an NxV matrix, where N is the number of data points and V is the number of variables desired, plus 2. The first column will always be timestamp, the second will be depth, and columns 3-N will be the variables you input, in the order you list them.

For example, to create a 1-D array of temperature data (drv_sea_water_temperature) from the entire deployment so far to be used as test input:  
`data=toArray(dgroup,'sensors','drv_sea_water_temperature');`   
`temperature_data=data(:,3);`  

or to create a 1-D array of temperature data from only segment 25 of the deployment:  
`data=toArray(dgroup.dbds(25),'sensors','drv_sea_water_temperature');  
temperature_data=data(:,3);`

The function for each test will output a flag variable the same size as the input variable as well as a structured array containing any thresholds for that test. To add the flag back into the dbdgroup, use addSensor from the SPT toolbox. For example, if you run the climatological test on temperature for the entire deployment and want to add the flag under the name 'drv_sea_water_temperature_climatological_flag':  
`addSensor(dgroup,'drv_sea_water_temperature_climatological_flag',flag_output);`

or if you run the same test on only segment 25 and want to add the flag:  
`addSensor(dgroup.dbds(25),'drv_sea_water_temperature_climatological_flag',flag_output);`

Information on the thresholds (which can be output from each test function) can be stored in the "scratch" section of the dbd or dbdgroup variable.

**Options Common to Multiple Tests**

* 'originalflag': vector the same size as var including flags already in place; new flags will only be added where this is 2 or 9 (unless 'originalflag_replace' is changed from default)  
* 'originalflag_replace': vector including flag values in originalflag to replace (default is 2 and 9; 1, 3, and 4 will not be changed)  

By default, each test creates a flag for each data point without consideration of whether flags have already been reported. Adding this into a dbdgroup would overwrite any previously existing flag values. To preserve any existing flags, an array of the existing flag values can be provided as additional input to the function and only data points with certain flag values will be overwritten (by default, 1 (pass), 3 (suspect), and 4 (fail) are preserved, and only 2 (not evaluated) and 9 (missing value) are overwritten).

* 'exclude_nans': logical indicating whether to exclude nan data points from QC process (default: true)  

Glider data often includes many missing values, which can create issues for tests like the pressure test, spike test, rate of change test, and flat line test, all of which depend on comparisons to neighboring points. For these tests to run properly, NaN data points should be excluded during the processing so the test runs on a continuous time-series of data.

* 'time': vector the same size as var including corresponding time values (matlab time, or any day increments)  
* 'time_gap': maximum amount of time (seconds) between data points to count them as neighboring points (default: 300 = 5 min; ignored if no time input)  
* 'threshold_rate': rate of change units for the threshold (default: 'persecond', or 'pertimestep' if no time input) options: 'persecond', 'pertimestep', 'perminute', 'perhour'  

The spike test and rate of change test can depend on thresholds based on the change between data points, or thresholds based on change per time between data points. To use the second option, time (same size as the data input variable; each increment of 1 should be a day) must be provided as an additional argument. If time is provided, it is assumed that the threshold is change per second, but this can be changed using the 'threshold_rate' option. To only count two points as "neighboring" if they are recorded within a certain amount of time, provide 'time_gap' as an additional argument (in seconds).

* 'file': name of excel file containing gross range thresholds (if using this option, varname and varunits must also be provided);   
* 'varname': string with name of variable as shown in either the dbd group or the excel thresholds file  
* 'varunits': string indicating the sensor units used in var (dgroup.sensorUnits.(varname))

The gross range test and flat line test functions have the ability to read in thresholds from an excel file containing manufacturer specifications (see [gross_range_sensor_limits_*.xlsx](https://github.com/lnazzaro/glider-qc/tree/master/limit_files)) rather than manually inputting each threshold value, as long as the file name, variable name, and variable units are provided as arguments to the function. These thresholds can also be [read in outside the function](https://github.com/lnazzaro/glider-qc/wiki/Reading-in-Existing-Thresholds) using getManufacturerQCLimits.m.

**Test 4: Gross Range Test (Required)**

This test flags any measurements that are outside the manufacturer-defined specifications for that sensor. This test should not flag any data with a 2 (not evaluated), but all other flags are possible. The test may be set to fail (4) if a data point is outside of the manufacturer's specifications on what the sensor can actually measure, or be flagged as suspect (3) if a data point is outside the calibration limits. Some groups refer to this as a global range test.

[data_flag,thresholds]=gross_range_test(data[,]);

_Options:_  
* 'minsuspect': single-element minimum threshold, anything below is flagged suspect  
* 'maxsuspect': single-element max threshold, anything above is flagged suspect  
* 'minfail': single-element min threshold, anything below is flagged fail  
* 'maxfail': single-element max threshold, anything above is flagged fail  
* 'originalflag': vector the same size as var including flags already in place; new flags will only be added where this is 2 or 9 (unless 'originalflag_replace' is changed from default)  
* 'originalflag_replace': vector including flag values in originalflag to replace (default is 2 and 9; 1, 3, and 4 will not be changed)  
* 'file': name of excel file containing gross range thresholds (if using this option, varname and varunits must also be provided, if minsuspect, maxsuspect, minfail, and/or maxfail are also input, they will override thresholds read in from the file); see [gross_range_sensor_limits_*.xlsx](https://github.com/lnazzaro/glider-qc/tree/master/limit_files)  
* 'varname': string with name of variable as shown in either the dbd group or the excel thresholds file  
* 'varunits': string indicating the sensor units used in var

Data is input to this function as a 1-D array. There are no default thresholds in the function, so either the 'file' argument (along with 'varname' and 'varunits'), or one or more of 'minsuspect', 'maxsuspect', 'minfail', or 'maxfail' must be provided, or all points with data are assumed to pass.

`[temp_gr_flag,temp_gr_thresholds]=gross_range_test(temperature_data,'minfail',-5,'maxfail',40);`

would not flag any data points as suspect, but any measurements below -5 or above 40 would be given a fail flag. temp_gr_flag will match temperature_data in size, and temp_gr_thresholds will be a structured array with two fields: suspect and fail. For this example, temp_gr_thresholds.suspect=[NaN NaN] and temp_gr_thresholds.fail=[-5 40].

**Test 5: Pressure Test (Required)**

This test identifies profiles (as defined by the SPT toolbox, making this is the only test that requires dbd input rather than a 1-D array) with pressure values that do not either continuously increase or continuously decrease. Because can often move slightly opposite the overall profile direction due to turbulence, etc., no fail flag (4) is defined for this test. It is possible to get a not evaluated flag (2), for example where the glider is hovering at the surface and no profile is actually defined. The way this code is currently implemented, the test will flag a data point as suspect (3) if it goes the opposite direction from the overall profile compared to the previous data point, or it will flag the entire profile as suspect if less than 80% of the data points are moving in the same vertical direction.

[data_flag,thresholds]=monotonic_pressure_test(dbd[,]);

_Options:_  
* 'threshold': single-element data range indicating how much of a change in pressure in the opposite direction of the profile is needed to count as a change in direction (default: anything >0)  
* 'exclude_nans': logical indicating whether to exclude nan data points from QC process (default: true)  
* 'originalflag': vector the same size as var including flags already in place; new flags will only be added where this is 2 or 9 (unless 'originalflag_replace' is changed from default)  
* 'originalflag_replace': vector including flag values in originalflag to replace (default is 2 and 9; 1, 3, and 4 will not be changed)

Data is input to this function as a single dbd instance (not a dbd group), and uses the default pressure sensor for the dbd.

`[pres_flag,pres_thresholds]=monotonic_pressure_test(dgroup.dbds(25),'threshold',.5);`

would flag any data points in the 25th dbd instance of dgroup as suspect if that data point (compared to the previous) increases in pressure by more than 0.5 on an up profile, or decreases in pressure by more than 0.5 on a down profile. For any profiles where the difference in pressure between successive data points is not at least 80% positive or 80% negative, all data points in that profile are flagged suspect. pres_flag will be a 1-D array with length matching the number of data points in the dbd instance, and pres_thresholds will be a structured array with one field: suspect. For this example, pres_thresholds.suspect=.5.

**Test 6: Climatology Test (Strongly Recommended)**

This tests flags data points outside a given range that is reasonable for the glider's location and time of year. Because there is high environmental variability regionally, seasonally, and interannually, no fail flag (4) is defined for this test, and no data point should be flagged as not evaluated (2). Depth-varying thresholds are not currently enabled, but are intended to be added in future versions. Some groups refer to this as a local range test.

[data_flag,thresholds]=climatological_test(data[,]);

_Options:_  
* 'minsuspect': single-element minimum threshold, anything below is flagged suspect  
* 'maxsuspect': single-element max threshold, anything above is flagged suspect  
* 'originalflag': vector the same size as var including flags already in place; new flags will only be added where this is 2 or 9 (unless 'originalflag_replace' is changed from default)  
* 'originalflag_replace': vector including flag values in originalflag to replace (default is 2 and 9; 1, 3, and 4 will not be changed)

Data is input to this function as a 1-D array. There are no default thresholds in the function, so 'minsuspect' and/or 'maxsuspect' must be provided, or all points with data are assumed to pass. Climatological thresholds formatted as in [climatological_sensor_limits.xlsx](https://github.com/lnazzaro/glider-qc/tree/master/limit_files) can be [read in](https://github.com/lnazzaro/glider-qc/wiki/Reading-in-Existing-Thresholds) using getVariableQCLimits.m.

`[temp_climate_flag,temp_climate_thresholds]=climatological_test(temperature_data,'minsuspect',5);`

would flag any data points as suspect if they fall below 5; since no maximum threshold is provided in addition, all measurements greater than or equal to 5 will pass. temp_climate_flag will match temperature_data in size, and temp_climate_thresholds will be a structured array with one field: suspect. For this example, temp_climate_thresholds.suspect=[5 NaN].

**Test 7: Spike Test (Strongly Recommended)**

This test flags any data spikes over time, where a spike is defined as a deviation greater than some threshold compared to the previous point and the next point in time. As long as a threshold is defined for both quality levels, both fail flags (4) and suspect flags (3) are valid for this test. Because this test requires data point both immediately previous and immediately following the data point being tested, a data point can be flagged as not evaluated (2) if it is either the first or last measurement in the time-series, or if it is on either end of a long time gap. Depth-varying thresholds are not currently enabled, but are intended to be added in future versions.

[data_flag,thresholds]=spike_test(data[,]);

_Options:_  
* 'spike_suspect': single-element maximum rate of change threshold above which is flagged a suspect spike  
* 'spike_fail': single-element maximum rate of change threshold above which is a spike flagged as failing  
* 'exclude_nans': logical indicating whether to exclude nan data points from QC process (default: true)  
* 'time': vector the same size as var including corresponding time values (matlab time, or any day increments)  
* 'time_gap': maximum amount of time (seconds) between data points to count them as neighboring points (default: 300 = 5 min; ignored if no time input)  
* 'threshold_rate': rate of change units for the threshold (default: persecond, or pertimestep if no time input) options: persecond, pertimestep, perminute, perhour
* 'originalflag': vector the same size as var including flags already in place; new flags will only be added where this is 2 or 9 (unless 'originalflag_replace' is changed from default)  
* 'originalflag_replace': vector including flag values in originalflag to replace (default is 2 and 9; 1, 3, and 4 will not be changed)

Data is input to this function as a 1-D array. There are no default thresholds in the function, so 'spike_suspect' and/or 'spike_fail' must be provided, or all points with data are assumed to pass. Thresholds formatted as in [climatological_sensor_limits.xlsx](https://github.com/lnazzaro/glider-qc/tree/master/limit_files) can be [read in](https://github.com/lnazzaro/glider-qc/wiki/Reading-in-Existing-Thresholds) using getVariableQCLimits.m.

`[temp_spike_flag,temp_spike_thresholds]=spike_test(temperature_data,'spike_suspect',.1,'spike_fail',.2,'time',time_data);`

would flag any data points as suspect if they are greater than BOTH the point immediately previous and the point immediately following by at least .1 degree per second, or less than both by the same amount; if a data point is greater than or less than both surrounding points by .2 degrees per second, it would be given a fail flag. By default, because there is a time input, any time gap longer than 5 minutes is assumed to, in effect, start a new time series and points on either end of the time gap are no longer considered "neighboring;" so the first and last data point in temperature_data, as well as any point just before or just after a time gap over 5 minutes, will be assigned a "not evaluated" flag. temp_spike_flag will match temperature_data in size, and temp_spike_thresholds will be a structured array with three fields: suspect, fail, and threshold_timestep. For this example, temp_spike_thresholds.suspect=0.1, temp_spike_thresholds.fail=0.2, and temp_spike_thresholds.threshold_timestep='1 second'.

**Test 8: Rate of Change Test (Strongly Recommended)**

This test flags any data points that change too quickly in time compared to either the previous or the following data point. Because some regions can have very strong thermoclines where the rate of change in the data can be very high as the glider passes through, no fail flag (4) is defined for this test. Depth-varying thresholds are not currently enabled, but are intended to be added in future versions. Some groups refer to this as a gradient test.

[data_flag,thresholds]=rate_of_change_test(data[,]);

_Options:_  
* 'rate_suspect': single-element maximum rate of change threshold above which is flagged  
* 'exclude_nans': logical indicating whether to exclude nan data points from QC process (default: true)  
* 'time': vector the same size as var including corresponding time values (matlab time, or any day increments)  
* 'time_gap': maximum amount of time (seconds) between data points to count them as neighboring points (default: 300 = 5 min; ignored if no time input)  
* 'threshold_rate': rate of change units for the threshold (default: persecond, or pertimestep if no time input) options: persecond, pertimestep, perminute, perhour
* 'originalflag': vector the same size as var including flags already in place; new flags will only be added where this is 2 or 9 (unless 'originalflag_replace' is changed from default)  
* 'originalflag_replace': vector including flag values in originalflag to replace (default is 2 and 9; 1, 3, and 4 will not be changed)

Data is input to this function as a 1-D array. There are no default thresholds in the function, so 'rate_suspect' must be provided, or all points with data are assumed to pass. Thresholds formatted as in [climatological_sensor_limits.xlsx](https://github.com/lnazzaro/glider-qc/tree/master/limit_files) can be [read in](https://github.com/lnazzaro/glider-qc/wiki/Reading-in-Existing-Thresholds) using getVariableQCLimits.m.

`[temp_roc_flag,temp_roc_thresholds]=rate_of_change_test(temperature_data,'rate_suspect',1);`

would flag any data points as suspect if they differ from the immediately previous and/or the immediately following measurement by at least 1 degree (disregarding time, since it is not included as an additional argument in this example). temp_roc_flag will match temperature_data in size, and temp_roc_thresholds will be a structured array with two fields: suspect, and threshold_timestep. For this example, temp_roc_thresholds.suspect=1 and temp_roc_thresholds.threshold_timestep='sensor resolution'.


**Test 9: Flat Line Test (Strongly Recommended)**

This test flags data that has not changed over a certain amount of time (or successive data points). The first few data points in a time series will be flagged as not evaluated (2). To be flagged, successive data points can either be exactly the same or within a certain range such as either the resolution or the accuracy of the sensor (if available). Some groups refer to this as a stuck sensor test.

[data_flag,thresholds]=flat_line_test(data[,]);

_Options:_  
* 'zero_range': single-element data range to count as "no change in data" (default: eps)  
* 'exclude_nans': logical indicating whether to exclude nan data points from QC process (default: true)  
* 'suspect_count': integer indicating how many data points in a row need to be within zero_range to be flagged as suspect (default: 3)  
* 'fail_count': integer indicating how many data points in a row need to be within zero_range to be flagged as a fail (default: 5)  
* 'originalflag': vector the same size as var including flags already in place; new flags will only be added where this is 2 or 9 (unless 'originalflag_replace' is changed from default)  
* 'originalflag_replace': vector including flag values in originalflag to replace (default is 2 and 9; 1, 3, and 4 will not be changed)  
* 'file': name of excel file containing gross range thresholds (if using this option, varname and varunits must also be provided); see [gross_range_sensor_limits_*.xlsx](https://github.com/lnazzaro/glider-qc/tree/master/limit_files)  
* 'varname': string with name of variable as shown in either the dbd group or the excel thresholds file  
* 'varunits': string indicating the sensor units used in var  
* 'spectype': string indicating type of manufacturer spec to use in place of 'zero_range' (accuracy or resolution; default: resolution)

Data is input to this function as a 1-D array. This test does include default thresholds, so any arguments in addition to the data itself are optional. By default, if 3-4 points in a row are within eps of each other, the 3rd (and 4th, if applicable) measurements in that series are flagged as suspect, and if 5 or more points are within eps, the 5th point on is flagged as failing, until a measurement is obtained outside the eps range. Those counts can be changed (using 'suspect_count' and 'fail_count'), and it is recommended to change 'zero_range' from eps to the resolution or accuracy of the sensor.

`[temp_fl_flag,temp_fl_thresholds]=flat_line_test(temperature_data,'zero_range',.001,'fail_count',10);`

would flag any successive data points (except the first two in a series) within .001 of each other at least three times in a row as suspect, and any that have been within .001 of each other at least 10 times in a row would be given a fail flag. The first 9 measurements (or 1 less than fail_count) would be given a "not evaluated" flag because of the lack of a long enough time series. temp_fl_flag will match temperature_data in size, and temp_fl_thresholds will be a structured array with three fields: flat_line_range, fail_count, and suspect_count. For this example, temp_fl_thresholds.flat_line_range=.001, temp_fl_thresholds.fail_count=10, and temp_fl_thresholds.suspect_count=3.
