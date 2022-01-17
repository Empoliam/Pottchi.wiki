# Running a custom simulation:

Each simulation requires a cfg file describing the behaviour of the system, and a pgm file, which describes the initial layout of the sim. These files should have the same name, and be in the same directory:

Example structure:

./Pottchi.exe<br />
./SDL2.dll<br />
./default.cfg<br />
./default.pgm<br />
./demos/test.cfg<br />
./demos/test.pgm

To run the test demo in the above configuration, simply run `.\Pottchi.exe .\demos\test`, or your OS equivalent.

# Config structure

There is no mandated order to setting up the config, but it's generally sensible to set the simulation parameters first. If not, then you might find that timings are totally wrong, because the "MCS_HOUR_EST" parameter is used to determine things like cell divisions, and if you don't set it first, it will default to something else and cause problems.

# Simualtion parameters

All have the prefix SIM_PARAM

### SIM_PARAM,MAX_MCS,\<int\>
Number of MCS to run before terminating
### SIM_PARAM,PIXEL_SCALE\<int\>
How many pixels wide/tall a subcell should be drawn
### SIM_PARAM,DELAY,\<int\>
Artificial delay for simulation between MCS, in ms
### SIM_PARAM,FPS,\<int\>
Render FPS
### SIM_PARAM,MCS_HOUR_EST,\<int\>
Number of MCS in an "hour" of simulation time
### SIM_PARAM,BOLTZ_TEMP,\<double\>
Boltzmann temperature, determines likelihood of unfavourable energy changes. "Jigglyness parameter" if you like.
### SIM_PARAM,OMEGA,\<double\>
Relative importance of adhesion term
### SIM_PARAM,LAMBDA,\<double\>
Relative importance of volume term
### SIM_PARAM,SIGMA,\<double\>
Relative importance of surface term (super janky, recommend 0)
