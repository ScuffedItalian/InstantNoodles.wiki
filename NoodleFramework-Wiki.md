# NoodleFramework

## What is NoodleFramework? (NFW)
* NFW is a JavaScript framework, similar to [Storms template](https://github.com/NoodleExtensionsCommunity/How-to-Noodle/blob/main/template.js), [Jevks template](https://github.com/NoodleExtensionsCommunity/How-to-Noodle/blob/main/jevk%20template.js), [HeckLIB](https://github.com/Heck-Library/HeckLib), and [Remapper](https://github.com/Swifter1243/ReMapper)

## Links
[Noodle Sever](https://discord.gg/ZEYByU5GJU)

## Setup
1. Install the file via the [releases](https://github.com/ScuffedItalian/InstantNoodles/releases)
2. Put it in your map's folder
3. Unzip the folder
4. Open the maps' folder in VSC via `File > Open folder`
5. Go to Index.js
6. Replace `INPUT` with your vanilla difficulty
7. Replace `OUTPUT` with your noodle difficulty
8. Set FORMAT to false or true (if true, the .dat file will be formated)
9. You're done! 

## Creating new objects

SYNTAX: 
```js
new OBJ(Args)
```

### Walls
```js
new Wall(Time, Duration, CustomData)
```
* `Time` time for the wall to be at
* `Duration` duration of the wall
* `CustomData` customData for the wall

Example: 
```js
new Wall(0, 69, {
   _color: [0,0,1,2]
})
```

### Notes
```js
new Note(Time, Index, Layer, Type, Direction, Data)
```
* `Time` time for the wall to be at
* `Index` lineIndex of the note
* `Layer` lineLayer of the note
* `type` note type
* `direction` note cut direction
* `data` customdata of the note

Example: 
```js
new Note(0, 1, 1, 0, 8,  {
   _fake: true
})
```

### Bomb
```js
new Bomb(Time, Index, Layer, Data)
```
* `Time` time for the wall to be at
* `Index` lineIndex of the note
* `Layer` lineLayer of the note
* `data` customdata of the note

Example: 
```js
new Bomb(0, 1, 1, {
   _fake: true
})
```
## Chroma

* This framework has Chroma features! 

### Environment enhancements 
* Environment enhancements does not have a separate class for now! 
```js
_environment.push({
   "_id": "Environment",
   "_lookupMethod": "Contains",
   "_position": [-999,-999,-999]

})
```

### LightMapper
* Cool lights, yay!
```js
new LightMapper(Time, Type, Value, Data)
```
* `Time` time of the event
* `Type` type of event
* `Value` value of the event
* `Data` customData for light events
Example:
```js
new LightMapper(0, 1, 1, {
   _color: [0,1,1]
})
```
## Functions

### NoteTracks

```js
NoteTrack(time1, time2, track)
```
* `time1` beginning note time
* `time2` ending note time 
* `track` track name
Example:
```js
NoteTrack(1,69,"ExTrack")
```
This will give all notes between beats 1 and 69 the track "ExTrack"

### WallTrack

```js
WallTrack(time1, time2, track)
```
* `time1` beginning wall time
* `time2` ending wall time 
* `track` track name
Example:
```js
WallTrack(1,69,"ExTrack")
```
This will give all walls between beats 1 and 69 the track "ExTrack"

### Circle Notes
* This function will spawn notes in a circle
```js
NoteCircles(Radius, Amount, zPos, time)
```
Example:
```js
NoteCircles(4, 20, 20, 5)
```
* `Radius` Circle radius math stuff 
* `Amount` Amount of notes
* `zPos` Z position of the circle
* `Time` Time of the notes in a circle to appear

### Circle Walls
* This function will spawn walls in a circle
```js
WallCircles(Radius, Amount, zPos, time)
```
Example:
```js
WallCircles(4, 20, 20, 5)
```
* `Radius` Circle radius math stuff 
* `Amount` Amount of walls
* `zPos` Z position of the circle
* `Time` Time of the walls in a circle to appear

### Custom Functions
1. Go to funcs.js
2. Copy and paste the Example custom function
3. modify it to your liking 
4. Go down to the export statement
5. Add the name of the function into it.
6. voila! 

## AnimateTracks/AssignParentTrack/ModularTrack/Etc

### AnimateTrack Class
* Use `TrackAnimation` to animate a track like this:
```js
new TrackAnimation(5, {
    _track: "TrackExamp"
    _duration: 10
    _dissolve: [[1, 0], [0,1]]
})
```
### ModularTrack Class
* This class allows you to do any of the AnimateTracks like this:
```js
new ModularAnimateClass(5, "AnimateTrack", {
    _track: "TestTrack"
    _duration: 5
    _dissolve: [[1, 0], [0,1]]
})
```
The example above makes a AnimateTrack animation type

### PathAnimation
* This class allows you to do AssignPathAnimation animation type
```js
new PathAnimation(5, {
    _track: "TrackName"
    _duration: 50
    _dissolve: [[0, 0],[1,1]]

})
```
### TrackParent
```js
new TrackParent(0, ["Childtrack1", "Childtrack2"], "parentTrack")
```
* Keep in mind, the children tracks is an array, so around the tracks in an array like this `[]`
### PlayerTrack
```js
new PlayerOnTrack(0, "playerTrack")
```
### FogOnTrack
```js
new FogOnTrack(0, "TrackName")
```

### Geometry scene
* This is more advanced!

```js
new GeometryScene("path.rmmodel", "MaterialTrackName", "Standard")
```
* KEEP IN MIND THIS USESE RMMODELS

## ⚠️ IMPORTANT ⚠️ 
* Tracks can only be assigned to objects that have been placed in the map editor
* If you'd like to ask for help as me on discord `ScuffedItalian#5158`

