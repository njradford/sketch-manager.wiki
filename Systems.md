A system is a collection of lifecycle hooks, actions and event listeners, all in place to assist with a sense-making way to modify entities.

Systems are added to a program's system-processor through a series of ```addSystem``` calls

```javascript
 this.systemProcessor.addSystem(new BackgroundSystem());
 this.systemProcessor.addSystem(new MovementSystem());
 this.systemProcessor.addSystem(new PathSystem());
 this.systemProcessor.addSystem(new SequenceSystem());
 this.systemProcessor.addSystem(new CameraSystem());
 this.systemProcessor.addSystem(new RenderingSystem());
```

The order in which systems are added is the same order in which they'll be processed. 

## System Functions

A system is required to have a unique name that cannot collide with any other system names in the program. 

The system may declare basic functionality within the following methods:
```javascript 
this.pre(); 
this.processEntity(entity, state, delta, entities);
this.post();
```

Every system's ```pre``` method is called before each system is provided the entity list for processing. Finally, the system-processor will call the ```post``` method for each system. Systems that lack any of these 3 life-cycle hooks are ignored at their respective points of execution.

## The Background System

Below is the source code for the sm provided background system. It watches for a bgColor field on the background state object (contained in the program state's systemStates component) and renders it with a screen clear. It's generally a good idea to load clearing systems, or anything related to drawing a background, first, so that the contents of the entity rendering methods won't be covered by the background rendering. 

```javascript
'use strict';

function BackgroundSystem(ID) {
  this.ID = ID;
  this.name = 'background';  // Application-wide unique name.

  this.pre = function (state) {
    sm.gfx.clear(state.bgColor);
    if (sm.conf.debug.active) {
      sm.gfx.setStrokeColor(Color.white);
      sm.gfx.drawLine(-sm.gfx.width, 0, sm.gfx.width, 0);
      sm.gfx.drawLine(0, -sm.gfx.height, 0, sm.gfx.height);
    }
  };
}
```