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
`data=toArray(dgroup,'sensors','drv_sea_water_temperature');
temperature_data=data(:,3);`  

or to create a 1-D array of temperature data from only segment 25 of the deployment:  
`data=toArray(dgroup.dbds(25),'sensors','drv_sea_water_temperature');
temperature_data=data(:,3);`

The function for each test will output a flag variable the same size as the input variable as well as a structured array containing any thresholds for that test. To add the flag back into the dbdgroup, use addSensor from the SPT toolbox. For example, if you run the climatological test on temperature for the entire deployment and want to add the flag under the name 'drv_sea_water_temperature_climatological_flag':  
`addSensor(dgroup,'drv_sea_water_temperature_climatological_flag',flag_output);`

or if you run the same test on only segment 25 and want to add the flag:  
`addSensor(dgroup.dbds(25),'drv_sea_water_temperature_climatological_flag',flag_output);`

**Test 4: Gross Range Test (Required)**

**Test 5: Pressure Test (Required)**

**Test 6: Climatology Test (Strongly Recommended)**

**Test 7: Spike Test (Strongly Recommended)**

**Test 8: Rate of Change Test (Strongly Recommended)**

**Test 9: Flat Line Test (Strongly Recommended)**


More coming soon.