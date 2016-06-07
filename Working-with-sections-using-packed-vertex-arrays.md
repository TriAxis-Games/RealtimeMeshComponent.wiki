### One way to create/update sections is using packed vertex arrays. 

**Instead of individual arrays for each component, this will use one array of structures with all components contained within each struct.**

***

**First you must assemble the mesh data.**

*For simple cases you can use FRuntimeMeshVertexSimple for a standard vertex setup or FRuntimeMeshVertexDualUV for a vertex with 2 UV channels*

```cpp
TArray<FRuntimeMeshVertexSimple> Vertices;
TArray<int32> Triangles;
	
// First vertex
Vertices.Add(FRuntimeMeshVertexSimple(FVector(0, 100, 0), FVector(0, 0, 1), FRuntimeMeshTangent(0, -1, 0), FColor::White, FVector2D(0, 0)));

// Second vertex
Vertices.Add(FRuntimeMeshVertexSimple(FVector(100, 100, 0), FVector(0, 0, 1), FRuntimeMeshTangent(0, -1, 0), FColor::White, FVector2D(0, 1)));

// Third vertex
Vertices.Add(FRuntimeMeshVertexSimple(FVector(100, 0, 0), FVector(0, 0, 1), FRuntimeMeshTangent(0, -1, 0), FColor::White, FVector2D(1, 1)));

// Fourth vertex
Vertices.Add(FRuntimeMeshVertexSimple(FVector(0, 0, 0), FVector(0, 0, 1), FRuntimeMeshTangent(0, -1, 0), FColor::White, FVector2D(1, 0)));


Triangles.Add(0);
Triangles.Add(1);
Triangles.Add(2);
Triangles.Add(0);
Triangles.Add(2);
Triangles.Add(3);
```

***

**Then you can create the mesh section using one of the following two functions**

```cpp
// Create the mesh section
RuntimeMesh->CreateMeshSection(0, Vertices, Triangles);

// Create the section bounding box
FBox SectionBoundingBox(FVector(0, 0, 0), FVector(100, 100, 0));

// Create the mesh section specifying the custom bounding box  (also enables collision, and sets the section update frequency to infrequent)
RuntimeMesh->CreateMeshSection(0, Vertices, Triangles, SectionBoundingBox);
```

***

**When you create a section you have the option of specifying whether to create collision, and also giving the RMC a hint to how the section will be used so it can optimize itself**

```cpp
// Create the mesh section  (also enables collision, and sets the section update frequency to infrequent)
RuntimeMesh->CreateMeshSection(0, Vertices, Triangles, true, EUpdateFrequency::Infrequent);

// Create the section bounding box
FBox SectionBoundingBox(FVector(0, 0, 0), FVector(100, 100, 0));

// Create the mesh section specifying the custom bounding box  (also enables collision, and sets the section update frequency to infrequent)
RuntimeMesh->CreateMeshSection(0, Vertices, Triangles, SectionBoundingBox, true, EUpdateFrequency::Infrequent);
```

***

**To update a section once it has been created, you can alter your mesh data and call UpdateMeshSection**

There are 4 variants of UpdateMeshSection, 2 of which accept a new Triangle buffer, and 2 that don't, and of each set of 2, one accepts a custom bounding box, and the other calculates it internally.

```cpp
// This version updates only the vertices
RuntimeMesh->UpdateMeshSection(0, Vertices);

// This version updates the vertices and triangles
RuntimeMesh->UpdateMeshSection(0, Vertices, Triangles);

// Create the section bounding box
FBox SectionBoundingBox(FVector(0, 0, 0), FVector(100, 100, 0));

// This version updates only the vertices and also specifies custom bounding box
RuntimeMesh->UpdateMeshSection(0, Vertices, SectionBoundingBox);

// This version updates the vertices and triangles and also specifies custom bounding box
RuntimeMesh->UpdateMeshSection(0, Vertices, Triangles, SectionBoundingBox);
```