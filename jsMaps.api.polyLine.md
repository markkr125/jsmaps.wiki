> [Wiki](Home) ▸ [[API Reference]] ▸ [[Vectors|API Reference#vectors]] ▸ **jsMaps.api.polyLine**

# jsMaps.api.polyLine #
Draw a Polyline on the map.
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

  var flightPlanCoordinates = [
                {lat: 37.772323,lng: -122.214897},
                {lat: 21.291982,lng:  -157.821856},
                {lat: -18.142599,lng:  178.431},
                {lat: -27.46758,lng:  153.027892}
  ];

  jsMaps.api.polyLine(map,{
      path: flightPlanCoordinates,
      strokeColor: '#FF0000',
      strokeOpacity: 0.8,
      strokeWeight: 4,
      draggable: true,
      editable: true
  });
});
```
## Constructor Details ##
#### jsMaps.api.polyLine ([[jsMaps.api.init]] map,options) 
##### map 
An instance of [[jsMaps.api.init]].

##### options
API Options, as documented [bellow](#options-1).

## Options
#### clickable
*(boolean)* Indicates whether this Polyline handles mouse events. Defaults to *true*.
#### draggable
*(boolean)* If set to true, the user can drag this shape over the map. Defaults to *false*.
#### editable
*(boolean)* If set to true, the user can edit this shape by dragging the control points shown at the vertices and on each segment. Defaults to *false*.
#### path
*(array)* The ordered sequence of coordinates of the Polyline. 
#### strokeColor
*(string)* The stroke color.
#### strokeOpacity
*(float)* The stroke opacity between 0.0 and 1.0.
#### strokeWeight
*(int)* The stroke width in pixels.
#### visible
*(boolean)* Whether this polyline is visible on the map. Defaults to *true*.
#### zIndex
*(int)* Set the display order.
#### polyLineId
*(string)* Unique id for the polyline, can be used for identifying removing specific polylines for removal. If this is not set, a random id will be generated.

## Methods
#### getPath () : {[{lat: string, lng: string}]}
Get the path of the shape.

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

#### getEditable () : {Boolean}
Returns whether this shape can be edited by the user.

#### setPath (Array [{lat: string, lng: string}]) 
Set the shape path.

#### setMap ([[jsMaps.api.init]] map) 
Renders this shape on the specified map.

#### setVisible (variable)
Toggle the shape visibility.

#### removeLine ()
Removes this shape.

## Properties
#### object
Contains the backend's raw object, for example [google's own polyline class](https://developers.google.com/maps/documentation/javascript/reference#Polyline) that is used this mapping api.

#### polyLineId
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