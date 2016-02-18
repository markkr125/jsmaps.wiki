> [Wiki](Home) ▸ [[API Reference]] ▸ [[Markers|API Reference#markers]] ▸ **jsMaps.api.marker**

# jsMaps.api.marker #
Generate a marker on the map.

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

 jsMaps.api.marker(map,{position: {lat: float,lng: float}, title: 'Marker No 1',draggable: true});
});
```
## Constructor Details ##
#### jsMaps.api.marker ([[jsMaps.api.init]] map,options)
##### map 
An instance of [[jsMaps.api.init]].

##### options
API Options, as documented [bellow](#options-1).

## Options
#### position
*(object)* Marker position, accepts the following format: 
```javascript
{lat: float,lng: float}
``` 
#### icon *(optional)*
*(string)* Marker url, replace the suppliers default marker with this image.

#### html *(optional)*
*(string|DOM object)* A marker can be build a custom html string or a DOM object.

#### title *(optional)*
*(string)* Title to be displayed on hover.

#### zIndex *(optional)*
*(int)* Set the display order.

#### draggable *(optional)*
*(Boolean)* Whether the marker can be dragged or not, defaults to false.

#### markerId *(optional)*
*(string)* Unique id for the marker, can be used for identifying removing specific markers for removal. If this is not set, a random id will be generated.

## Methods
#### getPosition () : {{lat: *, lng: *}}
Get the current marker position.

#### setPosition (lat, lng)
Change the position of the marker.

#### getVisible () : {Boolean}
Get the current visibility option.

#### setVisible (variable)
Toggle marker visibility 

#### getIcon () : {string}
Get the current marker icon.

#### setIcon () 
Change the marker icon.

#### getZIndex () : {int}
Get zIndex position

#### setZIndex (number)
Change zIndex position

#### setDraggable (flag) 
Toggle marker draggable option.

#### remove () 
Remove the marker from the map.

## Properties
#### object
Contains the suppliers raw object, for example [google's own marker class](https://developers.google.com/maps/documentation/javascript/reference#Marker) that is used this mapping api.

#### markerId
The marker id. this is either set using the options, or generated automatically.

## Events
#### dragstart
This event is fired when the user starts dragging the marker.
#### drag
This event is repeatedly fired while the user drags the marker.
#### dragend
This event is fired when the user stops dragging the marker.
#### position_changed
This event is fired when marker position changes.
#### icon_changed
This event is fired when marker icon changes.
#### mousemove
This event is fired whenever the user's mouse moves over the marker.
#### mouseout
This event is fired when the user's mouse exits the marker.
#### mouseover
This event is fired when the user's mouse enters the marker.
#### mouseup
This event is fired when the user releases the mouse button on the marker.
#### mousedown
This event is fired when the user pushes the mouse button on the marker.
#### click
This event is fired when the user clicks on the marker.
#### dblclick
This event is fired when the user double-clicks on the marker.
#### rightclick
This event is fired when the DOM contextmenu event is fired on the marker.