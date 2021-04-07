There are four main file naming conventions for the code to work properly:

## Calibration files
* The filename of each calibration file must contain the force in Newtons that was applied for that calibration file. In case you perform calibration under different sensitivities, a separate identifier must be given for each calibration file of different sensitivity. This identifier can be the sensitivity used, but it could be anything. The identifier must be separated from the force applied with a space, and should follow it not precede it.

> 6000 mid-1.asx
> 6000 mid-2.asx
> ...

* The names of the folder for each sensor must have the same name as the one that will be used in the [Specimen details](specimen-details) YAML file.

## Measurement files
* The filename of each measurement must consist of the name of the case, as will be used in the [Specimen details](specimen-details) YAML file, and an identifier for the specific measurement (usually an increasing number). It is wise to use two or three digits for the identifier, and that the number used for the identifier corresponds to the trial. This helps later on on the ordering of the measurements. The name of the case and the identifier must be separated by an underscore

> Tekscan_01.asx
> Tekscan_02.asx
> ...
> TAP_01.asx
> TAP_02.asx
> ...

* For neutral measurements (measurements in a static position, without any load), add the suffix '_static'. The measurements with this suffix are stored in a separate array at the final structure of data.