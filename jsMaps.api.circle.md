> [Wiki](Home) ▸ [[API Reference]] ▸ [[Vectors|API Reference#vectors]] ▸ **jsMaps.api.circle**

# jsMaps.api.circle #
Draw a Circle on the map.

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

  jsMaps.api.circle(map,{
    center:  {lat: 32.07959287095117, lng: 34.77048397064209},
    radius: 1000,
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
#### jsMaps.api.circle ([[jsMaps.api.init]] map,options) 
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
#### center
*(object)* Geographical center point of this circle, accepts the following format: 
```javascript
 {lat: float, lat: float}
```
#### radius
*(float)* The length of the radius of the circle in meters.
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
*(boolean)* Whether this shape visible on the map. Defaults to *true*.
#### zIndex
*(int)* Set the display order.
#### circleId
*(string)* Unique id for the circle, can be used for identifying removing specific circle for removal. If this is not set, a random id will be generated.


        getBounds: function () {
        },
        getCenter: function () {
        },
        getDraggable: function () {
        },
        getEditable: function () {
        },
        getRadius: function () {
        },
        getVisible: function () {
        },
        setCenter: function (lat, lng) {
        },
        setDraggable: function (draggable) {
        },
        setEditable: function (editable) {
        },
        /**
         *
         * @param {jsMaps.MapStructure} map
         */
        setMap: function (map) {
        },
        setVisible: function (visible) {
        },
        setRadius: function (radius) {
        },
        removeCircle: function () {
        }

## Methods
#### getBounds () :  {[[jsMaps.api.bounds]]}
Get the bounding rectangle for this object.

#### getCenter () : {[{lat: string, lng: string}]}
Get the center of this circle.

#### getDraggable () : {Boolean}
Returns whether this shape can be dragged by the user.

#### getEditable () : {Boolean}
Returns whether this shape can be edited by the user.

#### getVisible () : {Boolean}
Get the current visibility option.

#### getRadius () : {float}
Get the length of the radius of the circle in meters.

#### setDraggable (flag) 
If set to true, the user can drag this shape over the map.

#### setRadius (radius) 
Set the length of the radius of the circle in meters

#### setEditable (editable) 
If set to true, the user can edit this shape by dragging the control points shown at the verticals and on each segment.

#### setCenter (lat, lng) 
set the geographical center point of this circle.

#### setMap ([[jsMaps.api.init]] map) 
Renders this shape on the specified map.

#### setVisible (flag)
Toggle the shape visibility.

#### removeCircle ()
Removes this shape.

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