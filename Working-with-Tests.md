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

**Test 4: Gross Range Test (Required)**

This test flags any measurements that are outside the manufacturer-defined specifications for that sensor. This test should not flag any data with a 2 (not evaluated), but all other flags are possible. The test may be set to fail (4) if a data point is outside of the manufacturer's specifications on what the sensor can actually measure, or be flagged as suspect (3) if a data point is outside the calibration limits. Some groups refer to this as a global range test.

**Test 5: Pressure Test (Required)**

This test identifies profiles (as defined by the SPT toolbox, making this is the only test that requires dbd input rather than a 1-D array) with pressure values that do not either continuously increase or continuously decrease. Because can often move slightly opposite the overall profile direction due to turbulence, etc., no fail flag (4) is defined for this test. It is possible to get a not evaluated flag (2), for example where the glider is hovering at the surface and no profile is actually defined. The way this code is currently implemented, the test will flag a data point as suspect (3) if it goes the opposite direction from the overall profile compared to the previous data point, or it will flag the entire profile as suspect if less than 80% of the data points are moving in the same vertical direction.

**Test 6: Climatology Test (Strongly Recommended)**

This tests flags data points outside a given range that is reasonable for the glider's location and time of year. Because there is high environmental variability regionally, seasonally, and interannually, no fail flag (4) is defined for this test, and no data point should be flagged as not evaluated (2). Depth-varying thresholds are not currently enabled, but are intended to be added in future versions. Some groups refer to this as a local range test.

**Test 7: Spike Test (Strongly Recommended)**

This test flags any data spikes over time, where a spike is defined as a deviation greater than some threshold compared to the previous point and the next point in time. As long as a threshold is defined for both quality levels, both fail flags (4) and suspect flags (3) are valid for this test. Because this test requires data point both immediately previous and immediately following the data point being tested, a data point can be flagged as not evaluated (2) if it is either the first or last measurement in the time-series, or if it is on either end of a long time gap.

**Test 8: Rate of Change Test (Strongly Recommended)**

This test flags any data points that change too quickly in time compared to either the previous or the following data point. Because some regions can have very strong thermoclines where the rate of change in the data can be very high as the glider passes through, no fail flag (4) is defined for this test. Some groups refer to this as a gradient test.

**Test 9: Flat Line Test (Strongly Recommended)**

This test flags data that has not changed over a certain amount of time (or successive data points). The first few data points in a time series will be flagged as not evaluated (2). To be flagged, successive data points can either be exactly the same or within a certain range such as either the resolution or the accuracy of the sensor (if available). Some groups refer to this as a stuck sensor test.


More coming soon.