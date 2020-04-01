## There are a few main parts of the RMC whether you use it from BP, or C++, or both.

###Everything is sections!
Within one instance of the RMC you can have multiple different mesh sections. Each one of which has it's own material, can have its own structure, can be updated independently, and can opt in or out of several other things.

**Each section can individual control:**
* Visibility
* Shadow casting
* Collision*
* Update Frequency (Trade-off between rendering and update performance)
* Vertex structure (Example: One section can have 2 UVs while the others have 1)


*While mesh collision can be enabled/disabled per section, if you use a simple collision representation for the component then none of the sections will have mesh collision.

***

###There are 2 types of collision support!

* First, mesh collision!  This type of collision is best suited for things like terrain or buildings, as it can only handle static objects. It has the highest detail and is the simplest to use, but carries one major drawback. Every time you update a mesh section of the RMC it will have to cook the entire sections collision mesh again. This is a *VERY* slow process, but usually results in very good quality and performance collision detection once cooked.

* Second, convex collision!  This type of collision is best suited for dynamic objects where you need to simulate physics. It has some added complexity where you have to break up your object into one or more convex hulls.  This still requires cooking like the mesh collision above but is usually far faster to cook, but you'll have to do the work of dividing up your objects into convex parts.
