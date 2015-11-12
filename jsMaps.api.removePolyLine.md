> [Wiki](Home) ▸ [[API Reference]] ▸ [[Vectors|API Reference#vectors]] ▸ **jsMaps.api.removePolyLine**

# jsMaps.api.removePolyLine #
Remove all polyline shapes, or remove specific polyline ids.

##### Removing all polylines example:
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

  var line1 = [
                {lat: 37.772323,lng: -122.214897},
                {lat: 21.291982,lng:  -157.821856},
                {lat: -18.142599,lng:  178.431},
                {lat: -27.46758,lng:  153.027892}
  ];

  jsMaps.api.polyLine(map,{
      path: line1,
      strokeColor: '#FF0000',
      strokeOpacity: 0.8,
      strokeWeight: 4,
      draggable: true,
      editable: true
  });

  var line2 = [
                {lat:53.3477, lng:-6.2597},
                {lat:51.5008, lng:-0.1224},
                {lat:48.8567, lng:2.3508},
                {lat:52.5166, lng:13.3833}
  ];

  jsMaps.api.polyLine(mapd,{
      path: line2,
      strokeColor: '#FF0000',
      strokeOpacity: 0.50,
      strokeWeight: 4,
      draggable: true,
      editable: true,
      clickable: false
  });


 // will remove all markers
 jsMaps.api.removePolyLine(map);
});
```
##### Removing specific polylines example:
```javascript
jsMaps.loader(function (){
  var map = jsMaps.api.init('#map','supplier',{
  center: {
    latitude: float,
    longitude: float
  },
  zoom: int
  });

  var line1 = [
                {lat: 37.772323,lng: -122.214897},
                {lat: 21.291982,lng:  -157.821856},
                {lat: -18.142599,lng:  178.431},
                {lat: -27.46758,lng:  153.027892}
  ];

  jsMaps.api.polyLine(map,{
      path: line1,
      strokeColor: '#FF0000',
      strokeOpacity: 0.8,
      strokeWeight: 4,
      draggable: true,
      editable: true,
      polyLineId: 1
  });

  var line2 = [
                {lat:53.3477, lng:-6.2597},
                {lat:51.5008, lng:-0.1224},
                {lat:48.8567, lng:2.3508},
                {lat:52.5166, lng:13.3833}
  ];

  jsMaps.api.polyLine(mapd,{
      path: line2,
      strokeColor: '#FF0000',
      strokeOpacity: 0.50,
      strokeWeight: 4,
      draggable: true,
      editable: true,
      clickable: false,
      polyLineId: 2
  });

 jsMaps.api.removePolyLine(map,[1,2]);
});
```
## Constructor Details ##
#### jsMaps.api.removePolyLine ([[jsMaps.api.init]] map,[PolyLineIds])
##### map 
An instance of [[jsMaps.api.init]].

##### PolyLineIds *optional*
*(array)* An array of PolyLineIds Ids, leaving tis empty will delete all shapes on the map.