## Documentation

The latest code documentation can be found there: [trunk](https://ivmartel.github.io/dwv/demo/trunk/doc/)
and [stable](https://ivmartel.github.io/dwv/demo/stable/doc/).

## Events

You can register listeners to the application to react to special events. Register them using the `addEventListener` method, such as:

```javascript
var myapp = new dwv.App();
var listener = function (event) { console.log("event: "+event.type); };
myapp.addEventListener("load-end", listener);
```

Here is the list of events:
 * `load-start`: sent when starting to load files,
 * `load-end`: sent when all the files have been loaded,
 * `load-progress`: sent during the file loading; `event.loaded` contains the percentage for the full loading,
 * `draw-create`: sent when a drawing is created,
 * `draw-move`: sent when a drawing is moved,
 * `draw-change`: sent when a drawing is changed,
 * `draw-delete`: sent when a drawing is deleted,
 * `wl-change`: sent when the window/level is changed,
 * `colour-change`: sent when the colour map is changed,
 * `position-change`: sent when the position is changed,
 * `slice-change`: sent when the slice is changed.

## Fiddle

Some fiddles for you to play... moved to the [[Examples]] page...