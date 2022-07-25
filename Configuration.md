The configuration file has several sections, listed below. The simulation technically doesn't care what order the file is in, and you can jumble it all up however you want. However, I **strongly** recommend that you put MCS_HOUR_EST first, or any preceeding times that you define will be based on the default value, not your chosen value. All configuration options have defaults, so if you forget to define something, you shouldn't run into trouble.

At the moment, error handling is not great (read: nonexistent). If your simulation throws a segfault, it's almost certainly an error in the configuration, and you should check that you've not used the wrong kind of data when specifying a tag.

Booleans are 0 for false, 1 for true.

## Global configuration
These options define parameters that affect the entire simulation, rather than individual cells. They need to be prefixed with ``` SIM_PARAM ```, taking the form ``` PREFIX,TAG,DATA ```, eg. ``` SIM_PARAM,MCS_HOUR_EST,500 ```.

#### ``` MCS_HOUR_EST (uint, 500) ```

The number of MCS representing one hour. Set this at the top of the file, or suffer unforseen consequences.

#### ``` MAX_HOURS (uint, 168) ```

Terminate the simulation after this many hours have elapsed.

#### ``` PIXEL_SCALE (uint, 4) ```

Defines the scaling of the output window. The default of 4 means that an individual subcell is drawn as a 4x4 square on the output window. This does not affect the output image, which is always 1-1 subcells to pixels.

#### ``` DELAY (uint, 0) ```

Obsolete, but still available. Delays the simulation by this many ms after each MCS. This used to be good for making videos of small simulations that ran too fast to be useful, but on most desktop hardware you shouldn't need this for any moderately-sized simulation.

#### ``` FPS (uint, 60) ```

Render window target FPS.

#### ``` OMEGA (double, 1.0) ```

Volume constraint strength multiplier.

#### ``` LAMBDA (double, 5.0) ```

Adhesion constraint strength multiplier.

#### ``` SIGMA (double, 0.0) ```

Surface constraint strength multiplier.

#### ``` BOLTZ_TEMP (uint, 10.0) ```

Boltzmann temperature of the simulation. Affects the probability of accepting an energetically unfavourable copy attempt. The higher this number, the more likely it is that an unfavourable transition can occur. This number should not be set to a realistic temperature value, or the simulation will become unstable. Experiment with this number to find a happy medium in which structures are stable, but mechanisms like differential adhesive cell sorting occur on an acceptable timescale.

#### ``` AUTO_QUIT (bool, false) ```

Close the program automatically when the simulation completes. You probably want this turned on if you're automating some data production.

#### ``` IMAGE (string, "default") ```

The name of the image file that should set up the initial condition of the simulation. Don't include the suffix ".pgm".

## Cell Type Definition

Cell type definitions start with a line of the form ``` CELL_TYPE,ID ```. All following lines are assumed to refer to the cell definition, until ``` END_TYPE ``` is reached.

#### ``` J ([double], no default)```

The row of the adhesion matrix associated with this cell. Each element of the matrix is separated by a colon. See the default config file for an example definition.

#### ``` DO_DIVIDE (bool, false) ```

Does this cell type divide? If false, ignore all division checks for cells of this type.

#### ``` IS_STATIC (bool, false) ```

Is this cell type static? If true, the cell behaves like a solid boundary, and any copy attemtps involving subcells of this type are aborted.

#### ``` IGNORE_VOLUME (bool, false) ```

If true, the target volume of this cell is not considered when calculating the Hamiltonian. For example, typically you would not want the volume of the medium to affect the simulation.

#### ``` IGNORE_SURFACE (bool, false) ```

If true, the target surface of this cell is not considered when calculating the Hamiltonian.

#### ``` DIV_MEAN (double, 0.0) ```

The mean time between divisions for cells of this type

#### ``` DIV_SD (double, 0.0) ```

The standard deviation for division times of this cell type.

#### ``` DIV_TYPE (uint, 0) ```

The division regime for this cell type, as follows:
* 0: Random axis division
* 1: Short axis division
* 2: Short axis cleavage

#### ``` DIV_MIN_VOL (uint, 0)```

Cells of this type must have at least this many subcells, or they will fail their next division attmept.

#### ``` DIV_MIN_RATIO (double, 0.0)```

The ratio between the long and short axis must be at least this large, or cells will fail their next division attempt.

#### ``` COLOUR (uint, 0)```

The ID of the colour generator that cells of this type should use.

#### ``` COUNTABLE (bool, true) ```

Should we count cells of this type in the total cell count when outputting data? If false, cells are ignored when doing a generic sum, but can still be counted if specifically requested.

## Colour scheme definition
Colour schemes start with ```COLOUR_SCHEME,ID``` and end with ```END_COLOUR```. Provide minimum and maximum values for the RGB values like so:
```
R,[MIN_R],[MAX_R]
G,[MIN_G],[MAX_G]
B,[MIN_B],[MAX_B]
```
## Cell Template Specification
In order for the software to understand your initial conditions, and also if you need to create any specific cells after the simulation starts, you must define some templates that can be loaded on demand. It is critical that you define which supercells correspond to the medium and border of the simulation. A template begins with ```TEMPLATE,ID``` and ends with ```END_TEMPLATE```.

#### ```TYPE (int, 0)```
Type of cell to create
#### ```VOLUME (int,0)```
Volume of cell to create
#### ```SPECIAL (int,0)```
Set to 1 for border, 2 for medium

## Cell Colour Mapping
Map the colours in your PGM file to specific templates as follows:
```MAP_TEMPLATE,[COLOUR],[TEMPLATE_ID]```

## Cell Transform Events

#### ```TIME_MEAN (double, 0)```
Mean time for transform event firing, in hours.

#### ```TIME_SD (double, 0)```
Standard deviation of transform event, in hours.

#### ```TRANSFORM_FROM (int, 0)```
Type of cell targeted by transform event.

#### ```TRANSFORM_TO (int, 0)```
Type of cell that will be transformed into

#### ```TRANSFORM_TYPE (int, 0)```
Transform event criteria:
* 1: Global: all cells of target type transform
* 2: Neighbour conditional: all cells of target type, with neighbours of type specified in "data", transform
* 3:
* 4:
* 5:
* 6:

#### ```TRANSFORM_DATA ([int])```
Colon seperated data values, as described above.

#### ```WAIT_FOR_OTHER (bool, false)```

#### ```EVENT_TO_WAIT```

#### ```UPDATE_COLOUR```

#### ```UPDATE_DIV```

#### ```DO_REPEAT```

#### ```REPORT_FIRE```

#### ```VOLUME_MULT```


## Reporting

#### ```TIME (double, 0)```
Time, in hours, between report criteria tests.

#### ```TYPE (int, 0)```
Report criteria type:
* 0: Unconditional, adds the report text to the log enrty at the specified time.
* 1: Count all living cells with the "countable" field set true.
* 2: Check if a cell of type data[0] is touching type data[1]
* 3: Count all living cells of type data[0]
* 4: Check if any supercells of type data[0] are not touching a cell of type data[1]
* 5: Count cells of type data[0] touching cells of type data[1]

#### ```REPEAT (bool, false)```
Should this report fire again after triggering? If yes, the report will fire at the specified interval until the end of the simulation.

#### ```DATA ([double],0)```
Colon seperated values, definining data required by reports as defined above.

#### ```TEXT (String)```
Text printed when this event fires.

## Cell Death Event Definition
Cell type definitions start with a line of the form ``` DEATH_DEFINE,ID ```. All following lines are assumed to refer to the cell definition, until ``` END_DEATH ``` is reached.

#### ``` TIME (double, 0) ```
How often to check this death criteria, in hours

#### ``` TYPE (uint, 0) ```
The death regime for this cell type, as follows:
* 0: Random probabilistic death. Data structure: {probability}
* 1: Neighbour weighted death. Data structure: {repressor type, strength modifier, max probability}
* * The repressor type is the neighbour supercell type that will be counted when considering the likelihood of death. The strength modifier is effectively the number of neighbouring supercells that the strength saturates at, and the max probability is the saturation probability of death each time the event fires.

#### ``` TARGET_TYPE (uint, 0) ```
The cell type affected by this death regime.

#### ``` DATA ([double],0) ```
Colon separated values, data structure described above for each type.