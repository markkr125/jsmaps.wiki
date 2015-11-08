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

#### title *(optional)*
*(string)* Title to be displayed on hover.

#### zIndex *(optional)*
*(int)* Set the display order.

#### draggable *(optional)*
*(Boolean)* Whether the marker can be dragged or not, defaults to false.

#### markerId *(optional)*
*(string)* Unique id for the marker, can be used for identifying removing specific markers for removal. If this is not set, a random id will be generated.
