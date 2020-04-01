##Using the RMC from blueprints is much like the UProceduralMeshComponent in UE4.


**There's a couple simple steps to getting things rendering on screen!**

1. First add a "Runtime Mesh" to your actor.

2. Second create your mesh data! (Normals/Tangents/UV0/UV1/Colors are all optional)

3. Pass your mesh data into CreateMeshSection! (Normals/Tangents/UV0/UV1/Colors must all be the same length as the "Vertices" if they're supplied)
 
**A minimal example filling the positions and triangles only (notice the 6 elements of Triangles index the 4 vertices)**
![Minimal Example of BP section.](http://puu.sh/pjCe2/013648ee62.png)


**A more complete example filling all the parts necessary to get a textured quad:**
![](http://puu.sh/pjDr8/e9412987b5.png)

***

**After you create a section, you can update it using "Update Mesh Section"  passing in the updated data.**

You do not have to supply all parts again, just what changed!
![](http://puu.sh/pjDJH/bdfd107ded.png)

***

**When you no longer want a mesh section. You can clear it!**

![](http://puu.sh/pjEn1/ac2fc95ef2.png)

***

**Some notes on the example above:**

1. The "Section Index" is a unique identifier for this section. You can use it later to update the section, or clear it when you no longer want it.

2. If you want to use the second UV channel, UV1, you must supply it when you create the section or it will be ignored in UpdateMeshSection later. (If it's not supplied a vertex buffer is created without the extra texture channel saving memory)

3. "Create Collision" is used to enable mesh collision for this section.

4. "Update Frequency" is used to tell the RMC how frequently you plan to update this section. The less frequent you update it, the faster the rendering path it can use! 