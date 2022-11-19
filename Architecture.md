Currently isetonline uses a multi-tier architecture:

* MATLAB code to create the needed data
  -- prepdata.m enumerates desired OI and Sensor files, using isetcam to create sensorImages of each pair
  -- sensor parameters such as shutter time are chosen (plenty of room for experimentation)
  -- single exposure, burst exposures, and bracketed are all computed
  -- there is an option for camera motion simulation as a poor substitute for re-rendering the OI
  -- those files, along with data for the lenses being used, are exported in JSON format
  -- Optionally, the data can also be stored in a mongodb, but currently we don't use it for anything
  -- rgb previews are also generated using a simplistic IP
* A node.js app built using react that is built into a static website using npm
  -- App includes a variety of CoreUI components and a file-driven version of Ag-Grid
* 
