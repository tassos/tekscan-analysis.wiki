The structure of the yml file is as follows:

```yml
side: RIGHT/LEFT
specimen: any number
cases:
    - name: case 1
      flip: 0 or 1
      sensor: Sensor 1
    
    - name: case 2
      flip: 0 or 1
      sensor: Sensor 2

    ...

    - name: case n
      flip: 0 or 2
      sensor: Sensor n
```

The 'side' field defines whether it is a left or a right specimen. The results of a right specimen are flipped in order to have the same orientation as left specimens, which helps the analysis in anatomical terms. The 'specimen' field defines an identifier for each set of measurements.

Furthermore, several cases can be defined for a specific specimen. This is useful for when having measurements with the same specimen under different conditions. The results are grouped by cases, and different sensors can be used for each case. For each case, a 'name' field is defined to identify the case. Furthremore, a 'flip' field is used for flipping the results, in case the sensor is inserted in a different orientation than usual. Finally, the 'sensor' field is used to identify which sensor's calibration matrix to use.