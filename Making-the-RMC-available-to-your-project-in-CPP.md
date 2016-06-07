## There's a couple quick steps to getting the RMC available from C++

1. Install the plugin to the project (Instructions for getting it from github can be found [here](https://github.com/Koderz/UE4RuntimeMeshComponent/wiki/Installing-the-RMC-from-GitHub))

2. In your projects .Build.cs file you must add "ShaderCore", "RenderCore", "RHI", and "RuntimeMeshComponent"  to the PublicDependencyModuleNames.

    ![C++ Plugin build file include](https://github.com/Koderz/UE4RuntimeMeshComponent/wiki/_new)

3. Then like any other C++ class, include the file  "RuntimeMeshComponent.h" to access the RMC!

