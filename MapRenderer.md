The MapRenderer utility is used for generating 2D maps. It can easily be used for games that use cells or tiles to represent a place on the map/board.

# Basic Usage
The `MapRenderer` class can be used in either Browser or CommonJS environments.
## Browser
In the Browser environment, you must include the script in your html page:
```html
<script src='/path/to/MapRenderer.js'></script>
```
After the script is run, the global variable MapRenderer (window.MapRenderer) will be set. A new instance can created with the 'new' keyword:
```js
var mr = new MapRenderer(width, height);
```

## CommonJS/Node
In a CommonJS environment, such as Node.js, you can require it as a module:
```js
var MapRenderer = require("/path/to/MapRenderer.js");
var mr = new MapRenderer(width, height);
```

# Setting the Canvas
In order for the `MapRenderer` to actually work, we need to tell it which canvas to use. This is done by passing the DOM reference to the `setCanvas()` function.
```js
var canvas = $("#myCanvas")[0]; //if you're using jQuery
var canvas = document.getElementById("myCanvas"); //otherwise
mr.setCanvas(canvas)
```
If you want a reference to the canvas rendering context that is used (in case you want to do something extra with it) you can call the `getContext()` function:
```js
var context = mr.getContext();
```
If you are extending the `MapRenderer` class, you can use the `@__ctx` variable in CoffeeScript or `this.__ctx` variable in JS, provided you correctly extended the prototype.

# Setting the Cell and Border Size
Now that we have the canvas set, we can set the cell and border size. *Cells* are squares on the rendered map, each sharing borders with its neighbors. By default, cells have a size of 20 and borders have a size of 1. Sizing is in pixels.
```js
mr.setCellSize(30); // Make the cells 30 pixels in width/height
mr.setBorderSize(2); // Make borders 2 pixels wide
```

# Drawing
There are many functions to draw things, but it depends on what you what to draw. It is also important that you draw them in the correct order as well, or they may not appear at all.

## Color Presets
Color Presets allow you to specify custom names for colors, that way you can reference them later. Color Presets have the following pattern:
``js
{
  name: "My Custom Color", // The name of your color
  color: "black" // This can be any color pattern (rgb, rgba, hsl, hex ...) recognized by CSS
}
``
After you create any array of these presets, you can give them to the `MapRenderer`:
```js
var colors = []
// Add your colors here
mr.setColorData(colors)
```
This will override all previous colors that were set, so be careful.

## Color a Cell
If you want a color in a cell, use one of the `color` or `colorRaw` functions. They take the following arguments:
* `x` - `int` The x location of the cell, from the left
* `y` - `int` The y location of the cell, from the top
* `color` - `string` For `color()` this is the name of the color preset you want to use. For `colorRaw()`, this a color recognized by CSS (i.e. 'black' or a hex/rgb color)
```js
var presets = [{name: "darnkess", color: "#000"}]
// Each of the following will color the cell (0, 0) the same color (black)
mr.color(0, 0, "darkness");
mr.colorRaw(0, 0, "#000");
mr.colorRaw(0, 0, "black");
mr.colorRaw(0, 0, "rgb(0, 0, 0)");
```

## Color a Cell's Border
To color a cell's border, use either the `colorBorder()` or `colorBorderRaw()` function. They take the following arguments:
* `x` - `int` The x location of the cell, from the left
* `y` - `int` The y location of the cell, from the top
* `color` - `string` For `colorBorder()` this is the name of the color preset you want to use. For `colorBorderRaw()`, this a color recognized by CSS (i.e. 'black' or a hex/rgb color)
* `direction` - `int` Which border should be colored. One of:
  * MapRenderer.TOP
  * MapRenderer.BOTTOM
  * MapRenderer.LEFT
  * MapRenderer.RIGHT
  * If `direction` isn't any of the above values, then all four borders will be colored.

## Markers
Markers are a nice touch to generated maps. They allow for an endless possibility of meanings for colors and shapes.

Markers can be any color, but there are only a few different shapes:
 * `MapRenderer.SQAURE`
 * `MapRenderer.CIRCLE`
 * `MapRenderer.DIAMOND` - A square that's been tilted 45 degrees
 * `MapRenderer.TRIANGLE_UP` - An [isosceles triangle](//wikipedia.org/wiki/Isosceles_triangle) pointing up
 * `MapRenderer.TRIANGLE_UP_EQ` - An [equilateral triangle](//wikipedia.org/wiki/Equilateral_triangle) pointing up
 * `MapRenderer.TRIANGLE_DOWN` - An isosceles triangle pointing down
 * `MapRenderer.TRIANGLE_DOWN_EQ` - An equilateral triangle pointing down
 * `MapRenderer.TRIANGLE_LEFT` - An isosceles triangle pointing left
 * `MapRenderer.TRIANGLE_LEFT_EQ` - An equilateral triangle pointing left
 * `MapRenderer.TRIANGLE_RIGHT` - An isosceles triangle pointing right
 * `MapRenderer.TRIANGLE_RIGHT_EQ` - An equilateral triangle pointing right
Okay, maybe a little more than a few. But the triangles took up quite a bit.

To put a marker on a cell, use either the `colorMarker()` or `colorMarkerRaw()` function. They take the following arguments:
* `x` - `int` The x location of the cell, from the left
* `y` - `int` The y location of the cell, from the top
* `color` - `string` For `colorMarker()` this is the name of the color preset you want to use. For `colorMarkerRaw()`, this a color recognized by CSS (i.e. 'black' or a hex/rgb color)
* `style` - `int` The style of the marker, as defined above.

## Coloring a Path
This is useful if you have a predefined path you want to draw or if you are using Pathfinder (or any other pathfinding tool, if you transform the result) together with MapRenderer. To color a path, use either the `colorPath()` or `colorPathRaw()` function. They take the following arguments:
* `path` - `array` An array of objects, with each object denoting the location of a cell. These objects take the form of `{x: int, y: int}` (see below)
* `color` - `string` For `colorMarker()` this is the name of the color preset you want to use. For `colorMarkerRaw()`, this a color recognized by CSS (i.e. 'black' or a hex/rgb color)
The `MapRenderer` will calculate the center of each cell and draw a straight line between each point. If less than 2 points, then nothing will happen.
```js
var path = [
  {x: 0, y: 0},
  {x: 0, y: 1},
  {x: 1, y: 1},
  {x: 1, y: 0},
  {x: 0, y: 0}
];
// Draw a simple square
mr.colorPathRaw(path, "orange");
```

# Utility Functions
Sometimes you don't want to do calculations yourself. That's why we make the computer do the work!
```js
var x = 5;
var y = 10;
mr.getOffset(x); // Gets the x offset of a cell
mr.getOffsetPoint(x, y); // Gets the (x, y) offset of a specific cell (inside the border)
mr.getCenter(y); // Gets the y offset and adds half the cell size (the center)
mr.getCenterPoint(x, y); // Gets the center point of a specific cell
```