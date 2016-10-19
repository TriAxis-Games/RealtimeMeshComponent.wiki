**When installing from GitHub, you have two options other than cloning the repo using git.**

1. Release versions can be downloaded from **[here](https://github.com/Koderz/UE4RuntimeMeshComponent/releases)**

2. You can also get the absolute latest changes (and likely all the latest bugs) from **[here](https://github.com/Koderz/UE4RuntimeMeshComponent)**. Just use the !["Clone or download" button](http://puu.sh/pjsqn/31fe26af94.png)  and select "Download ZIP"


**To setup the RMC you'll need to complete the following:**

1. You need a code project. This doesn't mean you have to use c++ for anything, just that you have to have a code project for it to compile the RMC. To convert your project into a code project do "Add New C++ Class" which will setup everything needed.

2. Unzip the download from above into the "Plugins" folder within your project. If you do not have a "Plugins" folder you'll need to create one. (After you unzip the RMC you should have a folder named "RuntimeMeshComponent" within your "Plugins" directory containing the plugin.)

3. If you have code in your project, or if you're not on a Win64 platform, you will need to regenerate the project files for your development environment. For Visual Studio, you will need to right click the .uproject file and click "Generate Visual Studio project files"

4. You can now either compile and run the editor from the Visual Studio (or other environment)  project, or launch the game and it will build the plugin if necessary.