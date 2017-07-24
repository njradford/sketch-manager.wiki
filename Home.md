## Background
This project was born of out my desire to port the geometry systems from my [processing sketches](https://github.com/AldousP/processing-sketches) repository to web canvas, (while using no dependencies), and eliminate a dependency on desktop Java. It grew to include a collection of general purpose helper methods for HTML5 canvas, math and a framework for rendering user-defined "programs" which behave here as analogues to sketches in Processing. 

## The [SM](https://github.com/AldousP/canvas-sketches/wiki/SM) Object
SM or Sketch Manager, is a global object which mounts to an HTML5 canvas, loads and manages, handles logging, and listens for input. SM is invoked like this:

```javascript
sm.loadProgram(new aSpiffyProgram());
```

## [Programs](https://github.com/AldousP/canvas-sketches/wiki/Programs)
Programs are user-defined objects whose various methods are called during SM's render lifecycle.

## [The ECS System](https://github.com/AldousP/canvas-sketches/wiki/Entity-Component-System)
This wiki assumes a general understanding of the [ECS Pattern](https://en.wikipedia.org/wiki/Entity%E2%80%93component%E2%80%93system) for the purpose of describing
the various APIS exposed to user-defined programs.




