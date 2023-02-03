Current collection list
```

* assetsPBRT -- Catalog of the object assets ISETAuto uses to generate scenes
* autoScenesEXR -- .exr files rendered from the initial scene data with specific lighting designed to be combined later
* autoScenesISET -- ISET scene objects (.mat) created from EXR scenes using a specific lighting scenario
* autoScenesRecipes -- Pointers to the original recipes used to create the EXR scenes (using PBRT-v4)
* lenses -- A catalog of our current lenses for use in creating optical images
* scenarios -- Saved parameter lists that have been or can be used to create ISET Scenes from EXR files
* sensorImages -- Data including Ground truth, and YOLO results using several different capture methods, along with information about the original scene, and the sensor and lens (if any) used to create it.
* sensors -- Sensors that have been used to create the sensorImages
```