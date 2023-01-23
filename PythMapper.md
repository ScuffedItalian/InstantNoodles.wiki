# What is PythMapper?
PythMapper (PM) is a mapping utility similar to that of Remapper, HeckLIB, and JSMapper
# What special features does PythMapper have?
1. Snippets (Explained Later)
2. Settings.JSON file
3. Easy-To-Learn syntax
4. Convert a blender model to a geometry 
5. Cool custom lasers
# What are snippets?
Snippets are like shortcuts, if you type a certain sentence, letter, character, then it will autocomplete.
## List of available snippets
1. `Make a new wall` -> Creates a new wall statement
2. `Make a new note` -> Creates a new note statement
3. `Make a new event` -> Creates a new event statement
## Setup
Install from [here](https://github.com/ScuffedItalian/InstantNoodles/releases/tag/RepoV3)

Here is how to setup:


https://user-images.githubusercontent.com/110801525/213983591-8066389a-1604-4ca4-b3de-c1960ea0acea.mp4


## How to use Snippets

https://user-images.githubusercontent.com/110801525/213958693-77d29255-d6bf-47d0-8f68-448aa826d2c3.mp4

# Creating new objects (Notes, Walls, Events)
## New Note Creation
1. Type `Make a new note` 
2. Press tab -> it should look like this 
![image](https://user-images.githubusercontent.com/110801525/213958967-86d41c9b-7418-4f5e-a7f0-6edc1ac05d6d.png)
3. After you press tab you should see this:
```python
notes.append({
    '_time': 0,
    '_lineIndex': 0, #x position of note
    '_lineLayer': 0,
    '_type': 0,
    '_cutDirection': 0,
    '_customData': {
        '_animation': {

        }
    }
})
```
You may change the values according to what you'd like.

## New Wall Creation
1. Type `Make a new wall`
2. Press Tab
3. It should look like the following:
```python
walls.append({
    '_time': 10,
    '_lineIndex': 1,
    '_type': 0,
    '_duration': 10,
    '_width': 1,
    '_customData': {
        '_animation': {

        }
    }
})
```
Change the values to whatever you'd like

## New Event Creation
* An event is a basic lighting events

1. Type `Make a new even`
2. Press Tab
3. You should see something like this appear:
```python
events.append({
    '_time': 0,
    '_type': 0,
    '_value': 0,
    '_floatValue': 1.00,
    '_customData': {
         
    }
})
```
You may change any value to your liking!

# Vanilla Object Creation
If you don't feel like using the snippets, then you can create new objects in a more manual way

## Notes
* this is the base append statement, change any statement! 
```python
notes.append({
    '_time': 0,
    '_lineIndex': 0,
    '_lineLayer': 0,
    '_type': 0,
    '_cutDirection': 0,
    '_customData': {
        '_animation': {

        }
    }
})
```

## Walls
* this is the base append statement, change any statement! 
```python
walls.append({
    '_time': 10,
    '_lineIndex': 1,
    '_type': 0,
    '_duration': 10,
    '_width': 1,
    '_customData': {
        '_animation': {

        }
    }
})
```

## Events
* this is the base append statement, change any statement! 
```python
events.append({
    '_time': 0,
    '_type': 0,
    '_value': 0,
    '_floatValue': 1.00,
    '_customData': {
         
    }
})
```
# Environment Enhancements
## Snippet
An environment enhancement is basically changing the environment properties:
1. Type `add new`
2 Intelisense should show `Add new environment enhancement`
3. Click tab
4. You should see this:
```python
environment.append(
    {
        '_id': 'Environment',
        '_lookupMethod': 'Contains',
        '_track': 'Example',
        '_position': [-999,0,0]
    }
)
``` 
* NOTICE -> `_track` and `_position` are examples, they're not required
## Manual
```python
environment.append(
    {
        '_id': 'Environment',
        '_lookupMethod': 'Contains',
        '_track': 'Example',
        '_position': [-999,0,0]
    }
)
```
* NOTICE -> `_track` and `_position` are examples, they're not required

# Model
* KEEP IN MIND THEY ALL FOLLOW THE SAME FORMAT WHEN CALLING 
## Model To Geometry
* You can use ReMapper models with this.
```python
ModelToGeometry(FILENAMEHERE, TRACKNAME)
```
# Utils
## Requirements
### Add a requirement
`initRequirment(Chroma)`, `initRequirment(Cinema)` or `initRequirment(Noodle Extensions)`
### Remove a requirement
* This Removes ALL requirements.  
`deinitRequirment(Chroma)`
## Suggestions
### Add a suggestion
`initSuggestion(Chroma`, `initSuggestion(Cinema)`
### Remove Suggestion
* REMOVES ALL SUGGESTIONS 
`deinitSuggestion(Chroma)`
# Useful links
* [Noodle Extensions Discord Server](https://discord.gg/ZEYByU5GJU)
* [Heck Wiki](https://github.com/Aeroluna/Heck/wiki)

# Planned Updated
1. Settings JSON file
2. File Compressor
3. More QOL features
4. Animation Presets
