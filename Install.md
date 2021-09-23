# Mac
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

Now you are ready to drink;)