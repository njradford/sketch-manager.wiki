# Background
This project was born of out my desire to port the geometry systems from my [processing sketches](https://github.com/AldousP/processing-sketches) repository to web canvas, (while using no dependencies), and eliminate a dependency on desktop Java. It grew to include a collection of general purpose helper methods for HTML5 canvas, math and a framework for rendering user-defined "programs" which behave here as analogues to sketches in Processing. 

## SM
SM or Sketch Manager, is a global object which mounts to an HTML5 canvas, loads and manages, handles logging, and listens for input. SM is invoked like this:

```javascript
sm.loadProgram(new aSpiffyProgram());
```

## Programs

```javascript
var aSpiffyProgram = function () {
  this.state = {
    meta : {
      name : 'A Spiffy Program',
      date : '01.01.2021',
      description : 'This field can be accessed via sm.programDescription() to display in the DOM',
    },
    systemStates : {
      background : {
        bgColor: '#625b64' // Systems look to these blocks for their initial states.
      }
    }
  };

  this.setup = function () {
    this.systemProcessor.addSystem(new BackgroundSystem());
  };

  this.update = function (delta) {
    this.systemProcessor.processEntities(this.state, delta);
    sm.gfx.setFillColor(Color.white);
    sm.gfx.setTextConf({
      color: Color.white,
      size: 12,
      font: 'Arial',
      style : 'normal',
      align: 'center'
    });
    sm.gfx.text('Hello There!', 0, 0);
  }
};
```


