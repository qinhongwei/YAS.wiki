[Home](Home.md) | Documentation | [Tutorials](Tutorials.md)

# Home screen

![](main.png)

- *Record* Start streaming sensor data to disk. Clicking this button triggers a dialogue which lets the user specify the file to stream to. The file should have the extension *.oni*. Note that these files are uncompressed and gain size pretty quickly, several GBs in just a few minutes. ONI files can be opened with YAS through the *File* menu. They emulate the behavior of a real sensor, looping back to the beginning of the stream once its end is reached.
- *Pause* Stop displaying the live stream.
- *Step* Record and display a single frame. Clicking this button only has an effect when the live stream is paused.
- *Run* Start displaying the live RGB and depth stream. 
- *Min/Max* This sets a minimum/maximum clipping depth which is applied whenever the stored disparity data is exported or converted to depths for alignment.
- *Store* This pushes the current live image to a stack of stored images. These can be aligned with each other, combined into a common Poisson reconstruction, or exported separately to various formats. Note that the overlap between view is not inferred automatically. Alignment proceeds pairwise starting from the firt image which is chosen to be the world reference frame. 
- *File*
    - *Open...* Import EXR files. Make sure that the alpha channel contains disparities and not depths (because it is possible to export depths). Can also be used to open an ONI file stream. This disables the physical sensor for the remaining execution time of the program.
    - *Save...* Save the current stored image to file. If the file name does not end with a suitable extension, the format selected in the options combo box in the dialogue window is used. The following formats are supported:
        - *PNG* Only contains the RGB image.
        - *EXR* RGBA image in half float precision. The alpha channel will hold raw disparities unless specified otherwise in the I/O tab of the preference menu. The homogeneous view point matrix is also embedded and is restored when using *Open...*
        - *PLY* Saves a triangle mesh. Empty if Poisson reconstruction has not been performed, yet. The raw point clouds can be written to disk with *Save all...*
        - *TXT* Textual representation of homogeneous vantage point matrices as well as intrinsics of the RGB and depth camera.
        - *PGM* Contains disparity image. Can be used as input to Herrera's calibration toolbox.
        - *R4R* Normal map computed by finite-differencing applied to the depth image in R4R format.
    - *Save all...* Save all stored images. If the file name does not end with a suitable extension, the format selected in the options combo sbox in the dialogue window is used. The image number is automatically appended to the file name. If the PLY format is chosen, the depth images are saved as oriented and colored point clouds w.r.t. to the world reference frame.
    - *Exit* Quit the program.
- *View*
    - *3D View...* Open the OpenGL viewer which displays the currently selected stored depth image as a point cloud along with a visualization of the local camera reference frame.
    - *Preferences...* Open the preferences menu.
- *Tools*
    - *Poisson* Transform local point clouds to world reference frame and merge them. Then perform Poisson surface reconstruction. The output is rendered in the OpenGL viewer window and can be saved to disk by choosing the PLY format in the *File:Save..." menu.
    - *Align*
        - *Current* Triggers alignment of the currently selected stores view with the next in storage. Has no effect if the last image in the stack is selected.
        - *All* Align all stored views with each other. Note that the overlap between view is not inferred automatically. Alignment proceeds pairwise starting from the firt image which is chosen to be the world reference frame. 

# Preferences

## Sensor

![](pref_sensor.png)

This tab is for setting the calibration parameters of the RGBD sensor.

- *RGB*
    - *Focal lengths* In pixels. 
    - *Principal point* In pixels.
    - *Distortion*
        - *Radial* These correspond to the parameters k0, k3, and k4 in the OpenCV convention.
- *Depth*
- *Apply* Apply changes. If this button is not pressed the changes will not take effect.
- *Save* Save calibration parameters to file.
- *Load* Load calibration parameters from file. **Make sure that *Apply* is pressed after loading the parameters from file.**

## Alignment

![](pref_alignment.png)

## Reconstruction

![](pref_reconstruction.png)

## Visualization

![](pref_visualization.png)

## I/O

![](pref_io.png)

# OpenGL viewer

![](3dviewer.png)




