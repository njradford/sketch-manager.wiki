## Program Structure
A program is required to have, at minimum, a state property with a meta property defined on it. 
The meta property should describe the program to all interested parties.

The ```systemStates``` field contains the portion of state that the activeProgram will write to. 

For long-term serialization concerns, SM is designed around no entities or components having instance methods. All functionality should be pulled up into system-actions and never write functions or other non-serializable data to the program state.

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

## Provided Fields
Loaded programs contain a systemProcessor, which is used for loading and managing entity-systems, and an entityMapper, which handles instantiating new entities and binding parent entities to children, via systemProcessor.  

For more on these concepts please refer to [the related article](https://github.com/AldousP/canvas-sketches/wiki/Entity-Component-System): 

## The Update Method
The Update method is called continuously by the root sm render loop, here code may render polygons and invoke various other sm APIs directly, while keeping track of entities manually. Here is where you would also update the system processor by calling 
```javascript
this.systemProcessor.processEntities(this.state, delta); 
```

## The onResize Method
When the user's viewport shifts past the user-defined mobile breakpoint on the sm.conf object, sm will fire the onResize method on itself (triggering a 1:1 aspect ratio shift.) and on the active program. When called, whether the device is in mobile view will be passed via the only parameter for the method.

```javascript
this.onResize = function (isMobile) {
  this.resizeRootElementAccordingly();
};
```

