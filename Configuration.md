The configuration file has several sections, listed below. The simulation technically doesn't care what order the file is in, and you can jumble it all up however you want. However, I **strongly** recommend that you put MCS_HOUR_EST first, or any preceeding times that you define will be based on the default value, not your chosen value. All configuration options have defaults, so if you forget to define something, you shouldn't run into trouble.

At the moment, error handling is not great (read: nonexistent). If your simulation throws a segfault, it's almost certainly an error in the configuration, and you should check that you've not used the wrong kind of data when specifying a tag.

```
MCS_HOUR_EST
MAX_HOURS
PIXEL_SCALE
DELAY
FPS
OMEGA
LAMBDA
SIGMA
BOLTZ_TEMP
AUTO_QUIT
IMAGE
```