The measurementsComparison function is an extensive function for performing a first type of analysis on the calibrated measurement data, mainly in the form of plotting. The function asks the user which groups of measurements should be analysed (grouped as e.g. specimens), by choosing specific folders, and then it iterates within each folder.

The function reads all the .mat files existing in that folder, so care should be taken not to include any other data inside. The function then performs a cleaning of files, by keeping measurement files of specific cases based on user input. Furthermore, if only a subset of the trials must be analysed, this can be specified in the input to the filesCleanUp function (more details in the source code). Furthermore, it also orders the measurements and names them as 'Trial 01, Trial 02, ..., Trial 99'.

The data from all the measurements are brought together in a big array of 4 dimensions, where the first dimension represents a specific measurement, the second the frames of that measurement (time), the third the measured pressure in the rows of the sensor and the fourth the measured pressure in the columns of the sensor. A trimming and smoothing of the sensor is also performed to discard any steep values, which might be caused due to problems of the sensor. Finally, a mean and standard deviation is calculated for all the measurements for each time point and location.

The function can divide the pressure measurements into areas, and calculate several parameters in each one of the areas individually. This can be very useful for coming up with clinically relevant results.

The function then performs plotting and saving operations

## Plotting
Several plots are available that assist in the explorative analysis of the data.

* Pressure distribution is plotted in a 3D pressure plot, and the user can browse through different time points. (plot3Dpressure)
* Force over time on each individual area (plotForceArea)
* Total force over time (plotForceTotal)
* Peak pressure over time (plotPeakPressure)
* Peak pressure over time for each area (plotPeakArea)
* Location of centre of pressure (plotCenterPressure)
* Location of peak pressure over time (plotPeakLocation)

Each of these functions plot all the individual measurements together with a mean and standard deviation bands for each parameter. They also save the analysed data in variables for later use.

## Saving

The saving part of the measurementsComparison function saves the data in a structured way for further analysis, either in MATLAB or in another software package (e.g. R). The variable that is saved has the following structure:

```yml
foot: Foot number
Variables: Names of the variables present in the data arrays 
case: case1
    data: three dimensional array with measurement data for the specific case
    names: Trial numbers of the measurements for the specific case
case: case2
    data: three dimensional array with measurement data for the specific case
    names: Trial numbers of the measurements for the specific case
...
```

These files can be loaded with the [R/loadMeasurements](R-loadMeasurements) scripts in R