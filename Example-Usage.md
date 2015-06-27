##Modifying frame rate

```
# Assume you have a 24fps video, you can increase its frame rate to 120fps
butterflow -r 120 [video]
```

##Modifying fps, speed, and duration

```
# Slowmo a clip with a target frame rate of 500fps
butterflow -s full,fps=500 [video]

# Slowmo a clip to 0.25x speed
butterflow -s full,spd=0.25 [video]

# Slowmo a clip to be 30 seconds long
butterflow -s full,dur=30 [video]
```