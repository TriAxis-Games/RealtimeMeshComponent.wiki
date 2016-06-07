### There are a few common parts to mesh sections whether you use separate component arrays, or packed structure vertices.

***

**Clearing a section when you no longer want it**

```cpp
// Clear mesh section 0
RuntimeMesh->ClearMeshSection(0);
	
// Clear all mesh sections
RuntimeMesh->ClearAllMeshSections();
```

***

**Controlling mesh collision for a section**

```cpp
// Check if collision is enabled for section 0
RuntimeMesh->IsMeshSectionCollisionEnabled(0);

// Disable collision for section 0
RuntimeMesh->SetMeshSectionCollisionEnabled(0, false);
```

***

**Controlling visibility of a section**

```cpp
// Chech if section 0 is visible
RuntimeMesh->IsMeshSectionVisible(0);

// Hide section 0
RuntimeMesh->SetMeshSectionVisible(0, false);
```

***
**Controlling shadow casting of a section**

```cpp
// Check if section 0 is casting shadows
RuntimeMesh->IsMeshSectionCastingShadows(0);

// Disable shadow casting for section 0
RuntimeMesh->SetMeshSectionCastsShadow(0, false);
```

***

