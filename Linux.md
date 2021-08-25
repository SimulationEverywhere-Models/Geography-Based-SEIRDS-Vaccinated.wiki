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
sudo apt install make
sudo apt install libboost-dev
sudo apt install libboost-all-dev
```
### Conda
## Setup SEVIRDS on Linux
### Cadmium
### SEVIRDS
## [Optional] VSCode
