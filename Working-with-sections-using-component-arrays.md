### One way to create/update sections is using separate arrays for each component (position, normal, tangent, vertex color, UV)
This has the benefit of being simple, and is also a quick way to transition from the UProceduralMeshComponent!

***

**First you must assemble the mesh data.**

	TArray<FVector> Vertices;
	TArray<FVector> Normals;
	TArray<FRuntimeMeshTangent> Tangents;
	TArray<FColor> VertexColors;
	TArray<FVector2D> TextureCoordinates;
	TArray<int32> Triangles;



	// First vertex
	Vertices.Add(FVector(0, 100, 0));
	Normals.Add(FVector(0, 0, 1));
	Tangents.Add(FRuntimeMeshTangent(0, -1, 0));
	VertexColors.Add(FColor::White);
	TextureCoordinates.Add(FVector2D(0, 0));

	// Second vertex
	Vertices.Add(FVector(100, 100, 0));
	Normals.Add(FVector(0, 0, 1));
	Tangents.Add(FRuntimeMeshTangent(0, -1, 0));
	VertexColors.Add(FColor::White);
	TextureCoordinates.Add(FVector2D(0, 1));

	// Third vertex
	Vertices.Add(FVector(100, 0, 0));
	Normals.Add(FVector(0, 0, 1));
	Tangents.Add(FRuntimeMeshTangent(0, -1, 0));
	VertexColors.Add(FColor::White);
	TextureCoordinates.Add(FVector2D(1, 1));

	// Fourth vertex
	Vertices.Add(FVector(0, 0, 0));
	Normals.Add(FVector(0, 0, 1));
	Tangents.Add(FRuntimeMeshTangent(0, -1, 0));
	VertexColors.Add(FColor::White);
	TextureCoordinates.Add(FVector2D(1, 0));

	Triangles.Add(0);
	Triangles.Add(1);
	Triangles.Add(2);
	Triangles.Add(0);
	Triangles.Add(2);
	Triangles.Add(3);

***

**Then you can create the mesh section using one of the following two functions**

	// Create the mesh section (Accepting defaults for collision, and update frequency)
	RuntimeMesh->CreateMeshSection(0, Vertices, Triangles, Normals, TextureCoordinates, VertexColors, Tangents);

	// Create the mesh section with 2 UV channels (Accepting defaults for collision, and update frequency)
	RuntimeMesh->CreateMeshSection(0, Vertices, Triangles, Normals, TextureCoordinates, TextureCoordinates2, VertexColors, Tangents);

***

**When you create a section you have the option of specifying whether to create collision, and also giving the RMC a hint to how the section will be used so it can optimize itself**

	// Same as the CreateMeshSection above except we now enable collision and set the section to infrequent updates
	RuntimeMesh->CreateMeshSection(0, Vertices, Triangles, Normals, TextureCoordinates, VertexColors, Tangents, true, EUpdateFrequency::Infrequent);

	// Same as the CreateMeshSection above with 2 UVs except we now enable collision and set the section to infrequent updates.
	RuntimeMesh->CreateMeshSection(0, Vertices, Triangles, Normals, TextureCoordinates, TextureCoordinates2, VertexColors, Tangents, true, EUpdateFrequency::Infrequent);

***

**To update a section once it has been created, you can alter your mesh data and call UpdateMeshSection**

There are 4 variants of UpdateMeshSection, 2 of which accept a new Triangle buffer, and 2 that don't, and of each set of 2, one accepts 1 UV channel and the other accepts 2 UV channels. You should take care to match the update function with the create, so if you create a section with 2 UV channels, use the update function with 2 UV channels.

	// This version accepts 1 UV channel
	RuntimeMesh->UpdateMeshSection(0, Vertices, Normals, TextureCoordinates, VertexColors, Tangents);

	// This version accepts 2 UV channels
	RuntimeMesh->UpdateMeshSection(0, Vertices, Normals, TextureCoordinates2, VertexColors, Tangents);

	// This version accepts 1 UV channel and a new Triangle buffer
	RuntimeMesh->UpdateMeshSection(0, Vertices, Triangles, Normals, TextureCoordinates, VertexColors, Tangents);

	// This version accepts 2 UV channels and a new Triangle buffer
	RuntimeMesh->UpdateMeshSection(0, Vertices, Triangles, Normals, TextureCoordinates2, VertexColors, Tangents);