Welcome to the islay wiki!
# How to Install
For Ubuntu users:
For Mac users:



## For Mac users
### 1. Install dependencies
*Homebrew* is a awesome package manager for Mac. Visit `https://brew.sh/index_ja` to install Homebrew.
- OpenCV for image processing  
Build OpenCV by yourself or via Homebrew.
- Dependencies for Dear ImGui  
    - SDL2 for OpenGL library
    - GLFW for OpenGL library
    - GLM for math library for graphics
```Shell
$ brew install sdl2
$ brew install glfw
$ brew install glm
```
### 2. Build
```Shell
$ git clone https://github.com/mhirano/islay.git --recursive    
$ mkdir build
$ cd build
$ cmake -DOpenCV_DIR=/path_to_your_opencv/
$ make
```

Now you are ready to drink;)

# How to work with islay


   