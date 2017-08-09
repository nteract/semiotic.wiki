# &lt;XYFrame>

A [[`<Frame>`|frame]] that displays continuous data along the x and y axis--time series, points and areas. Arrays of line data are sent to `lines`, arrays of area data are sent to the `areas` property and arrays of points are sent to the `points` property. Rendering and styling is based on corresponding properties.

```js
import { XYFrame } from 'semiotic'

<XYFrame
   points={pointsDataArray}
   pointStyle={{ fill: "blue" }}
   xAccessor={"price"}
   yAccessor={"size"}
/>
```

## size: array
A two-piece array of `[width, height]` of the total size of the frame (margin will not be added to this, so it's more like the `padding` of CSS)

## xAccessor: string or function
A string (if the property of an object) or a function (if something more complex than that) which determines the x location of the data being displayed on the frame.

## yAccessor: string or function
Same but for y location.

## points: array

An array of objects representing individual points on a chart. If you want to show points on a line, use the `showLinePoints` property.

```js
<XYFrame
   points={pointsDataArray}
   pointStyle={{ fill: "blue" }}
   xAccessor={"price"}
   yAccessor={d => d.caret / d.size}
/>
```

## lines: array

An array of line data (an object with a property that is an array of points).

## lineDataAccessor: string or function (defaults to "coordinates")

The name of the attribute or the function to access the line coordinates of the line object.

## areas: array

An array of area data (an object with a property that is an array of points).

## areaDataAccessor: string or function (defaults to "coordinates")

The name of the attribute or the function to access the area coordinates of the area object.

## title: string or object
The title (either a string or JSX) to appear centered at the top of the chart.

## margin: number or object
The value (applied equally to all sides) or object of `{ top: 5, bottom: 10, left: 15, right: 20 }` format to set the margins.

## dataVersion: string
A simple optimization option. If you set dataVersion (a string) then XYFrame will not update the visualization layer until it receives a different string. This allows you to manage rendering when your code is making React re-render your chart all the time.

## matte: bool or object
Whether to turn on a matte (a border that covers the margin area to hide overflow) or a JSX custom matte.

## name: string
Used internally to identify frames, which comes in handy when you need to link frames together.

## axes: array
An array of objects that defines axes. These objects roughly correspond to the options in D3 array, with extended options such as `label`.

## xScaleType: function
Custom D3v4 scale for the x axis. Defaults to `scaleLinear()`.

## yScaleType: function
Custom D3v4 scale for the y axis. Defaults to `scaleLinear()`

## xExtent: array
Two part array fixing the xExtent. You can send undefined values if you only want to fix the min or max extent.

## yExtent: array,
As `xExtent` but sets it for the y axis.

## invertX: bool
Flip X so that the min is on top

## invertY: bool
Flip Y so that the min is on top

## hoverAnnotation: bool
Turn on automatic tooltips with a voronoi overlay to improve interaction. Content of the tooltips defaults to the x and y value and can be customized with `tooltipContent`

## position: array
Just an offset and hardly ever useful

## backgroundGraphics: array or JSX
A JSX or array of JSX to display behind the chart.

## foregroundGraphics: array or JSX
A JSX or array of JSX to display in front of the chart.

## additionalDefs: array or JSX
A JSX or array of JSX to be injected into the visualization layer's SVG `defs`.

## customHoverBehavior: function
A function to fire on hover that passes the data being hovered over.

## customClickBehavior: function
A function to fire on click that passes the data being hovered over.

## customDoubleclickBehavior: function
A function to fire on doubleclick that passes the data being hovered over.

## customLineType: string or object
A string corresponding to one of the supported line types or an object with `type` corresponding to one of those strings (along with options) that determines how lines are generated.

## showLinePoints: bool
Whether to show graphics for the points making up the lines or areas.

## defined: function
A function determining whether a gap in the line data exists.

## lineStyle: function or object
## pointStyle: function or object
## areaStyle: function or object
## lineClass: string or function
## pointClass: string or function
## areaClass: string or function
## canvasPoints: bool or function
## customPointMark: function or JSX
## customLineMark: function
## lineIDAccessor: function or string
## svgAnnotationRules: function
## htmlAnnotationRules: function
## tooltipContent: function
## annotations: array
## interaction: object
## download: bool
## downloadFields: array