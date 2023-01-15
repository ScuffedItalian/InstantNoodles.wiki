# Don't use this, NFW replaced this. This is redundant and broken af.
# What is `HeckSkript`?
heck skript is just another noodle tool developed by ScuffedItalian (ME!)
### Why should I use this?
Don't. Unless you have no experience with TypeScript.
## Useful links 
* [BSMG Wiki](https://bsmg.wiki/mapping/map-format.html#obstacles-3)
* [Heck Wiki](https://github.com/Aeroluna/Heck/wiki)

## How to install
1. Download the zip from the releases section.
2. Drag it and unzip in your maps folder.
3. Open VSC and go to your maps folder via `File > Open Folder`
4. Open script.js, this is your main editing script.
5. Open index.js
6. Change input to your non noodle difficulty
7. Change Output to your noodle difficulty! IF YOU DONT YOU'LL GET BIG LARGE ERROR!!!!!!

## Basic Object Creation

### Notes
This is how you can create new notes, there will be comments to explain each line
```js
     new Note()
        .time(5) //Time of the note.
        .lineIndex(3) //X Position.
        .lineLayer(4) //Y Position.
        .type(0) //Type (0 = red, 1 = blue) (3 does make it bombs, but there is a bombs class, so I would not recommend doing that).
        .direction(2) //Direction of the note's arrow.
        .push(); //Pushes the note (REQUIRED)
```
* CustomData works on notes, check [here](https://github.com/Aeroluna/Heck/wiki/Objects#all-objects) for all possible stuff (use . and the name for customdata, example: .track("TrackExample")

### Walls
* NOTE --> Walls class does not have customData like notes, other than color and track! (.color & .track)
This is an example of how to create a wall using this script:
```js
     new Wall()
        .time(56) //Time of the wall 
        .lineIndex(2) //x position (determines width from player view)
        .type(0) //Type, 1 crouch, 0 normal (i think)
        .duration(36) //How long the wall lasts for (Determines how long it is pretty much)
        .width(2) //Determines width of the wall!
        .color([1,0,0]) //OPTIONAL -> changes the walls color, this value makes it red (SCALES 1-0 NOT 0-255)
        .track("WALLLLEXAMPLLEEE") //OPTIONAL -> Assign track of the wall
        .push(); //REQUIRED!!!
```

### Bombs
* NOTE --> Bombs class has customData like notes class!
This is an example of how to make a bomb
```js
     new Bomb()
        .time(5) //Time of the bomb
        .lineIndex(3) //X Position.
        .lineLayer(4) //Y Position.
        .type(0) //This exists for a bomb for some reason?
        .direction(2) //This exists for bombs for some reason???
        .push(); //Pushes the bomb (REQUIRED)
```

## TrackAnimation/PathAnimation/PlayerAnimation

### AnimateTrack
AnimateTrack can be used to manipulate multiple objects on a track, here is how to use them
```js
new TrackAnimation()
   .time(34) //Time the animation will start at?
   .track("SickTrack!") //The track to be animated
   .duration(3) //Duration of the animation 
   .dissolve([1, 0], [0, 1]) //EXAMPLE dissolves animation
   .rotation([69,0,0],[0,0,0,1]) //EXAMPLE rotation stuff I think
   .push(); //IMPORTANT
```
* NOTE --> All animatetrack values can be found in the Heck Wiki (AT TOP OF THIS WIKI PAGE!)

### PathAnimation (AssignPathAnimation)
AssignPathAnimation does stuff, I don't know what it does.
Example:
```js
new AssignPathAnimation()
   .time(2) //Time animation will play
   .track("CoolAnim") //Track to be animation
   .duration(20) //Duration of trackAnimation
   .dissolve([1, 0], [0, 1]) //EXAMPLE ANIMATION
   .push(); //IMPORTANT
```

### AssignTrackParent 
* You can assign track parents with this woohoo
Example: 
```js
new AssignTrackParent()
   .time(2) //Time of track assign
   .childTrack(["YES", "NO"]) //Array of tracks `[]`
   .parentTrack("MommyTrack") //Name of parent track
   .push(); //VITAL!!!!
```
### PlayerTrack
* You can assign the player to a track to make funny noodle effect
Example:
```js
new PlayerTrack()
   .time(2) //Time of track assign
   .track("PlayerTrack1") //Track name 
   .push(); //OMG THIS IS VITAL
```

## Environment Stuff
* Environment, YAY

### Environment Editing
this uses a class named ChromaEnv
Example:
```js
new ChromaEnv()
   .id("Environment") //Chroma ID
   .method("Contains") //Lookup Method
   .position([-999,-999,-999]) //OPTIONAL this is an example of all the stuff you can do, heck wiki has it all! (Components when?)
   .push(); //OMGMGMGMGMGM vital pls 
```

### LightMapper
LightMapper is a class that allows to place lights, so rainbow stuff is possible :D I made this for 1 singular map and decided to add it, yay.
Example:
```js
new LightMapper()
   .time(2) //Time of light event
   .type(1) //Type of event 
   .value(2) //I have no idea what this is, look in the BSMG wiki linked in the top of this wiki to find out lol
   .floatValue(1) //HEH? Do the same for above ^ 
   .push(); //VITAL
```

## Functions

### Filter Track
```js
FilterTrack(objectName, time1, time2, TrackName);
```
`objectName` is the name of the object, `notes`, `walls`. Bombs don't work yet but there are ways around this, contact ScuffedItalian for assistance!
`time1` is the beginning of the time you want objects to be assigned to the track
`time2` is the ending.
`trackName` name of the track you want the objects between time1 and time2 to be put on.

### RequireNoodle
You can use this to add noodle as a requirment, all it does is make a new note that is invisible and has 0 value. 
```js
RequireNoodle()
```

### SuggestChroma
You can use this to add chroma as a sugestion 
```js
SuggestChroma()
```



# Utilities
* NONE! IF you want to make your own, contact me!

# Other

## How to run
type `node script.js` in VSC terminal via `Terminal > New Terminal`
* Everything should work, if not dm me on discord!!!

# MORE/CONTACT
* To contact me, msg me on discord
* Any bugs? Report them to me via DM
* Any questions? Dm me on discord! 
* Need help? idk lol keep reading this repo?






