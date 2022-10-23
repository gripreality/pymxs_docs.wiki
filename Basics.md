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
