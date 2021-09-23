islay is designed to be cross-platform but it's currently verified with Ubuntu (18.04LTS, 20.04LTS) and Mac (newer than High-Sierra). Check below to learn how to install and be ready to drink;)

## Ubuntu
### 1. Install dependencies
- `OpenCV` for image processing
- `Boost` for file system
- Dependencies for Dear ImGui
    - `SDL2` for OpenGL library
    - `GLFW` for OpenGL library
    - `GLM` for math library for graphics
    - `GLEW` for OpenGL library
    ```Shell
    sudo apt update # Be sure to update repository
    sudo apt install -y libsdl2-dev
    sudo apt install -y libx11-dev xorg-dev libglu1-mesa libglu1-mesa-dev libgl1-mesa-glx libgl1-mesa-dev
    sudo apt install -y libglfw3 libglfw3-dev
    sudo apt install -y libglm-dev
    sudo apt install -y libglew-dev
    ```

### 2. Build
```Shell
git clone https://github.com/mhirano/islay.git --recursive    
mkdir build
cd build
cmake -DOpenCV_DIR=/path_to_your_opencv/
make
```
(Note islay is hosted on GitHub as a public template reposity. You can generate a repo using this template instead of `git clone`)

## Mac
### 1. Install dependencies
*Homebrew* is a package manager for Mac. Visit [https://brew.sh/index_ja](https://brew.sh/index_ja) to install Homebrew.
- `OpenCV` for image processing  
Build OpenCV by yourself or via Homebrew.
    ```Shell
    brew install opencv
    ```
- `Boost` for file system
    ```Shell
    brew install boost
    brew install glfw
    brew install glm
    brew install glew
    ```
- Dependencies for Dear ImGui  
    - `SDL2` for OpenGL library
    - `GLFW` for OpenGL library
    - `GLM` for math library for graphics
    - `GLEW` for OpenGL library
    ```Shell
    brew install sdl2
    brew install glfw
    brew install glm
    brew install glew
    ```
### 2. Build
```Shell
git clone https://github.com/mhirano/islay.git --recursive    
mkdir build
cd build
cmake -DOpenCV_DIR=/path_to_your_opencv/
make
```