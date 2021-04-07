Using the function, the user can export the pressure data as they are projected on the surfaces of the bones/cartilage. This is very useful for creating FE models based on the actual measurements, which can help understanding better what is happening inside the bones during the simulations. This function has different behaviour for the Tekscan or the TAP data set.

# Tekscan

The function begins by loading the corresponding pressure data for each foot and calling the projectKinematics function. This will load the geometries, transformation matrices, anatomical landmarks, and the kinematics of the bones. Then, the pressure will be mapped on the surface of the bones and a coloured plotted will be created. Depending on the size of the data, frames depicting the position of the two bones and the magnitude of the pressure will be created, from which an animation can be made. Finally, the projectKinematics function will export the location of the centre of the faces of the bone/cartilage in the CT coordinate frame and the same centroids on the coordinate frame of the sensor (0,0,0).

The export function will then interpolate the data of the sensor for the location on the centroids on the coordinate frame of the sensor and then related them to the centroids on the CT coordinate frame. Therefore, when inserting this field in a FE model, the global coordinate frame should be used.

# TAP

The function loads again the pressure data and then maps them directly on a grid in the coordinate frame of the sensor (0,0,0). This grid and data are exported directly. Therefore, when inserting this field in a FE model, a local coordinate frame must be constructed on the posterior and distal side, in the centre of the prosthesis. The x axis must be aligned with the A/P, the y with the M/L and the z with the D/P direction.