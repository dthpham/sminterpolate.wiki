##Example Usage

For a full list of options run `butterflow -h`.

####Increase a video's frame rate to `120fps`:

```
butterflow --playback-rate 120 [video]
```

####Slow-mo a clip with a target frame rate of `400fps`:

```
butterflow -r 59.94 -s full,fps=400 [video]
```

####Slow-mo a clip to `0.25x` quarter speed:

```
butterflow -r 59.94 -s full,factor=0.25 [video]
```

####Slow-mo a clip to be `30s` long:

```
butterflow -r 24 -s full,duration=30 [video]
```

####Slow-mo a `1s` region:

```
butterflow -s "a=0:00:05.0,b=0:00:06.0,factor=0.5" [video]
```

####Slow-mo multiple regions:

```
butterflow -s "a=4.3,b=5,factor=0.25;a=6,b=8.5,duration=20" [video]
```

##Filters

####Video Scale:

To scale the output video to `75%` of its original size:

```
butterflow -r 120 -vs 0.75 [video]
```

####Trim regions:

`-t, --trim-regions` will trim subregions that are not explicitly specified.
Given a `5s` video, the following command will only render the segment from
`[2s, 4s]` and discard the `1s` portions leading up to and following the region
from the output video.

```
butterflow -t -s "a=2,b=4,factor=0.5" [video]
```

####Decimate:

Videos may have some judder if your source has duplicate frames. You can usually
verify this by stepping frame-by-frame through your source. To compensate
for this, use the `--decimate` option:

```
butterflow -r 120 --decimate [video]
```

##Quality

Butterflow uses the Farneback algorithm to compute dense optical flows for frame
interpolation. You can pass in different values to the function to
fine-tune the quality (robustness of image) of the resulting videos. Run
`butterflow -h` for a list of advanced options and their default values.