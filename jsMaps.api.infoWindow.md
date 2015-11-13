> [Wiki](Home) ▸ [[API Reference]] ▸ [[Core Functions|API Reference#core]] ▸ **jsMaps.api.infoWindow**

# jsMaps.api.infoWindow #
This object represents an information bubble bound to a position on the map. Often connected to a marker.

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
        
   var marker1 = jsMaps.api.marker(map,{position: {lat: 32.071351,lng: 34.807546}, title: 'Marker No 1',draggable: true});

   var contentString = '<div id="content">'+
         '<div id="siteNotice">'+
         '</div>'+
         '<h1 id="firstHeading" class="firstHeading">Text displayed on click</h1>'+
         '<div id="bodyContent">'+
         '<p>This infobox is displayed only on click</p>'+
         '</div>'+
         '</div>';

   var infoWindow = jsMaps.api.infoWindow({content: contentString});
        
   // Open info window when clicking on the marker
   jsMaps.api.attach_event(marker1,'click',function() {
      infoWindow.open(map,marker1);
   });
});
```
## Constructor Details ##
#### jsMaps.api.infoWindow (options)
##### options
API Options, as documented [bellow](#options-1).

## Options
#### position (optional)
*(object)* InfoWindow position, accepts the following format: 
```javascript
{lat: float,lng: float}
``` 
#### content
*(string)* Content to display in the InfoWindow. 

## Methods
#### getPosition () : {{lat: *, lng: *}}
Get the current infoWindow position.
#### setPosition (lat, lng)
Change the position of the infoWindow.
#### close ()
Closes this InfoWindow.
#### setContent (content)
Set the info window content
#### open([[jsMaps.api.init]] map,object)
Opens this InfoWindow on the given map. Optionally, an InfoWindow can be associated with an anchor. In the core API, the only anchor is the [[Marker|jsMaps.api.marker]] class. However, an anchor can be any object that exposes a latitude longitude position.

## Properties
#### object
Contains the suppliers raw object, for example [google's own infowindow class](https://developers.google.com/maps/documentation/javascript/reference#InfoWindow) that is used this mapping api.

## Events
#### position_changed
This event is fired when infoWindow's position changes.
#### domready
This event is fired when the <div> containing the InfoWindow's content is attached to the DOM. 
#### mousemove
This event is fired whenever the user's mouse moves over the infoWindow.
#### mouseout
This event is fired when the user's mouse exits the infoWindow.
#### mouseover
This event is fired when the user's mouse enters the infoWindow.
#### mouseup
This event is fired when the user releases the mouse button on the infoWindow.
#### mousedown
This event is fired when the user pushes the mouse button on the infoWindow.
#### click
This event is fired when the user clicks on the infoWindow.
#### dblclick
This event is fired when the user double-clicks on the infoWindow.