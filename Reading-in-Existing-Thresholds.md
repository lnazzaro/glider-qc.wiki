On the [limit files](https://github.com/lnazzaro/glider-qc/tree/master/limit_files) page, we include functions to read in thresholds, excel files with manufacturer-defined thresholds for certain sensors used by Rutgers University's glider program, an excel file with a very limited amount of thresholds varying by region and/or season, and text files with extremely rough boundaries for a few regions where Rutgers has deployed multiple gliders. These files still need development.

***Manufacturer-Defined Thresholds***

Files named gross_range_sensor_limits_*.xlsx include manufacturer specifications for Seabird CTDs and two types of optodes used by Rutgers, including the minimum and maximum measurement capabilities of the sensor (min_fail and max_fail), the calibration range (min_suspect and max_suspect; if available), and sensor accuracy and resolution. Files are currently named according to the CTD's maximum depth. Thresholds pulled from these files would typically be used for the gross range test and the flat line test. These thresholds can be read into MATLAB using getManufacturerQCLimits.m using a dbdgroup created with the SPT toolbox.

`[minfail,maxfail,minsuspect,maxsuspect,accuracy,resolution]=getManufacturerQCLimits(dgroup,'drv_sea_water_temperature','gross_range_sensor_limits_100m.xlsx');`

reads in all sensor specifications described above for temperature measured by a CTD with 100 meter maximum depth by looking for a "field" in the excel file that is completely included in the field name provided to the function (in this case, 'drv_sea_water_temperature'), and checks that the units in the excel file match the units in the dbdgroup before assigning the thresholds.


More coming soon.