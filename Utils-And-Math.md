To avoid storing any methods on the components stored within entities, vector operations are pulled up into global methods created by `vector.js` (Long term these will likely be moved into SMath). 

Additionally `geometry.js` provides geometry constants for degRad conversions, polygons, polygon generation and alignment.

```javascript
var position = new Vector(0, -48);
setVec(position, 12, 12);

var sclPosition = sclVec(position, delta);
var copy = cpyVec(position);
var vecSum = addVecConst(position, -48, 24);
var consSum = addVecVec(position, new Vector(24, -24));
var rotVec = rotVec(position, Math.PI / 4); // In Radians

```

```javascript
```