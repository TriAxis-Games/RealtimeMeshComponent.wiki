### Convex collision is useful for when you want dynamic objects that can simulate physics.

**WARNING: Some platforms are unable to support either form of collision!**

Mesh collision is useful for things like terrain, buildings, and other static objects where you want per poly collision, but the downside is it cannot handle moving objects. This is where convex collision comes in!

First, to use convex collision, you will need to break up your mesh into one or more convex parts. This will create a convex hull around the list of points you give it, so concave features will disappear.

***

**First we need to enable simple collision by disabling ComplexAsSimple collision**

```cpp
RuntimeMesh->bUseComplexAsSimpleCollision = false;
```

**We'll then need our hull points:**

```cpp
TArray<FVector> Vertices;
Vertices.Add(FVector(0, 100, 0));
Vertices.Add(FVector(100, 100, 0));
Vertices.Add(FVector(100, 0, 0));
Vertices.Add(FVector(0, 0, 0));
Vertices.Add(FVector(0, 100, 100));
Vertices.Add(FVector(100, 100, 100));
Vertices.Add(FVector(100, 0, 100));
Vertices.Add(FVector(0, 0, 100));
```

**Then we pass those into AddCollisionConvexMesh:**

```cpp
RuntimeMesh->AddCollisionConvexMesh(Vertices);
```

**To clear convex collision:**

```cpp
RuntimeMesh->ClearCollisionConvexMeshes();
```

**To set all convex elements which will replace any current hulls**

```cpp
RuntimeMesh->SetCollisionConvexMeshes(ConvexElements);
```
