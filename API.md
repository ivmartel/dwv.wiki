## Documentation

The latest code documentation can be found there: [stable](https://ivmartel.github.io/dwv/demo/stable/doc/). Checkout the [[Examples]] page for simple example usage of the library.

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
 * `wl-center-change`: sent when the window/level center is changed,
 * `wl-width-change`: sent when the window/level width is changed,
 * `colour-change`: sent when the colour map is changed,
 * `position-change`: sent when the position is changed,
 * `slice-change`: sent when the slice is changed,
 * `frame-change`: sent when the frame is changed,
 * `zoom-change`: sent when the zoo is changed.
