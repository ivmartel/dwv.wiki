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

Some fiddles for you to play...

DICOM parsing:
 * [parser example #1](https://jsfiddle.net/ivmartel/v2j2n6pc/): parse DICOM data and display a tag.
 * [parser example #2](https://jsfiddle.net/ivmartel/fvy7L60j/): parse DICOM data and create an image.

Displays:
 * [display example #1](https://jsfiddle.net/ivmartel/LteeL0gf/): the simplest DICOM display example!
 * [display example #1.1](https://jsfiddle.net/ivmartel/jkcmj0px/): any number of displays you want.
 * [display example #2](https://jsfiddle.net/ivmartel/kkp7ytk3/): with window/level or zoom.
 * [display example #3](https://jsfiddle.net/ivmartel/hmetaz6f/): with multiple slices.
 * [display example #3.1](https://jsfiddle.net/ivmartel/zvt0xemc/): multiple slices and slider (using events).
 * The [simplistic viewer](https://github.com/ivmartel/dwv/tree/master/viewers/simplistic) (in action [here](https://ivmartel.github.io/dwv/demo/stable/viewers/simplistic/index.html?input=https%3A%2F%2Fraw.githubusercontent.com%2Fivmartel%2Fdwv%2Fmaster%2Ftests%2Fdata%2Fbbmri-53323851.dcm)) is a good next level example.

To be continued... 