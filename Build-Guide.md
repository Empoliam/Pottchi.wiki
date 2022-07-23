# Unix systems

### Installing dependencies

Both SFML and CMake are typically available in your distribuitions package manager. If they aren't, you probably know enough to not need this guide. For example, on Ubuntu:

```apt-get install cmake libsfml-dev```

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