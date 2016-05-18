

# The simplest gesture tracker

To track and interpret mouse / drag strokes to 4 directions.

**Android**: [TRY IT](http://www.luisjavierlopezarredondo.com/gesture_tracker/demo/)

![](http://www.luisjavierlopezarredondo.com/gesture_tracker/demo/img/background.png)

# How to integrate...

1. Create your code, options:
1.1. From empty, create a behaviour that inherits from `GTParser`.
1.2. Modify the code of the class `GTDemoInterpreter`.
2. Implements the method: `protected abstract void Do (GTGestureTracker tracker, int index, bool ended);`
3. Add your behaviour to an object in your project.
4. Add to the project hierarchy the prefab: **Plugins/GTGetureTracker/assets/prefabs/Gesture**
5. Drag the object 'Gesture/Canvas/gestureTracker" to the attribute 'Tracker' of your behaviour.

You can customize the elements in its hierarchy.

**Toggle stroke drawing**: add / remove the component in the hierarchy `Gesture/Canvas/gestureTracker -> Line Drawer`

# API

This is the method you need to override to manage the gesture tracker events. It is invoked each time the tracker identifies a new direction.

`protected abstract void Do (GTGestureTracker tracker, int index, bool ended);`
* tracker: the tracker object.
* index: the index of the list `Patterns` that matches with the input, -1 if no matching.
* ended: true, if the drawing finished, false in other case.

# Releases

2016-04-23: 1.0.0:
* First release.