# Running a custom simulation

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

There is no mandated order to setting up the config, but it's generally sensible to set the simulation parameters first. If not, then you might find that timings are totally wrong, because the "MCS_HOUR_EST" parameter is used to determine things like cell divisions, and if you don't set it first, it will default to something else and cause problems. All booleans are 0 for false, 1 for true.

## Simulation parameters

All have the prefix SIM_PARAM

### `SIM_PARAM,MCS_HOUR_EST,<int>`
Number of MCS in an "hour" of simulation time. You should set this first, or suffer weirdness
### `SIM_PARAM,MAX_HOURS,<double>`
Set simulation runtime
### `SIM_PARAM,PIXEL_SCALE<int>`
How many pixels wide/tall a subcell should be drawn
### `SIM_PARAM,DELAY,<int>`
Artificial delay for simulation between MCS, in ms
### `SIM_PARAM,FPS,<int>`
Render FPS
### `SIM_PARAM,BOLTZ_TEMP,<double>`
Boltzmann temperature, determines likelihood of unfavourable energy changes. "Jigglyness parameter" if you like.
### `SIM_PARAM,OMEGA,<double>`
Relative importance of adhesion term
### `SIM_PARAM,LAMBDA,<double>`
Relative importance of volume term
### `SIM_PARAM,SIGMA,<double>`
Relative importance of surface term (super janky, recommend 0 to disable)

## Cell type definitions
Start a definition with `CELL_TYPE,<ID>`, end with `END_TYPE`. No need to define in order, but ID's should be unique. This will not throw an exception, but you will get undesired, unpredictable behaviour. Cell type 0 is assumed to be a boundary, and will be the border of the simulation. 1 is typically the extracellular medium.
### `J,<double<:>>`
The adhesion matrix row for this cell type. Separate each coefficient with a colon. Entry 0 corresponds to the adhesion with cell type 0, and so on.
### `DO_DIVIDE,<bool>`
Does this cell type divide?
### `IS_STATIC,<bool>`
If true, this cell type will not participate in cell swaps, but will still contribute to hamiltonian terms
### `IGNORE_VOLUME,<bool>`
Ignore this cell type in calculation of the volume term of the hamiltonian
### `IGNORE_SURFACE,<bool>`
Ignore this cell type in calculation of the surface term of the hamiltonian
### `COLOUR,<int>`
Use the designated colour scheme generator for cells of this type
### `DIV_MEAN,<double>`
Mean time between divisions, hours
### `DIV_SD,<double>`
Standard deviation of division times, hours
### `DIV_MIN_VOL,<int>`
Minimum number of subcells required for division to occur
### `DIV_TYPE,<int>`
Type of division to undergo.
* 0 - Mitosis on random axis
* 1 - Short axis mitosis
* 2 - Short axis cleavage

## Colour scheme definition
Begin with `COLOUR_SCHEME,<id>`, end with END_COLOUR. Use a unique id. Max value 255, min value 0. Each RGB value is randomly selected from between the limits when a new colour is generated from a given scheme.
### `R,<int>,<int>`
Red bounds, min and max
### `G,<int>,<int>`
Green bounds, min and max
### `B,<int>,<int>`
Blue bounds, min and max

## Manual supercell definitions
Begin with `SUPERCEL,<id>`, end with `END_SUPER`. These are all of the manually defined supercells that will exist in the simulation. If you want a particular cell to exist at any point, define it here. This guarantees a given ID for that supercell, so it can be referenced, along with specific cell parameters, like an initial target volume.
### `TYPE,<int>`
The type of cell this supercell should be
### `INITIAL_VOLUME,<int>`
Target volume of this supercell
### `INITIAL_LENGTH,<int>`
Target surface of this supercell
### `LOAD_COLOUR,<int>`
Maximum value 255. When loading in the PGM file for this config, the software will look for pixels with this greyscale value to initialize the subcells of this supercell.

##Cell transformation events
These are events in which cells change their type after a desired time or after another event occurs. Start with `EVENT_DEFINE,<ID>`, end with `END_EVENT`.
### `TIME_MEAN,<double>`
Mean number of hours between the event timer starting, and the event occurring
### `TIME_SD,<double>`
Standard deviation of hours between timer start and event trigger
### `TRANSFORM_FROM,<int>`
Cell type to convert into new type
### `TRANSFORM_TO,<int>`
New cell type
### `TRANSFORM_TYPE,<int>`
Transform mechanism
* 0 - All cells of the target type will become the destination type
* 1 - Cells will transform if they are contacting a certain type of cell
* 2 - Cells transform with a given probability
* 3 - A random subcell of the given type transforms to a new cell with the same definition as the specified _supercell_ with a given probability. Requires that the target supercell be defined initially.
### `TRANSFORM_DATA,<int>`
Extra information for transform mechanism
* 0 - No extra data
* 1 - gives the cell that needs to be in contact for a transformation
* 2 - gives the probability of a given cell transforming, in percent
* 3 - No extra data
### `WAIT_FOR_OTHER,<bool>`
Should another event occur before the timer starts? If not, start timer on simulation begin.
### `EVENT_TO_WAIT,<int>`
If wait is true, wait for the desired event to trigger
### `UPDATE_COLOUR,<bool>`
Should a new colour be generated after this cell changes?
### `UPDATE_DIV,<bool>`
Should a new division time be generated for this cell after the change?