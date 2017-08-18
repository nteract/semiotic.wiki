## Hover behavior 
You can set the `hoverAnnotation` property (and [[ORFrame]] has a `pieceHoverAnnotation`) to `true` which enables a voronoi overlay on the interaction layer or a columnar overlay for ORFrame columns. 
- By **default** this creates tooltips on hover. See [[Customizing Tooltips]] for how to style the default tooltips and customize the content of the tooltip
- To **customize** hover with the voronoi layer, see the [[Using Annotations - Custom Annotation Rules|Using Annotations#custom-annotation-rules]] section, because when you hover, semoitic automatically adds in an annotation in the annotations array with the hover point's data. You can then process this hover annotation as would any other annotation.

## Custom Interactivity Behavior
If you want more control over what happens on interaction, for instance if you want to update state, you can define custom events for the frame using `customClickBehavior`, `customHoverBehavior` and `customDoubleclick` behavior. The click and doubleclick are pretty straightforward, they pass the associated datapoint to whatever function you define, while the hover passes the datapoint on `onMouseEnter` and passes undefined to that function on `onMouseLeave`.

```html
<XYFrame
   hoverAnnotation={true}
   customClickBehavior={d => {this.setState({ clicked: d.id })}}
   customDoubleclickBehavior={d => {this.setState({ doubleclicked: d.id })}}
   customHoverBehavior={d => {this.setState({ hover: d.id })}}
/>
```


================================= Remove below?

There are a few things you can do to enable interactivity in your Frames. All frames have a `hoverAnnotation` property (and [[ORFrame]] has a `pieceHoverAnnotation`) that you can set to `true` and it will enable a voronoi overlay on the interaction layer or a columnar overlay for ORFrame columns. When you hover over these interaction regions, it creates a hover annotation that by default is represented as an HTML `<div>` with some simple default content or more advanced content defined by your `tooltipContent` function. The `tooltipContent` function is passed the data associated with what you're hovering over and needs to return HTML JSX that you will need to use CSS for to style if you don't want text floating in a ghostly manner over your chart. Spooky.

```html
<XYFrame
   hoverAnnotation={true}
   tooltipContent={d => <div className="tooltip-content"><p>{d.name}</p><p>{d.value}</p><p>{d.secondaryValue}</p></div>
/>
```

If you want more control over the elements you create as a result of hover interaction, remember that it's just instantiating a kind of annotation and you can go check out [[Using Annotations]] to see how you can create custom rules for handling annotations.

If you want more control over what happens on interaction, for instance if you want to update state, you can define custom events for the frame using `customClickBehavior`, `customHoverBehavior` and `customDoubleclick` behavior. The click and doubleclick are pretty straightforward, they pass the associated datapoint to whatever function you define, while the hover passes the datapoint on `onMouseEnter` and passes undefined to that function on `onMouseLeave`.

```html
<XYFrame
   hoverAnnotation={true}
   customClickBehavior={d => {this.setState({ clicked: d.id })}}
   customDoubleclickBehavior={d => {this.setState({ doubleclicked: d.id })}}
   customHoverBehavior={d => {this.setState({ hover: d.id })}}
/>
```