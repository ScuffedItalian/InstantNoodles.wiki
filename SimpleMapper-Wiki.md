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