* Custom Settings for ORFrame Types

As with other data visualization types in the various frames, [[ORFrame]] will let you send the following strings to type: `"bar"`, `"clusterbar"`, `"swarm"`, `"point"`. If you want more control over the data visualization being rendered, each of these types have additional settings you can adjust based on your use case and which typically expose settings associated with the data transformation method associated with the type. To do this, you need to send an object instead of a string, and that object should have a “type” attribute set to the string, so this uses swarm with the default method:

```html
<ORFrame
   type={"swarm"}
/>
```

...while this sends custom settings to adjust the number of iterations:

```html
<ORFrame
   type={{ type: "swarm", iterations: 50  }}
/>
```

## Custom Settings by Type

### Swarm Plot
* `iterations`: The number of ticks for the `d3-force` `forceSimulation`. Defaults to `120`.
* `strength`: Strength of the pull toward the center of the column. Defaults to 2.
* `r`: A number determining the size of each circle's radius or a function that takes a datapoint and returns a number setting the circle's radius. Defaults to a column size and data length dependent value between 2 and 5.

### Point
* `r`: A number determining the size of each circle's radius or a function that takes a datapoint and returns a number setting the circle's radius. Defaults to a column size and data length dependent value between 2 and 5.

### Bar
* `innerRadius`: A value in pixels to determine the inner radius of a chart if in _radial_ projection. Has no effect in _horizontal_ or _vertical_. 

