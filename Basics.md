Assuming we use `from pymxs import runtime as rt`

***

## **Selecting Objects**

    #Select All Objects in Scene
    rt.select(rt.objects)
    
    #Assigning them to a list
    sceneObjects = rt.getCurrentSelection()

***

    #Select All Lights in Scene
    rt.select(rt.lights)

## **Unifying Max Lights to UE4 Lights**

    RotatePivotOnly(obj, rt.EulerAngles(0 , 90, 0))
                        
    rotX, rotY, rotZ = UEUnits2Max(light["rotation"], "rotate")
                                    
    e = rt.eulerToQuat(rt.EulerAngles(0, 0, 0), order=1)
        
    obj.rotation = e
                          
    rt.rotate(obj, rt.angleAxis(rotZ , rt.point3(1, 0, 0)))
    rt.rotate(obj, rt.angleAxis(rotX , rt.point3(0, 1, 0)))
    rt.rotate(obj, rt.angleAxis(rotY , rt.point3(0, 0, 1)))