# Unix systems

This guide assumes that the user doesn't really know anything about building software and libraries. If you do know how, you can install CMake, SDL2, and SDL2_image however you like, and skip to the final step.

### Installing CMake
Create a temporary folder to download files to.
Inside the folder, open the command line
run the following command:
```
git clone https://github.com/Kitware/CMake
```
Navigate to the folder that just appeared, and run the following sequence of commands:
```
./bootstrap
make
sudo make install
```
### Installing SDL2
Go back to the temporary folder from the first step. On the command line, run the following commands:
```
git clone https://github.com/libsdl-org/SDL
cd SDL
mkdir build
cd build
../configure
make
sudo make install
```
### Installing SDL2_image
Go back to the temporary folder from the first step. On the command line, run the following commands:
```
git clone https://github.com/libsdl-org/SDL_image
cd SDL_image
mkdir build
cd build
../configure
make
sudo make install
```
The directory created when you clone the repo might not be called SDL_image, so be sure to check that you get the right name in this step.
### Installing Pottchi
Decide which directory you want to install to, and navigate there. In the command line, run the following:
```
git clone https://github.com/Empoliam/Pottchi
cd Pottchi
mkdir build
cd build
cmake ../
make
```
### Troubleshooting
If you're on a mac, sorry, and good luck. If you solve the issue, please notify me, and it will help me improve the user experience.