_If you already have Linux running, skip to [Setting Up Linux](#setting-up-linux)._
### Oracle VM VirtualBox
If you're running on an OS other then Linux but would like to use it
1. Follow [this guide](https://www.wikihow.com/Install-Ubuntu-on-VirtualBox) to get your Linux Virtual Machine setup
2. Once everything is setup and running, power off the machine and select 'Settings' for that machine the Virtual Box application window
3. On the System page and under the Motherboard tab, verify that 'Hardware Clock in UTC Time' is selected
4. On the Processor tab, set the number of processors to as many as you can before entering the red zone, and verify that the execution cap is 100%
5. On the Acceleration tab, set the Paravirtualization to KVM and enable Nested Paging
6. Set the Video Memory to the maximum, on the Display page, the Graphics Controller to VSMVGA, and enable 3D Acceleration if possible
7. Verify the Network Adapter is enabled on the Network Page
8. Close the Settings Window
9. Download the [Oracle VM VirtualBox Extension Pack](https://www.virtualbox.org/wiki/Downloads) and install it
10. Start the Linux Machine again and from the Virtual Machine window Linux is running in, select Devices>Insert Guest Additions CD Image
11. When prompted, select 'run'
12. Once finished close the terminal that popped up, right click the disk on the desktop and select eject
13. Power off the machine and open the Settings again
12. On the System page and under the Processor tab, enable Nested VT-x/AMD-V (hopefully it's not greyed out)
    * If running a Windows Host you can't have [Core Isolation](https://www.auslogics.com/en/articles/core-isolation-and-memory-integrity/) enabled on your system since only one application can use virtualization at the same time
## Setting Up Linux
Open a terminal and run these commands
```
sudo apt update
sudo apt install gcc
sudo apt install python3
sudo apt install default-jre
sudo apt install cmake
sudo apt install libboost-dev
sudo apt install libboost-all-dev
```
### Conda
1. Select 64-Bit (x86) Installer (Linux) from https://www.anaconda.com/products/individual
2. Run the .sh form a terminal
3. Once finished, reopen the terminal and run:
   ```
   conda create --name geo_env
   conda activate geo_env
   conda install geopandas numpy matplotlib
   ```
## Setup SEVIRDS on Linux
### Cadmium
1. In the file explorer, select a location to download Cadmium, right click and open in a terminal
2. 
   ```
   git clone https://github.com/SimulationEverywhere/cadmium.git
   cd cadmium
   git submodule update --init --recursive
   ```
### SEVIRDS
1. In the same directory where Cadmium is stored (but not in the Cadmium directory itself!)
2. `git clone https://github.com/SimulationEverywhere-Models/Geography-Based-SEIRDS-Vaccinated.git`
## Running a Simulation
1. Open a terminal in the SEVIRDS repository
2.
  ```
  conda activate geo_env
  ./run_simulation.sh -a=ontario
  ```
_You may get an error saying "could not find command run_simulation.sh". In that case run `chmod +x run_simulation.sh`, then try again._
## [Optional] Valgrind Memory Leak Checker and Performance Profiler
Valgrind is useful for checking if memory is being leaked during execution and you can also run it to profile the model's performance and get useful feedback such as which function or even line in code is taking most of the system resources.
### Memory Leak Checker
1. `sudo apt install valgrind`
2. Navigate to the SEVIRDS repo in the terminal
3. `./run_simulation.sh -val -a=ontario`
This will take much longer to run
### Profiling
1. `sudo apt install valgrind kcachegrind`
2. Navigate to the SEVIRDS repo in the terminal
3. ./run_simulation.sh -p -a=ontario
4. Once it's done you can either look at the raw file in bin/ (it'll be called callgrind.out.####) or you can open the KCachegrind application and open that same file to get more comprehensive view of the results
## [Optional] [VSCode](https://github.com/SimulationEverywhere-Models/Geography-Based-SEIRDS-Vaccinated/wiki/VSCode)

