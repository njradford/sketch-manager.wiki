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

## Manipulating State
It is advised that you avoid manipulating the state of entity components directly within the update method of a system. Instead, try to limit yourself to manipulating state exclusively through the system.actions API. Doing so allows for easier debugging down the line, when you can see at a glance exactly which points in your code have permission to access which components. 

The code below shows how to define and fire actions within a Movement System.
```javascript
'use strict';

function MovementSystem(ID) {
  this.ID = ID;
  this.name = 'movement';

  this.pre = function () {
  
  };

  this.processEntity = function (entity, state, delta, entities) {
    var rotMod = smx.movRot(entity);
    var rotVec = smx.movVec(entity);

    if (rotMod) {
      this.act('rotate', entity.ID, { amt: rotMod });
    }

    if (rotVec && rotVec.len) {
      this.act('move', entity.ID, { amt: sclVec(cpyVec(rotVec), delta) });
    }
  };

  this.post = function () {

  };

  this.actions = {
    /**
     * @payload:
     *   @vector amt: The amount the position of the entity will change by.
     */
    move : {
      components: [ComponentType.position],
      method: function ( components, payload ) {
        var pos = components[ComponentType.position];
        if (pos) {
          addVecVec(pos.position, payload.amt);
        }
      }
    },

    /**
     * @payload:
     *   @float amt: The amount the rotation of the entity will change by in degrees.
     */
    rotate : {
      components: [ComponentType.rotation],
      method: function ( components, payload ) {
        var rot = components[ComponentType.rotation];
        if (rot) {
          rot.rotation += payload.amt;
        }
      }
    }
  };
}
```

## Actions
An Action declared on a ```system.actions``` field, is comprised of a `components` & `method` field.

The components field is a filter of component types that will be used to provide a subset of the target entity's component list to the action. Doing this allows you to see at a glance a contract as to which aspects of a state may be manipulated within an action. 

Pulling reusable behavior out into actions creates an organic API of the common functions used in each system. These actions can in-turn be mapped to eventListeners and respond to events fired across the application, including input, gameplay and collision events.