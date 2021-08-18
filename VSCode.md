## Windows 10/11 (x64)
1. https://code.visualstudio.com/Download
2. Run the program and from the top open the SEVIRDS folder (File>Open Folder)
3. From the bar on the left, select Extensions (the icon should look like 4 blocks
4. Search for and install these extensions (some of these may already be installed):
   1. ms-vscode.cpptools-extension-pack
   2. ms-vscode.powershell
   3. ms-python.python
   4. ms-python.vscode-pylance
   5. visualstudioexptteam.vscodeintellicode
5. Restart the application for good measure
6. On the left bar select the Explorer (icon looks like two files stacked)
7. You should see the Geography-Based-SEIRDS-Vaccinated directory. Add a folder with the name `.vscode`
8. Create `c_cpp_properties.json` in this folder
9. Paste this
```
{
    "configurations": [
        {
            "name": "Win32",
            "includePath": [
                "<Path to Cadmium>\\cadmium\\**",
                "${workspaceFolder}/**",
                "C:\\Program Files\\Boost\\include\\boost-1_77"
            ],
            "compilerPath": "C:\\Program Files\\mingw-w64]\\x86_64-8.1.0-posix-seh-rt_v6-rev0\\mingw64\\bin\\cl.exe",
            "cStandard": "c11",
            "cppStandard": "c++17",
            "intelliSenseMode": "${default}"
        }
    ],
    "version": 4
}
```
10. Replace the \<Path to Cadmium\> with your path to that repository
10. In the Explorer again, open src>main.cpp
11. Wait for a moment and see if VSCode shows any errors:
    * _cannot open source file "cadmium..."_ -> You haven't set your Cadmium path correctly in the .json. 
    * _cannot open source file "boost..."_ -> Double check the path in the .json matches your path (take a look at the version number especially)
### [Optional] Configuring CMake Extension
### [Optional] Integrating Conda into Visual Studios 
## Ubuntu
1. https://code.visualstudio.com/Download
2. Run the program and from the top open the SEVIRDS folder (File>Open Folder)