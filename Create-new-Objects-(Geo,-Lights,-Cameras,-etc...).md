# Types of Lights:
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