## Example Program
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