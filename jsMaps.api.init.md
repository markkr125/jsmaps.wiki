> [Wiki](Home) ▸ [[API Reference]] ▸ [[Core Functions|API Reference#core-functions]] ▸ **jsMaps.api.init**

# jsMaps.api.init #
Creates a new map inside of the given HTML container, which is typically a DIV element.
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
});
```
## Constructor Details ##
#### jsMaps.api.init (HTMLElement|Selector id, supplier, options, [additional_options])
##### HTMLElement&#124;Selector id 
Html element or a selector of an element into which the map will be generated

##### supplier
Mapping supplier to use.
###### Available suppliers:
####### native
Requires no external JavaScript libraries, but it requires a working tiles server that provides 256x256 map tiles.
####### google
Supported API: [Google v3](https://developers.google.com/maps/)
####### here
Requires setting an app-id and app-code before initializing the map.
```javascript
jsMaps.config.here.app_id = 'here-app-id';
jsMaps.config.here.app_code = 'here-app-code';
```
[Here Maps Home Page](https://developer.here.com/) 
####### bing
Requires an application key  before initializing the map..
```javascript
jsMaps.config.bing.key = 'your-bing-key';
```
[Bing Maps Home Page](https://msdn.microsoft.com/en-us/library/dd877180.aspx)
####### yandex
Supported API: [Yandex Maps v2.1](https://tech.yandex.com/maps/)

##### options
API Options, as documented [bellow](#options-1).

##### additional_options
Backend specific options, optional for most backends.

###### Available additional options:
####### Google backend
Additional options can be used to overwrite Google map constructor options, including options that are not visible to jsmaps api.

*Example:*
```javascript
jsMaps.api.init('#map', 'google', {
    center: {
        latitude: 32.078930,
        longitude: 34.773241,
    zoom: 14
  },
  {keyboardShortcuts: true,maxZoom: 15}
};                 
```
####### Native backend
The Native backend requires defining a tile server, any tile server that provides 256x256 tiles can be used.

*Example:*
```javascript
// Set the tiles server, this is a requirement fro the "native" backend.
// You can add as many tile servers as you want, they will be displayed as list of map type for the user to select.
var tiles = new jsMaps.Native.Tiles();
tiles.addTileLayer("http://{s}.tile.osm.org/{z}/{x}/{y}.png",['a','b','c'],'&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap contributors</a>.','OpenStreetMap');

// Initialize the map on the "map" div with a given center and zoom
var map = jsMaps.api.init('#map','native',{
  center: {
    latitude: 32.078930,
    longitude: 34.773241
  },
  zoom: 15
  },tiles);
```
## Options
#### center
*(object)*
The initial center of the map, accepts the following format: 
```javascript
 {latitude: float, longitude: float}
```
#### zoom
*(float)*
The initial zoom level of the map, default is 0, maximum number depends on the backed used.
#### mouse_scroll
*(Boolean)*
Toggle mouse scroll state.
#### zoom_control 
*(Boolean)*
Show/hide zoom ui.
#### scale_control
*(Boolean)*
Show/hide scale bar.
#### map_type
*(Boolean)*
Show/hide map type selection menu.
#### street_view
*(Boolean)*
Toggle mouse scroll state, has limited backend supported.

## Methods
#### getCenter() : {lat: map.lat, lng: map.lng}
Get the current map center.
#### setCenter(lat, lng)
Update the map center.
#### getBounds(lat, lng) : {[[jsMaps.api.bounds]]}
Get the current bounding rect for the current map view.
#### getZoom()
This method returns current zoom level.
#### setZoom(number)
Update the zoom level.
#### fitBounds([[jsMaps.api.bounds]])  
Sets the map to contain the given bounds.

## Properties
#### object
Contains the backed's raw object, for example google's own class that is used this mapping api.

## Events
#### bounds_changed
This event is fired when the map bounds have changed.
#### center_changed
This event is fired when the map center changes.
#### click
This event is fired when the user clicks on the map.
#### dblclick
This event is fired when the user double-clicks on the map.
#### drag
This event is repeatedly fired while the user drags the map.
#### dragend
This event is fired when the user stops dragging the map.
#### idle
This event is fired when the map becomes idle after dragging or zooming.
#### dragstart
This event is fired when the user starts dragging the map.
#### maptypeid_changed
This event is fired when the map type changes.
#### mousemove
This event is fired whenever the user's mouse moves over the map container.
#### mouseout
This event is fired when the user's mouse exits the map container.
#### mouseover
This event is fired when the user's mouse enters the map container.
#### rightclick
This event is fired when the DOM contextmenu event is fired on the map container.
#### tilesloaded
This event is fired when the visible tiles have finished loading.
#### tilt_changed
This event is fired when the map tilt changes.
#### zoom_changed
This event is fired when the map zoom level changes.
#### mouseup
This event is fired when the user releases the mouse button on the map.
#### mousedown
This event is fired when the user pushes the mouse button on the map.