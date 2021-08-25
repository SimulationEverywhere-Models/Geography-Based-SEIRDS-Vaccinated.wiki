Now that you have the simulator running, it's time to get to coding. Visual Studio Code is an excellent light to medium weight editor and this page will help you get setup using it on Linux or Windows.
1. https://code.visualstudio.com/Download and install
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
            // <Windows> "name": "Win32",
            // <Linux> "name": "GCC",
            "includePath": [
                "<Path to Cadmium/cadmium/**",
                // <Windows Only> "C:\\Program Files\\Boost\\include\\boost-1_77"
            ],
            /* <Windows> 
               "compilerPath": "C:\\Program Files\\mingw-w64]\\x86_64-8.1.0-posix-seh-rt_v6-rev0\\mingw64\\bin\\cl.exe",
               "cStandard": "c11",
               "cppStandard": "c++17",
            */
            /* <Linux>
               "compilerPath": "/usr/bin/gcc",
               "cStandard": "gnu17",
               "cppStandard": "gnu++14",
            */
            "intelliSenseMode": "${default}"
        }
    ],
    "version": 4
}
```
10. Replace the \<Path to Cadmium\> with your path to that repository
11. In the Explorer again, open src>main.cpp
12. Wait for a moment and see if VSCode shows any errors:
    * _cannot open source file "cadmium..."_ -> You haven't set your Cadmium path correctly in the .json.
    * _cannot open source file "boost..._"-> Double check the path in the .json matches your path (take a look at the version number especially)

### [Optional] Debugging
1. In the .vscode directory create `launch.json`
2. Paste
```
{
    "configurations": [
         {
            "name": "SEVIRDS (Ontario)",
            "type": "cppdbg",
            "request": "launch",
            // <Linux> "program": "${workspaceRoot}/bin/pandemic-geographical_model",
            // <Windows> "program": "${workspaceRoot}/bin/pandemic-geographical_model.exe",
            "args": [ "${workspaceFolder}/config/scenario_ontario.json" ],
            "cwd": "${workspaceRoot}",
            "MIMode": "gdb",
            // <Windows> "miDebuggerPath": "C:\\Program Files\\mingw-w64\\x86_64-8.1.0-posix-seh-rt_v6-rev0\\mingw64\\bin\\gdb.exe",
            "setupCommands": [
                {
                    "description": "Enable pretty-printing for gdb",
                    "text": "-enable-pretty-printing",
                    "ignoreFailures": true
                }
            ]
        }
    ]
}
```
* Before running make sure you have scenario_ontario.json in the config directory. If not
  * **\<Windows\>** `.\run_simulation.ps1 -GenScenario ontario` 
  * **\<Linux\>** `.\run_simulation.sh -gn -a=ontario` 
* You'll also have to build as debug
  * **\<Windows\>** `./run_simulation.ps1 -fullrebuild -verbose -DebugSim`
  * **\<Linux\>** `./run_simulation.sh -rebuild -db`
3. Open the debug pane from the left side (looks like a little bug next to a play button)
4. Make sure _SEVIRDS (Ontario)_ is selected in the dropdown
5. Open main.cpp again. Go to the line with `if (argc < 2)` (should be near the top of the main function) and place a breakpoint (click with your mouse to the blank space before the line number). You should see a red dot appear there
6. Finally, in the debug pane again, press the green button (or F5 on your keyboard). The program should run and then pause on that line (it'll be highlighted in yellow. If you haven't debugged before, it's a little bit much to explain it here but to put it briefly you can pause the program while it's running and peak all the variables being used in the scope where the program is paused.
    1. In the debug pane you'll see the 'Locals' which contain variables set in that scope.
    2. 'Watch' allows you to put it in your own variables or statements to watch. Using the '+' add `argv[1]` as an example of a variable and `argc < 2` as an example of a statement 
    3. The 'Call Stack' allows you to follow the stack from where your current breakpoint (or even error) is located. If you expand Thread #1 you'll see main(). Pausing the program further along in the code like in geographical_cell.hpp will show a longer stack
    4. 'Breakpoints' shows you all the breakpoints you've set. You can turn off ones you don't need right now or even delete them
    5. Lastly, if you right-click a breakpoint and select 'Edit Expression' you can specify when the breakpoint is activated. Try setting the one you already have  to `argc > 3`, run the program and see how it doesn't stop. Now set it to `argc > 2` and it'll stop.

Welcome to debugging 😀

### [Optional - Windows] Integrating Conda into the Terminal
To save some time, we can setup the itegrated terminal in VSCode to auto start with geo_env
1. Click the gear icon at the bottom left
2. Select Settings
3. At the top right select the icon of a file with an arrow (if you hover over it, the tooltip should say 'Open Settings (JSON)')
4. In the json add
```json
    "terminal.integrated.profiles.windows": {
            "Conda (geo_env)": {
            "overrideName": true,
            "path": "pwsh.exe",
            "args": "-NoExit -Command \"conda activate geo_env\"",
            "cwd": "C:/Users/erme2/Documents/Github/Geography-Based-SEIRDS-Vaccinated",
            },
        },
    },
```
5. Open the terminal (Ctrl+`)
6. Next to the '+' expand the dropdown and select 'Conda (geo_env)'
7. Try running a simulation


## OS Irrelevant Tips and Tricks
### Configuring CMake Extension
The CMake extension is nice for the suggestions it provides while editing the CMakeLists.txt and can even build the simulator 😮, but it can get a little pesky when it builds everytime you save the CMakeLists file. Here's how to clean all that up:
1. Click the gear icon at the bottom left
2. Select Settings
3. At the top right select the icon of a file with an arrow (if you hover over it, the tooltip should say 'Open Settings (JSON)')
4. In the json add 
   ```json
    "cmake.configureOnOpen": false,
    "cmake.configureOnEdit": false,
   ```
Additionally you can hide the CMake options on the bottom bar of the editor by right clicking the bar and selecting the CMake option