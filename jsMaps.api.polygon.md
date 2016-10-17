> [Wiki](Home) ▸ [[API Reference]] ▸ [[Vectors|API Reference#vectors]] ▸ **jsMaps.api.polygon**

# jsMaps.api.polygon #
Draw a Polygon on the map.

##### Example:
```javascript
jsMaps.loader(function (){
// Initialize the map on the "map" div with a given center and zoom
var map = jsMaps.api.init('#map','supplier',{
  center: {
    latitude: float,
    longitude: float
  },
  zoom: int
  });

  var triangleCoords = [
                {lat: 25.774252, lng: -80.190262},
                {lat: 18.466465, lng: -66.118292},
                {lat: 32.321384, lng: -64.75737},
                {lat: 25.774252, lng: -80.190262}
  ];

  // Construct the polygon.
  var bermudaTriangle = jsMaps.api.polygon(map,{
      paths: triangleCoords,
      strokeColor: '#FF0000',
      strokeOpacity: 0.8,
      strokeWeight: 2,
      fillColor: '#FF0000',
      fillOpacity: 0.35,
      editable: true,
      draggable: true
  });
});
```
## Constructor Details ##
#### jsMaps.api.polygon ([[jsMaps.api.init]] map,options) 
##### map 
An instance of [[jsMaps.api.init]].

##### options
API Options, as documented [bellow](#options-1).

## Options
#### clickable
*(boolean)* Indicates whether this shape handles mouse events. Defaults to *true*.
#### draggable
*(boolean)* If set to true, the user can drag this shape over the map. Defaults to *false*.
#### editable
*(boolean)* If set to true, the user can edit this shape by dragging the control points shown at the vertices and on each segment. Defaults to *false*.
#### paths
*(array)* The ordered sequence of coordinates of the Polygon. 
#### fillColor
*(string)* The filling color.
#### fillOpacity
*(float)* The fill opacity between 0.0 and 1.0.
#### strokeColor
*(string)* The stroke color.
#### strokeOpacity
*(float)* The stroke opacity between 0.0 and 1.0.
#### strokeWeight
*(int)* The stroke width in pixels.
#### visible
*(boolean)* Whether this polygon is visible on the map. Defaults to *true*.
#### zIndex
*(int)* Set the display order.
#### polygonId
*(string)* Unique id for the polygon, can be used for identifying removing specific polygons for removal. If this is not set, a random id will be generated.

## Methods
#### getPath () : {[{lat: string, lng: string}]}
Get the path of the shape.

#### getDraggable () : {Boolean}
Returns whether this shape can be dragged by the user.

#### getEditable () : {Boolean}
Returns whether this shape can be edited by the user.

#### getVisible () : {Boolean}
Get the current visibility option.

#### setStyle ([[jsMaps.VectorStyle]] options) 
Update the style options.

#### getStyle () : {[[jsMaps.VectorStyle]]}
Get the current style options.

#### setDraggable (flag) 
If set to true, the user can drag this shape over the map.

#### setEditable (editable) 
If set to true, the user can edit this shape by dragging the control points shown at the verticals and on each segment.

#### setPath (Array [{lat: string, lng: string}]) 
Set the shape path.

#### setMap ([[jsMaps.api.init]] map) 
Renders this shape on the specified map.

#### setVisible (variable)
Toggle the shape visibility.

#### removePolyGon ()
Removes this shape.

## Properties
#### object
Contains the backend's raw object, for example [google's own [polygon class](https://developers.google.com/maps/documentation/javascript/reference#Polygon) that is used this mapping api.

#### polygonId
The shape id. this is either set using the options, or generated automatically.

## Events
#### dragstart
This event is fired when the user starts dragging the shape.
#### drag
This event is repeatedly fired while the user drags the shape.
#### dragend
This event is fired when the user stops dragging the shape.
#### position_changed
This event is fired when shape position changes.
#### mousemove
This event is fired whenever the user's mouse moves over the shape.
#### mouseout
This event is fired when the user's mouse exits the shape.
#### mouseover
This event is fired when the user's mouse enters the shape.
#### mouseup
This event is fired when the user releases the mouse button on the shape.
#### mousedown
This event is fired when the user pushes the mouse button on the shape.
#### click
This event is fired when the user clicks on the shape.
#### dblclick
This event is fired when the user double-clicks on the shape.
#### rightclick
This event is fired when the DOM contextmenu event is fired on the shape.