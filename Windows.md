# Windows
So you've chosen to run on Windows? Excellent choice. Let's get you setup 😃

## 1. The Editor
All the setup below has been done using Visual Studio Code so for the simplest setup this one is recommended and the latest version can be found [here](https://code.visualstudio.com/Download). If you're already comfortable with your own editor have at it! There's still some steps you'll want to look at, like which dependencies need to be fulfilled.

## 2. Git
Once you have your editor fired up, you need get setup with Git. With this you'll be able to get the repository and upload your changes so they're safe and sound in the cloud. Get the latest version of [Git](https://git-scm.com/downloads). Verify you have it working by opening a PowerShell and typing `git --version`.
### 2.1 [Optional] GitHub Desktop
GitHub offers program that greatly simplifies interfacing with the service. Highly recommended -> [GitHub Desktop Client](https://desktop.github.com/)

## 3. Cloning the Repository
Now it's time to get the SEVIRDS repository onto your system.
### Via Git and the CommandLine
1. Open a terminal and navigate to directory where you'd want to have it, say the Documents folder
2. `git clone https://github.com/SimulationEverywhere-Models/Geography-Based-SEIRDS-Vaccinated.git`
3. Once it's done you'll have the repo on your computer all ready to go (Continue to step 4)
### Via GitHub Desktop
1. With the app open, go to File>Clone Repository
2. In the window that pops up, go to the URL tab and set the url to https://github.com/SimulationEverywhere-Models/Geography-Based-SEIRDS-Vaccinated.git
3. Verify the path is where you want it to store it, then hit 'clone'
4. Once it's done you're all set!

## 4. Getting Cadmium
The simulator depends on another repository, Cadmium, so you'll have to clone that one as well. It's the same steps as before but you need to make sure it's in the same directory as the one you just got. So, for example if your folder looks like:
    <br>&emsp;Documents
    <br>&emsp;&emsp;↳ GitHub
      <br>&emsp;&emsp;&emsp;↳ Geography-Based-SEIRDS-Vaccinated
<br>Then you would clone the Cadmium repo in the GitHub directory so that the tree would look like this:
    <br>&emsp;Documents
    <br>&emsp;&emsp;↳ GitHub
      <br>&emsp;&emsp;&emsp;↳ Geography-Based-SEIRDS-Vaccinated
      <br>&emsp;&emsp;&emsp;↳ Cadmium
<br> Here's the clone link: https://github.com/SimulationEverywhere/cadmium.git

## 5. Test Run
Before we move on to the dependencies, let's do a dry run and make sure everything is setup correctly so far.
1. Open a PowerShell in the directory of SEVIRDS
2. `./run_simulation.ps1 -rebuild -verbose`
You should see `Cadmium [Found]` followed by `python [NOTFOUND]`. This is good.

## 6. Installing Python
With the last print in the terminal, there should be link to the python install [page](https://www.python.org/downloads/)
 1. Download
 2. Run the installer
 3. On one of the pages there will be an option to 'add to PATH'. Make sure this is selected.
 3. Restart the terminal and run the same command. It should say `python [FOUND]`

## 7. Installing CMake
The next one to get is CMake and it's more or less the same process.
1. Download the correct .msi from the [link](https://cmake.org/download/) in the terminal (Ctrl+Click)
2. Run it
3. In installer, one page will have PATH options. Select one of the two 'Adds'
4. Continue through with the installation process
4. Restart the terminal and try the command again (You may have to restart your system for the PATH variable to become system wide)

## 8. Installing Conda

