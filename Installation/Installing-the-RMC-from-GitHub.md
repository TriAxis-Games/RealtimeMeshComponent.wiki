**When installing from GitHub, you must compile the plugin yourself. This is easier than you'd think**

1. You will need to start with a code project. You don't have to actually use c++, just to be able to use the plugin from GitHub you need UE4 to compile the plugin. To convert your project into a code project, just go to "Add New C++ Class" in the editor. It doesn't matter what you add here, this is just to force UE4 to setup the c++ project.

2. Unzip the download from above into the "Plugins" folder within your project. If you do not have a "Plugins" folder you'll need to create one. (After you unzip the RMC you should have a folder named "RuntimeMeshComponent" within your "Plugins" directory containing the plugin.)

3. If you're using c++ in your project continue with 4, if not continue at 5.
   
4. Now if you're using c++, you'll want to close your editor and ask UE4 to regenerate the solution file by right clicking on the .uproject file and click "Generate Visual Studio Project Files" or the equivalent for your editor. You may now either compile/run the project from your editor, or launch the uproject and when UE4 asks about building the plugins tell it yes.

5. At this point you should be able to re-launch the uproject file and when the editor prompts to build the plugins you just tell it yes.

6. You should be able to start using the RMC!