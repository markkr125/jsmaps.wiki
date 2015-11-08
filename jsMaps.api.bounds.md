> [Wiki](Home) ▸ [[API Reference]] ▸ [[Core Functions|API Reference#core-functions]] ▸ **jsMaps.api.bounds**

# jsMaps.api.bounds #
This object represents a rectangle in geographical area, this area is defined by four geographical coordinates two (left, right) longitudes and two (top, bottom) latitudes.

##### Replace bound example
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

// create a new bounding box
var bounds = jsMaps.api.bounds();

// fill it with coordinates
bounds.addLatLng(51.509407, -0.130628);
bounds.addLatLng(51.509476, -0.130142);
bounds.addLatLng(51.509771, -0.130153);
bounds.addLatLng(51.509678, -0.130839);
bounds.addLatLng(51.509875, -0.130563);

// Update the map to use those coordinates
map.fitBounds(bounds);
});
```
##### Update bound example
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

var bounds = map.getBounds();
bounds.addLatLng(51.509407, -0.130628);
bounds.addLatLng(51.509476, -0.130142);
bounds.addLatLng(51.509771, -0.130153);
bounds.addLatLng(51.509678, -0.130839);
bounds.addLatLng(51.509875, -0.130563);

// Force the map to refresh
map.fitBounds(bounds);
});
```
## Constructor Details ##
#### jsMaps.api.bounds ([ [[jsMaps.api.init]] map]) #
##### map *(optional)*
An instance of [[jsMaps.api.init]], if this parameter is set, the the map bound will be imported ito this object.

## Methods
#### addLatLng(lat, lng)
Extend the rectangle area.
#### getCenter() : {lat: float, lng: float}
Returns the center point of this rectangular area.
#### getTopLeft() : {lat: float, lng: float}
Returns the top-left corner of the rectangular area.
#### getBottomRight() : {lat: float, lng: float}
Returns the bottom-right corner of the rectangular area.

## Properties
#### bounds
Mapping supplier raw bound object, for example [google.maps.LatLngBounds](https://developers.google.com/maps/documentation/javascript/reference#LatLngBounds).