This project consists of functions and methods that allow:

1. The generation of calibration matrices for a specific tekscan sensor.
2. The calibration of measurements based on a calibration matrix.
3. The brief analysis and comparison of the calibrations.
4. The brief analysis and comparison of the measurements.
5. A more thorough statistical analysis of the results.
6. Visualisation of the pressure distribution on the bone/cartilage surfaces

Each of these actions is achieved by three main programs that are described in their respective pages

- [measurementsCalibration](measurementsCalibration)
- [calibrationsComparison](calibrationComparison)
- [measurementsComparison](measurementsComparison)
- [R/loadMeasurements](R-loadMeasurements)
- [R/peakPressureArea](R-peakPressure)
- [exportPressure](exportPressure)

In order for the programs to work, a specific structure of the files is assumed. All the calibration and actual measurements must be located in one main folder. The calibration measurements must be in a subfolder called 'Calibration measurements' and inside a sub-subfolder for each specific sensor. The actual measurements must be in a subfolder of the root folder for each specific sensor.

![Folder structure necessary for this to work](https://github.com/tassos/tekscan-analysis/raw/library/docs/FolderStructure.png)

During the calibration process, a new folder is created called 'Calibration matrices' inside which all the calibration matrices for the calibrated sensors are stored.

Besides the specific folder structure, there are several [file name conventions](filename-conventions) that are important for the code to work properly.