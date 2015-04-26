# Structure
## class PHphere
Creating an object of this type, always followed by an **initOgre** (see Main.cpp), permits to create the planet. The parameter accepted are the diameter of the planet, percentage of water (value between 0.0 and 1.0) and the number of vertexes that compose the planet (that permit do decide the quality of details).

**void PSphere::create(Ogre::Real diameter, Ogre::Real seaFraction, Ogre::uint32 iters)**
* _**diameter**_: real value indicating the diameter
* _**seaFraction**_: real value indicating the percentage of water in the planet (value between 0.0 and 1.0)
* _**iters**_: interger value indicating the number of vertexes composing the sphere

## class initOgre
This class contains functions that permit to initialize Ogre, resources and everything that has to come before visualizing the planet.

**int initOgre::start()**

This function does the following:
* Analyze the resource.cfg file (containing the paths of the resources like meshes, materials, textures etc.)
* Set the LOG file (Generator.LOG)
* Set the render system (e.g. Direct3D9)
* It creates an Ogre root
* It Creates the scene and the window

**void initOgre::setSceneAndRun(PSphere *planet)**

* _**planet**_: PSphere object of the planet previously created

This function shows the planet in the window and make it turns. It sets the camera and the light's position.

In this function is possible to attach objects to the sphere.


