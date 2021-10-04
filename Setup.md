islay is designed to be cross-platform but it's currently verified with Ubuntu (18.04LTS, 20.04LTS) and Mac (newer than High-Sierra).  
Check below to learn how to setup and be ready to drink :tumbler_glass: 

There two ways to setup islay
1. **Setup on local environment**  
Install all the dependencies in your local environment. 
1. **Setup on Docker (experimental)**  
Setup build environment for islay in Docker and access to the container using SSH.  
CLion provides a powerful way for [remote build](https://www.jetbrains.com/help/clion/remote-development.html) via SSH.  
Note it seems almost no overhead for virtualization by Docker on Ubuntu.  
**This is not fully functional for now, e.g results may be saved only on a Docker container, debugging needs further setting.**

## Setup on local environment
### On Ubuntu
#### 1. Install dependencies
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

#### 2. Build
```Shell
git clone https://github.com/mhirano/islay.git --recursive    
mkdir build
cd build
cmake -DOpenCV_DIR=/path_to_your_opencv/
make
```
(Note islay is hosted on GitHub as a public template reposity. You can generate a repo using this template instead of `git clone`)

### On Mac
#### 1. Install dependencies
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
#### 2. Build
```Shell
git clone https://github.com/mhirano/islay.git --recursive    
mkdir build
cd build
cmake -DOpenCV_DIR=/path_to_your_opencv/
make
```

## Setup on Docker with CLion
### 1. Setup build environment on Docker 
1. Install docker-compose
Install [Docker Compose](https://docs.docker.com/compose/install/) and make sure you successfully run the command below.
    ```Shell
    docker-compose -version
    ```
1. Build docker image
    ```Shell
    cd docker-env
    chmod 755 build.sh && ./build.sh
    ```
1. Run container
    ```Shell
    chmod 755 create_and_start.sh && ./create_and_start.sh
    ```
### 2. Setup Xhost
1. Check Display ID as below. In most environment, it is `:0`
    ```Shell
    echo ${DISPLAY}
    ```
1. Allow X server to accept connections from Docker.
    ```Shell
    xhost +local:
    ```
    This has to be executed when you reboot your PC. To automatically do this at boot on Ubuntu, use the following command.
    ```Shell
    echo "xhost +local:" >> ~/.bashrc
    ```
    **[TODO] This way is reportedly vulnerable. Fix this.**
### 3. Setup CLion
1. Install CLion
1. Go to [File]->[Setting]->[Build, Execution, Deployment]->[Toolchains]
1. Connect to the container via SSH. Add `Remote Host` by pressing `+`.  
<img src="https://user-images.githubusercontent.com/4266569/135723863-db05cb16-017f-4642-b259-e910f90b6ffd.png" width="600"><br>
1. Click the gear icon at `Credentials:` and configure as follows. Note, the password is `password`.  
You should change the password if you deploy the container accessible from outside.
The password is set like `root:password` at `islay/docker-env/Dockerfile`.
<img src="https://user-images.githubusercontent.com/4266569/135723856-be59aff6-fec4-4e5b-ad2f-beb671d8a8c3.png" width="600"><br>
1. Change deployment setting  
Change `Root path` to `/work/islay`  
<img src="https://user-images.githubusercontent.com/4266569/135780152-90ebfa0f-5ae7-4f2a-bd1a-ac90dd551f3c.png" width="600"><br>
1. Setup CMake. 
    1. Add a profile by pressing `+`.
    1. Change `Build type:` to your desired type
    1. Change `Toolchain:` to `Remote Host`
    1. Pass OpenCV's path to CMake
        ```CMake
        -DOpenCV_DIR=/opt/opencv-4.5.1/build
        ```
    <img src="https://user-images.githubusercontent.com/4266569/135723842-9ddd6347-bb0e-4ec5-9d33-b64b4b0eaf11.png" width="600"><br>
1. Pass environment variable. Go to [Run]->[Edit Configurations] and set environment variables `DISPLAY` as follows if `$DISPLAY` is `:0`.
    ```CMake
    DISPLAY=:0
    ```
    <img src="https://user-images.githubusercontent.com/4266569/135724560-df5e925e-d4fe-4bd4-ad01-2980c4302913.png" width="600"><br>
1. [TODO] Debugger setting
### 4. Run islay
1. Click [File]->[Reload CMake Project]
2. Click [Run]->[Run 'islay']
3. Play with islay! First step is to move widgets and find `Command Sample` and see what happens on click.
### 5. Configure OpenCV (Optional)
1. Open `islay/docker-env/opencv_build.sh`
1. Configure installation command
    - OpenCV version is specified at `OPENCV_VERSION`
1. Re-execute from Step 1 (Setup build environment on Docker).
