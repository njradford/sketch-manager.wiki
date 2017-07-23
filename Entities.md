Entities are simple data structures that are created using ```this.entityHandler.createEntity();``` from within
a program.

```javascript
// An Example Entity 
var entity = this.entityMapper.createEntity([
      new ColorComponent(Color.cyan),
      new PositionComponent(-48, 48),
      new RotationComponent(34)
    ], 'myEntity');
```
