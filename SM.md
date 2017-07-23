SM is a **S**tupid **M**onolithic **S**ketch **M**anager which is found on the window as ```sm```. 


## Initializing
SM is initialized by providing the ID of a canvas element to its init function. 

 ```javascript
sm.init('canvas')
```
***

<img src="http://i.imgur.com/bDkXsIo.png" width="512" />    
       
An idle sm context.


***

   During the init method, SM will attempt to locate the provided element. Once found it loads the 2D context of the canvas into ```sm.ctx``` and stores a reference to the canvas at ```sm.canvas```. Once initialized, SM will begin rendering its root render loop with a call to requestAnimationFrame.

## Configuring 
SM's appearance and behavior can be configured via the ```sm.conf``` object.

```javascript
conf: {
  paused : false,
  mobile : {
    mobile_break : 450
  },
  debug: {
    active: false,                    // Global Debug Flag
    logConsole: {                     
      logToScreen: true,              // Render calls to sm.log.notify & sm.log.error to the canvas
      logToBrowserConsole: true,      // Render calls to the browser console
      textConf : {                    // Styling for the on-screen log
        color: Color.white,
        size: 12,
        font: 'Arial',
        style : 'normal',
        align: 'left'
      },
      padding: 0.025,                 // Padding for the on-screen log
      logInProgram: true              // Toggle logging to the screen while a program is active.
    }
  }
}
```

SM also provides a series of global methods for controlling it 

```javascript
sm.programDescription();        // Fetch the value at sm.activeProgram.state.meta.description
sm.toggleDebug();               // Toggle the global debug flag
sm.togglePause();               // Pauses the active program
sm.stop();                      // Stops sm's main render loop. Requires sm.init to be called again
sm.loadProgram(program);        // Loads the provided program and starts it   
sm.unloadProgram();             // Unloads the active program
```    
## Shortcut Init
You can load a program immediately after ```sm.init ``` by including the program as the second argument ```sm.init('canvas', new SampleProgram())```

## Input
Input can be fired from external sources using ```sm.fireInput('input_name', val)``` to fire input state within
the active program. This map of input buttons can be polled via ```sm.input.state['actionButton']``` and is used 
within the provided input system used for determining user-input within programs.



