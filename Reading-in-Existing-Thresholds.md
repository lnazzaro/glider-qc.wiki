On the [limit files](https://github.com/lnazzaro/glider-qc/tree/master/limit_files) page, we include functions to read in thresholds, excel files with manufacturer-defined thresholds for certain sensors used by Rutgers University's glider program, an excel file with a very limited amount of thresholds varying by region and/or season, and text files with extremely rough boundaries for a few regions where Rutgers has deployed multiple gliders. These files still need development.

**Manufacturer-Defined Thresholds**

Files named gross_range_sensor_limits_*.xlsx include manufacturer specifications for Seabird CTDs and two types of optodes used by Rutgers, including the minimum and maximum measurement capabilities of the sensor (min_fail and max_fail), the calibration range (min_suspect and max_suspect; if available), and sensor accuracy and resolution. Files are currently named according to the CTD's maximum depth. Thresholds pulled from these files would typically be used for the gross range test and the flat line test. These thresholds can be read into MATLAB using getManufacturerQCLimits.m using a dbdgroup created with the SPT toolbox.

[minfail,maxfail,minsuspect,maxsuspect,accuracy,resolution]=getManufacturerQCLimits(dgroup,field,threshold_file);

This test has no additional options.

`[minfail,maxfail,minsuspect,maxsuspect,accuracy,resolution]=getManufacturerQCLimits(dgroup,'drv_sea_water_temperature','gross_range_sensor_limits_100m.xlsx');`

reads in all sensor specifications described above for temperature measured by a CTD with 100 meter maximum depth by looking for a "field" in the excel file that is completely included in the field name provided to the function (in this case, 'drv_sea_water_temperature'), and checks that the units in the excel file match the units in the dbdgroup before assigning the thresholds.

**Time and Location Variable Thresholds**

climatological_sensor_limits.xlsx contains a very limited amount of thresholds that can vary between regions and seasons and have been determined based on a rough analysis of previous deployments. While the tests are not currently able to use depth-varying thresholds, it is in the future plans for certain tests so there are placeholder columns for depth range in the file in order to keep a smooth transition once that capability is enabled within the tests. Thresholds from these files would typically be used for the climatology test, as well as the spike and rate of change tests because of varying thermocline strength. Additional spreadsheets are included in the workbook describing unit conversions and alternate variable name possibilities. These thresholds can be read into MATLAB using getVariableQCLimits.m using a dbdgroup created with the SPT toolbox.

Region can be provided as an argument to the function. If it is not provided and regional_defined_boundaries.txt is accessible, it will loop through each region listed in that file in order and read in the corresponding boundary text file (ie MAB_boundary.txt); once (if) it finds a region that the mean glider location is inside of, it will break and use that region. If it does not find a region/season combination that matches the glider's location and time AND is included in the excel file, it will estimate thresholds based on data included in the dbd group instead. However, this method is not ideal and has so far shown very mixed results.

[climatology_minsuspect,climatology_maxsuspect,spike_thres,spike_fail,rateofchange_thres,depthcats,method]=getVariableQCLimits(dgroup,field[,]);

_Options:_  
* 'region': string, region the glider is deployed in; by default is derived from glider location and list of available regions (regional_defined_boundaries.txt), if no specific region is supplied or if no matching region is found in 'file'  
* 'depthvarying': logical, whether or not thresholds should vary with depth (default: false)
* 'method': 'file' or 'earlierdata'; whether to take thresholds from existing excel file or to estimate them from data already in the dbd group (default: file, as long as necessary info is present)  
* 'file': string indicating filename of excel file containing thresholds  
* 'newdbds': array of indices of dbd segments in need of QC  
* 'depthcategories': specific depth ranges to get thresholds for, if different from depth ranges in excel file

`[climatology_minsuspect,climatology_maxsuspect,spike_thres,spike_fail,rateofchange_thres,depthcats,method]=getVariableQCLimits(dgroup,'drv_sea_water_temperature','file','climatological_sensor_limits.xlsx','region','MAB','newdbds',50:55);`

would read in temperature thresholds for the climatology, spike (in units/second), and rate of change (in units/second) for the MAB region at the mean time of dbd instances 50-55 of dgroup, AS LONG AS that time is covered by one of the date ranges in the climatological_sensor_limits.xlsx file. Assuming it is, the 'depthcats' output will be NaN (indicating the thresholds are not split into variable depth ranges) and 'method' will be 'file' (indicating the thresholds were pulled from the file supplied). If the time is not within any of the date ranges in the file, thresholds will be estimated based on all data in dgroup that is within 15 days of the mean time for dbd instances 50-55 and the 'method' output will switch to 'earlierdata'. Climatology limits would be estimated as the 25th percentile minus 1.5 times the interquartile range (IQR), and the 75th percentile plus 1.5 times the IQR, of all data in that time range. The suspect spike threshold would be estimated as the 75th percentile of the absolute value rate of change between data points, and both the fail spike threshold and the suspect rate of change threshold would be estimated as the suspect spike threshold plus 1.5 times the IQR of the absolute value rate of change.