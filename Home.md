# Background
This project was born of out my desire to port the geometry systems from my [processing sketches](https://github.com/AldousP/processing-sketches) repository to web canvas, (while using no dependencies), and eliminate a dependency on desktop Java. It grew to include a collection of general purpose helper methods for HTML5 canvas, math and a framework for rendering user-defined "programs" which behave here as analogues to sketches in Processing. 

## [SM](https://github.com/AldousP/canvas-sketches/wiki/SM)
SM or Sketch Manager, is a global object which mounts to an HTML5 canvas, loads and manages, handles logging, and listens for input. SM is invoked like this:

```javascript
sm.loadProgram(new aSpiffyProgram());
```

## Programs
Programs are user-defined objects whose various methods are called during SM's render lifecycle. 




