# What is `HeckSkript`?
heck skript is just another noodle tool developed by ScuffedItalian (ME!)
### Why should I use this?
Don't. Unless you have no experience with TypeScript.

## How to install
1. Download the zip from the releases section.
2. Drag it and unzip in your maps folder.
3. Open VSC and go to your maps folder via `File > Open Folder`
4. Open script.js, this is your main editing script.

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


