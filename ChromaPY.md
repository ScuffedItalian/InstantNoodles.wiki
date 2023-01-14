# ChromaPY 
![image](https://user-images.githubusercontent.com/110801525/212445051-337a2541-2836-4e47-9026-47181ad96bfc.png)


## What is ChromaPY?
ChroamPY is a python-designed template for chroma use (and some noodle use)

## Prerequisites
* Some python knowledge
* Visual Studio Code
* Cool Gaming Chair
* Chromapper


## Installation
1. To install go and download the py file from [here](https://github.com/ScuffedItalian/InstantNoodles/releases)
2. Drag the downloaded PY file into your maps folder
3. Open it in VSC and go to the steps below.

 
## File Setup
```py
Input = "EasyStandard.dat" #Put your diff files here
Output = "ExpertPlusStandard.dat" #Put your diff files here
```
1. Go to the lines that look like above in the py file
2. Change `Input` value to your vanilla difficulty
3. Change 'Output' value to your noodle difficulty
4. Enjoy!

## ⚠️ Warning ⚠️ 
*  When running this script and open the difficulty in chromapper, the edits may not show up on the first time of entering that difficulty. 

## Chroma Mapping
This script is mainly for chroma features but can also act as a noodle template. 

### LightEvents
This is an example of how you can create a new Lightevent!

```py
_walls.append({
     _time: 10,
     _type: 1,
     _value: 1,
     _floatValue: 1.000
     _customData: {
        _color: [0,1,0,2]
     }
})
```
* `_time`: time of the event [int]
* `_type`: type of light event [int]
* `_value`: controls how the light works (1 = on) [int]
* `_floatValue`: unknown [float]
* `_customData`: custom data field, colors and stuff! [array]


### Environment enhancements 
Here is an example of how to change an environment properties:
```py
_environment.append({
    "_id": "Environment",
    "_lookupMethod": "Contains",
    "_position": [-999,-999,-999]
})
```
* `_id`: the id of the environment object to edit/enhance
* `_lookupMethod`: Lookup method (REGEX, CONTAINS, EXACT)
* `_position`: This is optional, this changes the environment object to -999 on all x,y,z positions.

* CERTAIN IDS CAN BE FOUND [HERE](https://github.com/ScuffedItalian/InstantNoodles/blob/main/chromaIDS.md)

## Noodle Mapping
* ⚠️ THIS SECTION WAS DONE LAZELY AS THIS SCRIPT IS NOT FOR NOODLE REALLY!
* Code blocks wont be explained as much!

### Tracks

* Here is an example of how to assign tracks to notes:
```py 
TrackNote(0, 69, "ExTrack")
```
* `0`: Start Time
* `69`: End Time
* `ExTrack`: Track


* Here is an example of how to assign tracks to walls:
```py
TrackWall(0, 69, "ExTrack2")
```
* It's the same format as notes.

* NOTICE: The syntax is simular to Storm's template. Difference being `push` is `append`





