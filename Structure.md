# Structure
## class PHphere
Creating an object of this type, always followed by an **initOgre** (see Main.cpp), permits to create the planet. The parameter accepted are the diameter of the planet, percentage of water (value between 0.0 and 1.0) and the number of vertexes that compose the planet (that permit do decide the quality of details).

**void PSphere::create(Ogre::Real diameter, Ogre::Real seaFraction, Ogre::uint32 iters)**
* _**diameter**_: real value indicating the diameter
* _**seaFraction**_: real value indicating the percentage of water in the planet (value between 0.0 and 1.0)
* _**iters**_: interger value indicating the number of vertexes composing the sphere


### Main functions
