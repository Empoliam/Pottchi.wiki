The configuration file has several sections, listed below. The simulation technically doesn't care what order the file is in, and you can jumble it all up however you want. However, I **strongly** recommend that you put MCS_HOUR_EST first, or any preceeding times that you define will be based on the default value, not your chosen value. All configuration options have defaults, so if you forget to define something, you shouldn't run into trouble.

At the moment, error handling is not great (read: nonexistent). If your simulation throws a segfault, it's almost certainly an error in the configuration, and you should check that you've not used the wrong kind of data when specifying a tag.

## Global configuration
These options define parameters that affect the entire simulation, rather than individual cells. They need to be prefixed with ``` SIM_PARAM ```, taking the form ``` PREFIX,TAG,DATA ```, eg. ``` SIM_PARAM,MCS_HOUR_EST,500 ```.

#### ``` MCS_HOUR_EST (uint, 500) ```

The number of MCS representing one hour. Set this at the top of the file, or suffer unforseen consequences.

#### ``` MAX_HOURS (uint, 168) ```

Terminate the simulation after this many hours have elapsed.

#### ``` PIXEL_SCALE (uint, 4) ```

#### ``` DELAY (uint, 0) ```

#### ``` FPS (uint, 60) ```

#### ``` OMEGA (double, 1.0) ```

#### ``` LAMBDA (double, 5.0) ```

#### ``` SIGMA (double, 0.0) ```

#### ``` BOLTZ_TEMP (uint, 10.0) ```

#### ``` AUTO_QUIT (bool, false) ```

#### ``` IMAGE (string, "default") ```