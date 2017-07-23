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

Children may be bound to an entity, creating a child component and parent component on the targets, by calling ```this.entityMapper.bindToParent(scrooge, [huey, dewey, louie])```
