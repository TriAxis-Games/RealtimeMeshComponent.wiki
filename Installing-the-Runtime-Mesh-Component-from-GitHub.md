**When installing from GitHub, you have two options other than cloning the repo using git.**

1. Release versions can be downloaded from **[here](https://github.com/Koderz/UE4RuntimeMeshComponent/releases)**

2. You can also get the absolute latest changes (and likely all the latest bugs) from **[here](https://github.com/Koderz/UE4RuntimeMeshComponent)**. Just use the !["Clone or download" button](http://puu.sh/pjsqn/31fe26af94.png)  and select "Download ZIP"


**To setup the RMC you'll need to complete the following:**

1. Unzip the download from above into the "Plugins" folder within your project. If you do not have a "Plugins" folder you'll need to create one. (After you unzip the RMC you should have a folder named "RuntimeMeshComponent" within your "Plugins" directory containing the plugin.)

2. If you have code in your project, or if you're not on a Win64 platform, you will need to regenerate the project files for your development environment. For Visual Studio, you will need to right click the .uproject file and click "Generate Visual Studio project files"

3. You can now either compile and run the editor from the Visual Studio (or other environment)  project, or launch the game and it will build the plugin if necessary.