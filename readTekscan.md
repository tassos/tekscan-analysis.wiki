The readTekscan function is a highly optimised function that parses Tekscan files in order to extract information from them. The Tekscan files must be saved in the ASCII format (.asx).

The function begins by extracting the first information seen in the file:

* Number of columns and rows that the sensor has.
* The spacing between columns and rows for the sensor
* The first and last frames of the measurement
* The sensitivity used for the measurement

Using the first and last frame, the function extracts all the data between those two frames. Normally, in the tekscan ASCII file, a string indicates when a specific frame begins. This is also removed during this operation. Therefore, the rawData is a vector of one dimension. This vector is then reshaped based on the number of columns and rows of the sensor, and the number of frames that were analysed. Finally, the order of the dimensions is switched. The final data array is a 3 dimension array where the first dimension is the different frames (time) the second is the rows and the third the columns of the sensor.

More information on the parsing technique in this [stack overflow discussion](http://stackoverflow.com/questions/19977984/replace-multiple-substrings-using-strrep-in-matlab)