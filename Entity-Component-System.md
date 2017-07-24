SM exposes a series of helper methods for defining and interacting with: 

* [Entities](https://github.com/AldousP/canvas-sketches/wiki/Entities): via entityMapper.
* [Systems](https://github.com/AldousP/canvas-sketches/wiki/Systems): via systemProcessor.
* [Components](https://github.com/AldousP/canvas-sketches/wiki/Systems): via sm.extractors (smx).

These can be used in lieu of, or in conjunction with, direct calls to disparate sm apis from within the program's
main update method.

To ensure the entity and system processors are updating correctly, include the following line in the update method of a program:
```javascript
this.systemProcessor.processEntities(this.state, delta);
```

Each update, every system that has been added to the program's system processor will be passed every entity in the entity store, upon which the systems may fire actions to manipulate their state.