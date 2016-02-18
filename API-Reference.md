> [Wiki](Home) ▸ **API Reference**

## jsMaps.loader ##
The map can be loaded only after when the dom is ready, this function is simply wrapped arrowed that event.

##### Example #####
```javascript
jsMaps.loader(function (){
  // Map code goes here
});
```
This is similar to using Jquery's [$( document ).ready()](https://learn.jquery.com/using-jquery-core/document-ready/).

## Core ##
### [[jsMaps.api.init]] (HTMLElement|Selector id, supplier, options, additional_options)  ###
Creates a new map inside of the given HTML container, which is typically a DIV element.
##### Reference #####
* [[Constructor|jsMaps.api.init#constructor-details]]
* [[Options|jsMaps.api.init#options-1]]
* [[Events|jsMaps.api.init#events]]
* [[Methods|jsMaps.api.init#methods]]
* [[Properties|jsMaps.api.init#properties]]

### [[jsMaps.api.bounds]] ([ [[jsMaps.api.init]] map])  ###
This object represents a rectangle in geographical area, this area is defined by four geographical coordinates two (left, right) longitudes and two (top, bottom) latitudes.
##### Reference #####
* [[Constructor|jsMaps.api.bounds#constructor-details]]
* [[Methods|jsMaps.api.bounds#methods]]
* [[Properties|jsMaps.api.bounds#properties]]

### [[jsMaps.api.infoWindow]] (options)  ###
This object represents an information bubble bound to a position on the map. Often connected to a marker.
##### Reference #####
* [[Constructor|jsMaps.api.infoWindow#constructor-details]]
* [[Options|jsMaps.api.infoWindow#options-1]]
* [[Events|jsMaps.api.infoWindow#events]]
* [[Methods|jsMaps.api.infoWindow#methods]]
* [[Properties|jsMaps.api.infoWindow#properties]]

## Events ##
### [[jsMaps.api.attach_event]] (object,event,fn,once)  ###
Adds the given listener function to the given event name for the given object instance. Returns an identifier for this listener that can be used with [[jsMaps.api.remove_event]].

##### Reference #####
* [[Constructor|jsMaps.api.attach_event#constructor-details]]
* [[Event callback object|jsMaps.Event]]

### [[jsMaps.api.remove_event]] (object,eventObject)  ###
Removes all listeners for the given event for the given instance.

##### Reference #####
* [[Constructor|jsMaps.api.remove_event#constructor-details]]

### [[jsMaps.api.trigger_event]] (object,eventName)  ###
Triggers an event on a given object.

##### Reference #####
* [[Constructor|jsMaps.api.trigger_event#constructor-details]]

## Markers ##
### [[jsMaps.api.marker]] ([[jsMaps.api.init]] map,options) ###
Generate a marker on the map.


##### Reference #####
* [[Constructor|jsMaps.api.marker#constructor-details]]
* [[Options|jsMaps.api.marker#options]]
* [[Events|jsMaps.api.marker#events]]
* [[Methods|jsMaps.api.marker#methods]]
* [[Properties|jsMaps.api.marker#properties]]

### [[jsMaps.api.removeMarkers]] ([[jsMaps.api.init]] map,markerIds) ###
Remove all markers, or remove specific marker ids.

##### Reference #####
* [[Constructor|jsMaps.api.removeMarkers#constructor-details]]

## Vectors ##
### [[jsMaps.api.polyLine]] ([[jsMaps.api.init]] map,options)  ###
Draw a Polyline on the map.

##### Reference #####
* [[Constructor|jsMaps.api.polyLine#constructor-details]]
* [[Options|jsMaps.api.polyLine#options]]
* [[Events|jsMaps.api.polyLine#events]]
* [[Methods|jsMaps.api.polyLine#methods]]
* [[Properties|jsMaps.api.polyLine#properties]]

### [[jsMaps.api.removePolyLine]] ([[jsMaps.api.init]] map,PolyLineIds) ###
Remove all polyline shapes, or remove specific polyline ids.

##### Reference #####
* [[Constructor|jsMaps.api.removePolyLine#constructor-details]]

### [[jsMaps.api.polygon]] ([[jsMaps.api.init]] map,options)  ###
Draw a Polygon on the map.

##### Reference #####
* [[Constructor|jsMaps.api.polygon#constructor-details]]
* [[Options|jsMaps.api.polygon#options]]
* [[Events|jsMaps.api.polygon#events]]
* [[Methods|jsMaps.api.polygon#methods]]
* [[Properties|jsMaps.api.polygon#properties]]

### [[jsMaps.api.removePolygon]] ([[jsMaps.api.init]] map,PolygonIds) ###
Remove all polygon shapes, or remove specific polygon ids.

##### Reference #####
* [[Constructor|jsMaps.api.removePolygon#constructor-details]]

### [[jsMaps.api.circle]] ([[jsMaps.api.init]] map,options)  ###
Draw a circle on the map.

##### Reference #####
* [[Constructor|jsMaps.api.circle#constructor-details]]
* [[Options|jsMaps.api.circle#options]]
* [[Events|jsMaps.api.circle#events]]
* [[Methods|jsMaps.api.circle#methods]]
* [[Properties|jsMaps.api.circle#properties]]

## Static API ##
### [[jsMaps.api.staticMap]] (supplier,options,markers,path)  ###
Generates a link to a static map image.

##### Reference #####
* [[Constructor|jsMaps.api.staticMap#constructor-details]]
* [[Options|jsMaps.api.staticMap#options]]
* [[Static Map Marker|jsMaps.staticMapMarker]]
* [[jsMaps.staticMapPath]]

### [[jsMaps.api.addressSearch]] (supplier,address,callback)  ###
Use the mapping supplier's geocoding API to turn an address into map coordinates.

##### Reference #####
* [[Constructor|jsMaps.api.addressSearch#constructor-details]]
* [[Response Object|jsMaps.api.addressSearch#response-object]]