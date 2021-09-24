### Tricks behind islay
TODO: Write code structure and design pattern.
***
### Features
#### Async command execution
islay supports async worker execution without GUI freezing. GUI doesn't freeze if a heavy process is running.
#### Logging
islay is empowered by a super powerful yet simple logging library [spdlog](https://github.com/gabime/spdlog). Check [spdlog's quick start page](https://github.com/gabime/spdlog/wiki/1.-QuickStart) to learn how to use.
#### Image & video capture
Screenshot of the main window can be captured by pressing `Capture` button. You can also capture a movie by pressing `Start` and `Stop`. Captured image/video is saved at the result directory.
#### Graph plot
islay is empowered by [ImPlot](https://github.com/epezent/implot). Learn how to use on the [readme](https://github.com/epezent/implot#usage) or `src/Application.cpp`.
#### Image render switch
OpenCV's image can be rendered either within the main window or as a separate OpenCV window. You can switch the rendering mode by the radio buttons (`imgui` or `OpenCV`) on the left top widget.  
***
### Experiments with islay
#### Config
#### Results
For each application launch, a result directory is automatically created under `result/` directory (by default) identified by execution date.
You can modify the location of the result directory by CMake.

For example, if you run the program at 00:11:22 on January 2nd, 2020, a result directory named `20200102-001122` will be generated under `result/`.
```
islay
└── result - Parent directory of results
    └── 20200101-001122 – Result for each experiment
```
All the results should be saved on the result directory.

#### Resource management
All the resources for experiments are stored in `res` directory by default. In the case that you want to use external drive for BLOB, you can modify the location of the resource directory by CMake.
```CMake
cmake -DOpenCV_DIR=/Users/mhirano/opencv-4.3.0/build -DRESOURCE_DIRECTORY=/path_to_the_resource_directory ..
```

***
### Directory structure
```
islay
├── 3rdparty                    # 3rdparty libraries that islay depends
├── cmake                       # FindXYZ.cmake
├── config                      # Config for experiments
│   └── config_default.json.in  # Default config file
├── font                        # Font for Japanese
├── include                     # header files
├── res                         # Resources
├── result                      # Parent directory of results
│   └── 20200101-001122         # Result for each experiment
│       └── config.json         # Config for the experiment
└── src                         # source files
```