`<Axis>` provides convenient axes elements, such as tick values and tick lines, and also labels and interactivity, roughly following the API of `d3-axis` (though under the hood `d3-axis` isn't used). Most of the time axes are created from objects that are sent to the `axes` attribute of the XYFrame or the `axis` attribute of the ORFrame, in which case the object follows the structure of the component but doesn't have a reference to scale or size because that is passed from the frame and may have its `orient` overwritten if it's invalid (for ORFrames).

```js
import { Axis } from 'semiotic'

<Axis
   size={[ 20,200 ]}
   scale={scaleLinear().domain([ 10, 1000 ]).range([ 20, 200 ])}
   orient={'right'}
   label={'A label for this axis'}
/>
```
# &lt;API Reference>

- [size: {[_width_, _height_]}](#size-_width_-_height_)
- [orient: { _string_ }](#orient-_string_)
- [tickValues: { _array_ }](#tickvalues-_array_)
- [ticks: { _number_ }](#ticks-_number_)
- [tickFormat: { _function_ }](#tickformat-_function_)
- [format: { _string_ }](#format-_string_)
- [rotate: { _number_ }](#rotate-_number_)
- [padding: { _number_ }](#padding-_number_)
- [scale: { _d3-scale_ }](#scale-_d3-scale_)
- [annotationFunction: { _function_ }](#annotationfunction-_function_)
- [className: { _string_ }](#classname-_string_)
- [margin: { _object_ }](#margin-_object_)
- [name: { _string_ }](#name-_string_)

### size: {[_width_, _height_]}
If _size_ is specified, sets the width and height of the axis from the array of values. The array must contain two numbers which represents the width and height, respectively.

```html
<Axis size={[500,500]} ... />
```

### orient: { _string_ }

One of: `left`, `right`, `top`, `bottom`. Determines the position of the axis.

```html
<Axis orient="left" ... />
```

### tickValues: { _array_ }

An explicit array of values where you want the ticks to display. This must be in a format that can be processed by the assigned scale.

```html
<Axis tickValues={[1,2,3,4,5]} ... />
```

### ticks: { _number_ }
 
A suggested number of ticks to display.

```html
<Axis ticks={4} ... />
```

### tickFormat: { _function_ }

A function that takes a tick value and returns the formatted tick value. Overrides `format` if both are set.

```html
<Axis tickFormat={d => `${d} bunnies` } ... />
```

### format: { _string_ }

The numeral.js style formatting string for tick values.

```html
<Axis format={"0.[0]a"} ... />
```

### rotate: { _number_ }

The rotation of the tick values (the text representing the value of the tick line).

```html
<Axis rotate={45} ... />
```

### padding: { _number_ }
 
The space in pixels between the start of the tick line and the tick value.

```html
<Axis padding={10} ... />
```

### scale: { _d3-scale_ }

The rotation of the tick values (the text representing the value of the tick line).

```html
<Axis scale={scaleLinear().domain([0,1]).range([0,500])} ... />
```

### annotationFunction: { _function_ }

If _annotationFunction_ is assigned a function, it activates a hoverable region above the axis which places a line corresponding to the position of the cursor, and fires the function when you click with the value hovered over. This is useful for setting threshold annotations or measuring the data before or past a certain value.

```html
<Axis annotationFunction={e => {this.setState({ clickedThreshold: e})} ... />
```

### className: { _string_ }

Appended to the class of the <g> element.

```html
<Axis className="special" ... />
```

### margin: { _object_ }

An object of `{ left, right, top, bottom }` that is used to determine the hoverable region when `annotationFunction` is set as well as the initial and end positions of tick lines and the position of tick values.

```html
<Axis margin={{ top: 0, left: 50, bottom: 50, right: 0 }} ... />
```

### name: { _string_ }

Used under the hood. Probably not something you'd find useful.

```html
<Axis name="then-why-are-you-exposing-this?" ... />
```
