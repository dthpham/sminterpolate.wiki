#Modifying frame rate

#####Increase a video's frame rate to 120fps
```
butterflow -r 120 [video]
```

#####Interpolate 2 frames between every pair of source frames
```
butterflow -s full,btw=2 [video]
```

#Modifying fps, speed, and duration

#####Slowmo a video with a target frame rate of 500fps
```
butterflow -s full,fps=500 [video]
```

#####Slowmo a video to 0.25x speed
```
butterflow -s full,spd=0.25 [video]
```

#####Slowmo a video to be 30s long
```
butterflow -s full,dur=30 [video]
```

#Modifying a region in the video

#####Slowmo a 1s region by 0.5x speed
```
butterflow -s a=5,b=6,spd=0.5 [video]
```

#####Slowmo a 1.5s region to be 3s long
```
butterflow -s a=1.5,b=2,dur=3 [video]
```

#####Slowmo a 2s region to a target frame rate of 500fps
```
butterflow -s a=2,b=4,fps=500 [video]
```


#Multiple subregions

#####With two regions:
```
butterflow -s a=1,b=2,spd=0.5:a=9,b=end,spd=0.5 [video]
```

#####With four regions:
```
butterflow -s \
a=4.2,b=6,spd=0.125:\
a=6,b=6.8,dur=3:\
a=6.8,b=7,dur=0.4:\
a=20,b=end,fps=200 [video]
```
