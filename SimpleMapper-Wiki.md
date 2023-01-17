# SimpleMapper

## What is SimpleMapper (SM)? 
SimpleMapper is a template that is designed around ease of use. Directed towards new people!

## Installation
1. Go to the [releases](https://github.com/ScuffedItalian/InstantNoodles/releases) page
2. Install SM.js
3. Drag it to your map's folder
4. Open it in VSC
5. Voila!

## Setup
1. When opened in VSC
2. Change `Input` to your vanilla difficulty
3. Change `Output` to your noodle difficulty
4. Change `leftColor` to your maps left note color Example: `[1,0,0]` <--- RED
5. Change `rightColor` to your maps right note color Example: `[0,1,0]` <--- GREEN
6. Go down to the Write Your Code Below, below that line is where you will write all your code

## New Object Creation

### New Notes
This is how you create a new note:
```js
new NewBloq(0, 3, 2, 0, 8, { _color: [0,0,1] })
```
* `0` time of the note
* `3` lineIndex of the note
* `2` lineLayer of the note
* `0` type of note (RED = 0, BLUE = 1, BOMB = 3)
* `8` Cut direction (8 = DOT)
* `_color` that is an example of the customdata, you can have any customData

### New Wall
```js
new NewWall(0, 0, 5, 0, 10, { _color: [1,1,1] })
```
* `0` time of the wall
* `0` index of wall
* `5` width of wall
* `0` type of wall
* `10` duration of wall
* `_color` customData of wall

## Tracks

You can use tracks to do cool stuff with objects!

### Note Tracks
Example of how to give notes tracks
```js
BloqTrack("TrackNameHere", 0, 50)
```
I'll try to explain in much detail
* `TrackNameHere` This is the name of the track all notes between beat 0 and 50
* `0` Beginning beat all notes that will get the track
* `50` End beat that all notes will get the track

### Wall Track
Example of how to give walls a track
```js
WallTrack("TrackNameHere", 0, 50)
```
I'll try to explain in much detail as well
* `TrackNameHere` This is the name of the track all walls between beat 0 and 50
* `0` Beginning beat all walls that will get the track
* `50` End beat that all walls will get the track

### Note Type Track
```js
BloqTypeTrack("TrackNameHere", 0, 50, 0)
```
I'll try to explain in much detail again again
* `TrackNameHere` This is the name of the track all notes between beat 0 and 50
* `0` Beginning beat all notes that will get the track
* `50` End beat that all notes will get the track
* `0` Type of note to give the track to

### BloqLaneTrack
```js
BloqLaneTrack("Lane0TrackHere","Lane1TrackHere","Lane2TrackHere","Lane3TrackHere", 0, 50)
```
I'll try to explain in much detail again again again
* `Lane0TrackHere` This is the name of the track all notes in lineIndex 0 will get
* `Lane1TrackHere` This is the name of the track all notes in lineIndex 1 will get
* `Lane2TrackHere` This is the name of the track all notes in lineIndex 2 will get
* `Lane3TrackHere` This is the name of the track all notes in lineIndex 3 will get
* `0` Beginning beat all notes that will get the track
* `50` End beat that all notes will get the track

## Extra Information

If you need support, contact me here --> ScuffedItalian#5158

