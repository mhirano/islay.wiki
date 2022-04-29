Welcome to the islay wiki!

### Features
#### Async command execution
islay supports async worker execution. GUI doesn't freeze if a heavy process is running.
#### Logging
islay uses a super powerful yet simple logging library [spdlog](https://github.com/gabime/spdlog). Check [spdlog's quick start page](https://github.com/gabime/spdlog/wiki/1.-QuickStart) to learn how to use.
#### Image & video capture
Screenshot of the main window can be captured by pressing `Capture` button. You can also capture a movie by pressing `Start` and `Stop`. Captured image/video is saved at the result directory.
#### Graph plot
islay is empowered by [ImPlot](https://github.com/epezent/implot). Learn how to use on the [readme](https://github.com/epezent/implot#usage) or `src/Application.cpp`.
#### Image render switch
OpenCV's image can be rendered either within the main window or as a separate OpenCV window. You can switch the rendering mode by the radio buttons (`imgui` or `OpenCV`) on the left top widget.  
***
### Setup
https://github.com/mhirano/islay/wiki/Setup
***
### Workflow
https://github.com/mhirano/islay/wiki/Workflow
***
### TODOs
* Check if Docker build success on a PC without CUDA environment
