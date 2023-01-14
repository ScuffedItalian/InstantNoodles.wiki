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
new Walls(Time, Duration, CustomData)
```
* `Time` time for the wall to be at
* `Duration` duration of the wall
* `CustomData` customData for the wall

Example: 
```js
new Walls(0, 69 {
   _color: [0,0,1,2]
})
```