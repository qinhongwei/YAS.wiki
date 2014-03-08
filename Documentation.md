[Home](Home.md) | Documentation | [Tutorials](Tutorials.md)

# Home screen

![](main.png)

- *Record* Start streaming sensor data to disk. Clicking this button triggers a dialogue which lets the user specify the file to stream to. The file should have the extension *.oni*. Note that these files are uncompressed and gain size pretty quickly, several GBs in just a few minutes. ONI files can be opened with YAS through the *File* menu. They emulate the behavior of a real sensor, looping back to the beginning of the stream once its end is reached.
- *Pause* Stop displaying the live stream.
- *Step* Record and display a single frame. Clicking this button only has an effect when the live stream is paused.
- *Run* Start displaying the live RGB and depth stream. 
- *Min/Max* This sets a minimum/maximum clipping depth which is applied whenever the stored disparity data is exported or converted to depths for alignment.
- *Store* This pushes the current live image to a stack of stored images. These can be aligned with each other, combined into a common Poisson reconstruction, or exported separately to various formats.
- *File*
    - *Open...* Import EXR files. Make sure that the alpha channel contains disparities and not depths (because it is possible to export depths). Can also be used to open an ONI file stream. This disables the physical sensor for the remaining execution time of the program.
    - *Save...* Save the current stored image to file. The following formats are supported:
        - *PNG* Only contains the RGB image.
        - *EXR* RGBA image in half float precision. The alpha channel will hold raw disparities unless specified otherwise in the I/O tab of the preference menu. The homogeneous view point matrix is also embedded and is restored when using *Open...*
        - *PLY* Saves a triangle mesh. Empty if Poisson reconstruction has not been performed, yet. The raw point clouds can be written to disk with *Save all...*
