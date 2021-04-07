The calibrationComparison function allows quick plotting of the different calibration measurements of different sensors and different sensitivities. This helps detecting possible problems with the calibration process, but also helps when wanting to investigate how several parameters influence the calibration of each sensor.

When the function is run, it asks the user to select the directories of the sensors that need to be analysed. The [readCalibrationFiles](readCalibrationFiles) is used for reading the files and extracting the load and the response. Furthermore, the function asks the user which sensitivities should be plotted.

Possible usage of the function:

* Quantifying and visualising the influence of time since the calibration of a sensor
* Visualising the response of a sensor in a specific sensitivity, to decide what is the best sensitivity to use
* Quantifying and visualising the differences in the response of each sensor