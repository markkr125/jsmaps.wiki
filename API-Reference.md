> [Wiki](Home) ▸ **API Reference**

##### *** Work in progress *** #####
## jsMaps.loader ##
The map can be loaded only after when the dom is ready, this function is simply wrapped arrowed that event.

##### Example #####
```javascript
jsMaps.loader(function (){
  // Map code goes here
});
```
This is similar to using Jquery's [$( document ).ready()](https://learn.jquery.com/using-jquery-core/document-ready/).

## Core Functions ##
### [jsMaps.api.init](jsMaps.api.init) (HTMLElement|Selector id, options, additional_options)  ###
Creates a new map inside of the given HTML container, which is typically a DIV element.

##### Example #####
```javascript
jsMaps.loader(function (){
// Set the tiles server, this is a requirement fro the "native" backend.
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
});
```
##### Reference #####
* [Options](jsMaps.api.init#options)
* [Events](jsMaps.api.init#events)
* [Methods](jsMaps.api.init#methods)
* [Properties](jsMaps.api.init#properties)