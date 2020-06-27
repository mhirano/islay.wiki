Welcome to the islay wiki!
# How to Install
For Ubuntu users:
For Mac users:

### 1. Install dependencies
- OpenCV for image processing
- Dependencies for Dear ImGui  
    - SDL2 for OpenGL library
    - GLFW for OpenGL library
    - GLM for math library for graphics
```Shell
$ sudo apt update # Be sure to update repository
$ sudo apt install -y libsdl2-dev
$ sudo apt install -y libx11-dev xorg-dev libglu1-mesa libglu1-mesa-dev libgl1-mesa-glx libgl1-mesa-dev
$ sudo apt install -y libglfw3 libglfw3-dev
$ sudo apt install -y libglew-dev
$ sudo apt install -y libglm-dev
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


   