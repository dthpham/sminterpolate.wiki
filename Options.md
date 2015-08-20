#Display

##Add information

Use `-a, --add-info` to embed debugging info into the output video.

```
butterflow -a [video]
```

##Text type

Use `-tt, --text-type {light,dark,stroke}` to change the coloring or to use a stroked version of the information overlay text.

```
butterflow -tt stroke [video]
```

#Filters

##Video Scale

Use `-vs, --video-scale [scale]` To scale the output video to a percentage of its original size. Here the input video will be scaled down 75%:

```
butterflow -vs 0.75 [video]
```

##Trim regions

`-t, --trim-regions` will trim subregions that are not explicitly specified. Given a 5s video, the following command will only render the segment from [2s, 4s] and discard the 1s portions leading up to and following the region from the output video.

```
butterflow -t -s a=2,b=4,spd=0.5 [video]
```

##Lossless

Use the `-l, --lossless` option to use lossless encoding settings. This necessitates ample disk space to be available if you are working on large files.

```
butterflow -l [video]
```

##Decimate

Output videos may have some judder if your source has duplicate frames. You can usually verify this by stepping frame-by-frame through your source. To compensate for this, use the `--decimate` option:

```
butterflow --decimate [video]
```

##Grayscale

Use the `--grayscale` option on grayscaled videos to enhance the coloring of the output video:

```
butterflow --grayscale [video]
```

#Quality

Butterflow uses the Farneback algorithm to compute dense optical flows for frame interpolation. You can pass in different values to the function to fine-tune the quality (robustness of image) of the resulting videos. Run `butterflow -h` for a list of advanced options and their default values.