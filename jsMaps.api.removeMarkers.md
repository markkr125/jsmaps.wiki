> [Wiki](Home) ▸ [[API Reference]] ▸ [[Markers|API Reference#markers]] ▸ **jsMaps.api.removeMarkers**

# jsMaps.api.removeMarkers #
Remove all markers, or remove specific marker ids.

##### Removing all markers example:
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
 jsMaps.api.marker(map,{position: {lat: float,lng: float}, title: 'Marker No 2',draggable: true});
 jsMaps.api.marker(map,{position: {lat: float,lng: float}, title: 'Marker No 3',draggable: true});

 // will remove all markers
 jsMaps.api.removeMarkers(map);
});
```

##### Removing spesific markers example:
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

 jsMaps.api.marker(map,{position: {lat: float,lng: float}, title: 'Marker No 1',draggable: true,markerId:1});
 jsMaps.api.marker(map,{position: {lat: float,lng: float}, title: 'Marker No 2',draggable: true,markerId:2});
 jsMaps.api.marker(map,{position: {lat: float,lng: float}, title: 'Marker No 3',draggable: true,markerId:3});

 // will only remove markers 1,3
 jsMaps.api.removeMarkers(map,[1,3]);
});
```

## Constructor Details ##
#### jsMaps.api.removeMarkers ([[jsMaps.api.init]] map,[markerIds])
##### map 
An instance of [[jsMaps.api.init]].

##### markerIds *optional*
*(array)* An array of marker Ids, leaving tis empty will delete all marker on the map.