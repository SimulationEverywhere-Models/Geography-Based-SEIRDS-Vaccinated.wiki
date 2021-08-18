# Windows 10/11 (x64)
So you've chosen to run on Windows? Excellent choice. Let's get you setup 😃

## 1. Git
Once you have your editor fired up, you need get setup with Git. With this you'll be able to get the repository and upload your changes so they're safe and sound in the cloud. Get the latest version of [Git](https://git-scm.com/downloads). Verify you have it working by opening a PowerShell and typing `git --version`.
### 2.1 [Optional] GitHub Desktop
GitHub offers program that greatly simplifies interfacing with the service. Highly recommended -> [GitHub Desktop Client](https://desktop.github.com/)

## 2. Cloning the Repository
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

## 3. Getting Cadmium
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

## 4. PowerShell 7
The build script uses modern features not found in the version of PowerShell that comes with Windows (at least not in 2021) and the latest will need to be installed.
1. Get the latest Windows .msi version for your system's architecture https://github.com/PowerShell/PowerShell/releases
2. Install it
3. Open it by typing 'PowerShell 7' in the Windows search
4. Verify that `pwsh --version` shows the version is **at least** 7

## 5. Test Run
Before we move on to the dependencies, let's do a dry run and make sure everything is setup correctly so far.
1. In the PowerShell navigate to the SEVIRDS directory
2. `./run_simulation.ps1 -rebuild -verbose`
<br>You should see `Cadmium [Found]` followed by `python [NOTFOUND]`. This is good.

## 6. CMake
The next one to get is CMake and it's more or less the same process.
1. Download the correct .msi from the [link](https://cmake.org/download/) in the terminal (Ctrl+Click)
2. Run it
3. In installer, one page will have PATH options. Select one of the two 'Adds'
4. Continue through with the installation process
4. Restart the terminal and try the command again (You may have to restart your system for the PATH variable to become system wide)

## 7. Python
With the last print in the terminal, there should be link to the python install [page](https://www.python.org/downloads/)
 1. Download
 2. Run the installer
 3. On one of the pages there will be an option to 'add to PATH'. Make sure this is selected.
 3. Restart the terminal and run the same command. It should say `python [FOUND]`

## 8. Conda
Now onto Conda. This package manager helps aggregate all the python libraries we need in one place.
1. Install Anaconda using the [link](https://www.anaconda.com/products/individual#windows) in the terminal
2. Once installed search for (using the Windows search) 'Anaconda Powershell'
3. `conda init`
4. Close the Anaconda shell and the other shell
5. Now open another powershell 7
6. The command line should have a `(base)` at the beggining of it, like `(base) PS C:\Users\`
7. ```
   conda create --name geo_env
   conda activate geo_env
   conda install geopandas numpy matplotlib
   ```

## 9. Gcc
We're almost done, but we still need the C++ compiler before being able to build and run a simulator.
1. Get the installer at the [link](https://www.msys2.org/)
2. Run the install and make sure the archicteture is set to x86_64, threads = posix, and exception = seh
3. Complete the installation
4. In the Windows Search type `edit the system environment variables` and open the first thing that popups
5. In the window that pops up, click the 'Environment Variables'
6. In the new window, scroll in the Systems Variables pane until you find 'Path'
7. Click it and click the button 'Edit'
8. Click 'New' and paste `C:\Program Files\mingw-w64\x86_64-8.1.0-posix-seh-rt_v6-rev0\mingw64\bin` in the textbox
9. Click Ok, Ok, and Ok to close all three windows
10. Now relaunch the powershell, navigate to SEVIRDS, and rerun the same command

## 10. geo_env
Now we've already installed this we just need to activate it.
<br>&emsp;`conda activate geo_env`
And you'll have to do this everytime in the future before running in fresh powershell. As long as the command line starts with (geo_env) you're good. Now all the dependencies should return as [FOUND].

## 11. Boost
This is the very last thing. It's a C++ librabry that's mainly used by Cadmium and so we need to install it
1. Head over to the [boost page](https://www.boost.org/) and find the latest version under 'Current Release'
2. Download the .zip (or the .7z if you have 7Zip on your system)
3. Extract it and in a pwsh7 enter the directory
4. `.\bootstrap.bat mingw`. If it fails go to 12.1 if it succeeds go to 12.2
### 11.1. Failed
There's actually a small bug (at the time of writing) in the bat file that doesn't allow you to pick a different toolset other then msvc and since we didn't install Visual Studios it throws an error.
1. Open the file in a text editor
2. Closer to the top of the file there's the line `call .\build.bat`. Add `mingw` to the end of the line
3. Save and close, then rerun the bootstrap in the terminal. 🤞 it works
### 11.2 Succeeds
1. `.\b2.exe install --prefix=C:/Boost/ toolset=gcc` (This will take a while to complete)
2. Once it's done check your C drive (right at the root) and you should see a Boost directory. Move it into ProgramFiles
3. Now we need to add it to the PATH. In the Windows search type 'environment variables' and select the first option
4. Navigate to the _path_ varibale under **System Variables** and add `C:\Program Files\Boost` as a new entity in the list
That should be it!

## 12. Colors
By default PowerShell doesn't have terminal colors enabled and a good amount of colors are used to make it clearer to spot important information. Luckily it's pretty easy to turn on. Paste the following command in the shell:
<br>```Set-ItemProperty HKCU:\Console VirtualTerminalLevel -Type DWORD 1```
<br>Now restart the shell. Navigate back to SEVIRDS. `conda activate geo_env`. `.\run_simulation.ps1 -GenScenario on`
<br>You should see the progress in color and not like `←[033m`

## 13. Running a simulation
Now that everything is setup it's time to run a simulation.
<br>```.\run_simulation.ps1 on```
<br>When it's done and it succeeded, the location of the results will be displayed in the terminal.

## 14. GIS Viewer [Temporary]
Currently the GIS Viewer requires Java to be setup, however work on a new parser is being done now and so this section is marked as temporary and why it is not included as a dependency.
1. Download the latest version compatible with your computer at: https://www.oracle.com/java/technologies/javase-downloads.html
2. Instal it
3. Restart the shell and do all the steps to get setup for a simulation (don't forget to activate geo_env!)
4. Run a simulation
5. When it finishes open a browser at the link provided in the terminal
6. On the webpage, click in the box and navigate to the simulation run that just completer (path is displayed in the shell alongside the link)
7. Upload the 4 files in the directory (messages, .geojson, structure, visualization)
8. Click 'Open', then 'Load Simulation'
9. You should see a map and a dropdown at the top left. Have fun exploring 😄

## For Developers
Now that you have the simulator running, it's time to get to coding. I ([Eric Mereu](https://github.com/Fosmos)) used Visual Studio Code so I know how to get you setup in that editor. If you prefer another go for it, but be sure to come back here and add the steps to getting it to work.
* [VSCode](https://github.com/SimulationEverywhere-Models/Geography-Based-SEIRDS-Vaccinated/wiki/VSCode#windows-1011-x64)