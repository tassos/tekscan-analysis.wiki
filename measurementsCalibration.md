For the software to work properly, the [filename conventions](filename-conventions) must be followed. The measurementsCalibration program has two main functions:

1. Creating the calibration matrices for each sensor
2. Calibrating the measurements based on the calibration matrices

The program initially asks for a list of folders containing measurement files and then iterates within each folder. For each folder, it looks for a [Specimen_details.yml](Specimen-details) file, which contains information for the specimen and the sensor. Then the software looks for a calibration matrix for the specific sensor that was used for the specimen. If the matrix is found, the program is using it to calibrate the measurement, if not, then it creates it

## Calibration matrix creation

In case a calibration matrix is not created for the specific sensor that was used, the software attempts to create one. Initially, it reads all the calibration files from the specific sensor, using the function [readCalibrationFiles](readCalibrationFiles). The output of the [readCalibrationFiles](readCalibrationFiles) function is the average response of the sensor for each loading level and sensitivity, the applied load levels during the calibration for each sensitivity and the number of load levels for each sensitivity.

This information is fed to the [calibrationCoeff](calibrationCoeff) function, which calculates calibration coefficients based on the response of the sensor and the applied load. The program is calculating coefficients both by fitting a polynomial and using a [PCHIP](https://en.wikipedia.org/wiki/Cubic_Hermite_spline). The user is then asked which coefficients to be used for the calibration.

## Calibration of the measurements

Once the calibration files are calculated/loaded, the program calibrates each separate measurement based on the calibration matrix that corresponds to the sensor that was used for the specific specimen and the specific case. The result is saved in a Matlab array in a filename called 'Calibrated_measurement_name.mat' in the same folder as the original measurement. The 'measurement_name' is replaced by the original measurement file name, without the extension.