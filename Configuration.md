The configuration file has several sections, listed below. The simulation technically doesn't care what order the file is in, and you can jumble it all up however you want. However, I **strongly** recommend that you put MCS_HOUR_EST first, or any preceeding times that you define will be based on the default value, not your chosen value. All configuration options have defaults, so if you forget to define something, you shouldn't run into trouble.

At the moment, error handling is not great (read: nonexistent). If your simulation throws a segfault, it's almost certainly an error in the configuration, and you should check that you've not used the wrong kind of data when specifying a tag.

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