Assuming we use `from pymxs import runtime as rt`

***

## **Photometric Lights**
### Free Lights
* rt.Free_Area()
* rt.Free_Cylinder()
* rt.Free_Disc()
* rt.Free_Light()
* rt.Free_Point()
* rt.Free_Linear()
* rt.Free_Rectangle()
* rt.Free_Sphere()
### Target Lights
* rt.Target_Area()
* rt.Target_Cylinder()
* rt.Target_Disc()
* rt.Target_Light()
* rt.Target_Point()
* rt.Target_Linear()
* rt.Target_Rectangle()
* rt.Target_Sphere()

***

## **VRayLights**

* rt.VRayLight()
* rt.VRayAmbientLight()
* rt.VRaySun()
* rt.VRayIES()

***

## **Arnold**
* rt.Arnold_Light()

***

## **Standard Lights**

* rt.Omnilight()
* rt.Skylight()
* rt.targetSpot()
* rt.TargetDirectionallight()
* rt.freeSpot()


***

Creating a VRayLight() and then editing some paramaters:

    light = rt.VRayLight()
    light.sizeLength = 10 #these are MAX units not scene file units
    light.sizeWidth = 20
    light.position = rt.point3(10,40,0) #these are also MAX unity and not scene file units, also note we need to use rt.point3() to create the [x,y,z] matrix we would otherwise just insert in MaxScript
    light.type = 2 #these are as follows [plane, dome, sphere, mesh, disc] but using their numeric position in this list
    light.name = "I_am_a_Light001"