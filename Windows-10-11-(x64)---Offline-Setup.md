_The following requires a computer with an internet connection and a way to move data to the offline machine that needs to be setup._

## 1. Get the Installers and Repository
Download each of the following and move them to the offline computer (via USB, portable drive, LAN...)
- [SEVIRDS Repository](https://github.com/SimulationEverywhere-Models/Geography-Based-SEIRDS-Vaccinated/archive/refs/heads/master.zip)
- [PowerShell 7.1.4](https://github.com/PowerShell/PowerShell/releases/download/v7.1.4/PowerShell-7.1.4-win-x64.msi)
- [CMake 3.21.3](https://github.com/Kitware/CMake/releases/download/v3.21.3/cmake-3.21.3-windows-x86_64.msi)
- [GCC 8.1.0](https://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win64/Personal%20Builds/mingw-builds/8.1.0/threads-posix/seh/x86_64-8.1.0-release-posix-seh-rt_v6-rev0.7z)
- [Boost 1.77.0](https://boostorg.jfrog.io/ui/native/main/release/1.77.0/source/) (Get the .zip)
- [Python 3.9.7](https://www.python.org/ftp/python/3.9.7/python-3.9.7-amd64.exe)
- [Anaconda 3](https://repo.anaconda.com/archive/Anaconda3-2021.05-Windows-x86_64.exe)
- [geo_env Conda Environment](https://www.sce.carleton.ca/faculty/wainer/DND/)
- _The GISViewer will not work on an offline system so no need to install Java_

### 1.5 Setting Up Cadmium
Cadmium is dependent on a third-party JSON library and so the repo must first be cloned on the online machine then exported to the offline machine.
1. On the online machine with [git](https://git-scm.com/downloads) installed
2. In a command prompt type navigate to directory to clone the repo
3. Run `git clone https://github.com/SimulationEverywhere/cadmium.git`
4. Once the process completes .zip or .7z the whole directory

_All further instructions assume the above have been moved to the offline system and will only apply to that system_
## 2. Installing SEVIRDS and Cadmium
1. Extract both compressed files in some meaningful location
2. Verify that Cadmium is in the same location as SEVIRDS (but not in the SEVIRDS folder)

## 3. Installing PowerShell7
1. Run the installer and wait for it to complete
2. Open it by typing 'PowerShell 7' in the Windows search
3. Verify that pwsh --version shows the version is at least 7

## 4. Install CMake
1. Run the installer
2. One of the windows in the installer will have a few radio buttons with references to PATH. Select either of them.
3. Continue with the installation process until completed

## 5. Install GCC
1. Extract the folder using 7zip (either on the online or offline machine. As long as the uncompressed folder makes it to the offline machine)
2. Create a folder `C:\Program Files\mingw-w64`
3. Move the extracted folder into this directory
4. Using the Windows Search open `environment variables`
5. In the window that pops up, click 'Environment Variables'
6. In the new window, scroll in the Systems Variables pane until you find 'Path'
7. Select it and click 'Edit'
8. Click 'New' and paste `C:\Program Files\mingw-w64\x86_64-8.1.0-release-posix-seh-rt_v6-rev0\mingw64\bin` in the textbox _(double check this path exists for you in the file explorer)_
9. Click Ok, Ok, and Ok to close all three windows

## 6. Boost
1. Extract the .zip anywhere on the system
2. Enter the extracted directory
3. Open boostrap.bat in a text editor
4. Find the line `call .\build.bat` and append `mingw` to it so that it looks like `call .\build.bat mingw`
5. Save and close the file
6. Open a PowerShell7 and navigate to the extracted directory
7. Run `.\boostrap.bat mingw` and wait for it to finish
8. Run `.\b2.exe install --prefix=C:/Boost/ toolset=gcc` and wait for it to complete (this will take a while)
9. Open a file explorer and navigate to the C drive. There should be a Boost directory, move it into ProgramFiles
10. Now we need to add its location to the PATH. Using the Windows search open 'environment variables'
11. Navigate to the _Path_ variable under **System Variables** and add `C:\Program Files\Boost` as a new entity in the list

## 7. Python
1. Run the installer
2. One of the pages during the installation process should have a reference to PATH. Make sure that option is selected

## 8. Anaconda
1. Run the installer and wait for it to complete
2. Open an Anaconda PowerShell, using the Windows Search
3. Run `conda init`
4. Close the Anaconda shell and open an PowerShell7
5. The command line should have a `(base)` at the beginning such as `(base) PS C:\Users\`

## 9. Conda Environment and Packages
1. Unpack geo_env.tar.gz using 7zip
2. In the geo_env.tar directory unpack geo_env.tar using 7zip
3. Open a PowerShell7 in the geo_env dir
4. Run `.\Scripts\activate.bat`
5. Run `.\Scripts\conda-unpack.exe`
6. Close the terminal
7. Move the geo_env directory to "<path to user directory>\anaconda3\envs" (ex: C:\Users\someUser\anaconda3\envs)
8. Open a PowerShell7 and run `conda activate geo_env`. Verify that the beginning of the terminal line resembles `(geo_env) PS C:\Users\`

## 10. Setting Colors
By default colors are turned off in PowerShell but can be turned on using a registry key
1. Open a PowerShell7
2. Run `Set-ItemProperty HKCU:\Console VirtualTerminalLevel -Type DWORD 1`
3. Restart the shell

## 11. Running a Simulation
Now that everything is setup it's time to run a simulation
1. Navigate to the SEVIRDS repository in a PowerShell7
2. Then run `conda activate geo_env`
3. Run `.\run_simulation.ps1 <config>`
<br>Where `<config>` is the name of a valid config directory (see the ontario and ottawa configs for an example), under `/Scripts/Input_Generator/`, beginning with the name of the region, followed by an underscore, and then whatever else you want. As an example:
4. Copy and paste the 'ontario' directory, found under `/Scripts/Input_Generator/`, in the same directory
5. Rename it to `ontario_noVaccines`
6. In `ontario_noVaccines/default.json`, scroll down till you find `"Vaccinations" : true` and change the `true` to `false`
7. Save the file
8. `.\run_simulation.ps1 ontario_noVaccines`

When it's done and succeeded, you'll just have completed a simulation on the Ontario region with vaccines turned off and the location of the results will be displayed in the terminal. The benefit here is being able to have custom scenarios each in their own separate folder, keeping things tidier and a lot easier to navigate.