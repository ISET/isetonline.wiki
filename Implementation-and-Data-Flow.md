As an example of how ISETOnline can be used in a real-world project -- from beginning to end -- here is the data and computational flow we have implemented for our collaboration with Ford Motor Company on creating metric scenes for use in evaluating cameras for object detection performance and creating an extensive library of realistic synthetic scenes and measuring how a variety of sensors perform under different lighting and different image capture strategies.

* 2942 different scenes were created using assets created in Blender, roads created with RoadRunner, traffic created with SUMO, and object placement done using custom scripts. Each scene was transformed into a PBRT-v4 recipe, so it could be realistically rendered. Recipes have been stored in ISETOnline using ). Asset information was stored using (**s_storeAutoAssets.m, assetStore.m**)

* Each scene was then rendered several times on a high-performance compute cluster, using 31 wavelengths (400nm-700nm). Specifically, separate renders were performed for the scene's natural light (via generated skymaps based on time of day and location), street lamps for night time scenes, headlights for night time scenes, and other light sources.

* The result was a set of 32-channel HDR files in EXR format that contained the radiance from a specific type of lighting and a depth map. Since we can add light together, it was then possible to combine the EXR files for each scene using a set of weights -- simulating various types of lighting. When run, each scenario resulted in 2942 output ISET format scene objects. (**t_makeScenesFromRenders**)

** At this point, the metadata including scene information, pointers to assets, and ground truth object location were stored in ISETOnline for convenient retrieval and analysis. (**prepData.m**)

** As an initial example analysis the ISET scenes were imaged using two different sensors and three different image capture methods (simple auto-exposure, burst, and bracketed). Each version of each image (which we call a sensorImage) was run through YOLOv4, with the results being stored for comparison to ground truth.

** As a way to allow easier access and provide a visual comparison of the results, the database was used to populate a set of object and metadata files in JSON format, using Matlab scripts from ISETOnline.

...