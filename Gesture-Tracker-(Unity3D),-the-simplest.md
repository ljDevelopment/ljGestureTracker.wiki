

# The simplest gesture tracker

To track and interpret mouse / drag strokes to 4 directions.

**Android**: [TRY IT](http://www.luisjavierlopezarredondo.com/gesture_tracker/demo/)

![](http://www.luisjavierlopezarredondo.com/gesture_tracker/demo/img/background.png)

# How to integrate...

1. Add to the project hierarchy the prefab: **Plugins/GTGetureTracker/assets/prefabs/Gesture**
2. Inherit from **GTParser**.
3. Implements the method: `protected abstract void Do (GTGestureTracker tracker, int index, bool ended);`
4. Add your component to an object in your project.

You can customize the elements in its hierarchy.

**Toggle stroke drawing**: add / remove the component in the hierarchy `Gesture/Canvas/gestureTracker -> Line Drawer`

_protected abstract void Do (GTGestureTracker tracker, int index, bool ended);_
* tracker: the tracker object.
* index: the index of the list `Patterns` that matches with the input, -1 if no matching.
* ended: true, if the drawing finished, false in other case.

# Releases

2016-04-23: 1.0.0:
* First release.