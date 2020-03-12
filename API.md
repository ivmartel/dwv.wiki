Here are your main pointers to know more about the dwv API:
* 📚 Latest stable [Documentation](https://ivmartel.github.io/dwv/demo/stable/doc/)
* 📋 Code [[Examples]]

## Events

You can register listeners to the application to react to special events. See the doc for the available events. Register them using the `addEventListener` method, such as:

```javascript
var myapp = new dwv.App();
var listener = function (event) {
  console.log("event: "+event.type);
};
myapp.addEventListener("load-end", listener);
```

