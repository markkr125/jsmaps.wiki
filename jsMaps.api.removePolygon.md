> [Wiki](Home) ▸ [[API Reference]] ▸ [[Vectors|API Reference#vectors]] ▸ **jsMaps.api.removePolygon**

# jsMaps.api.removePolygon #
Remove all polygon shapes, or remove specific polygon ids.

##### Removing all polygons example:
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

  var polygon = [
    {lat: 32.07959287095117, lng: 34.77048397064209},
    {lat: 32.084901663548315, lng: 34.771857261657715},
    {lat: 32.08395628469357, lng: 34.77966785430908},
    {lat: 32.07893834092388, lng: 34.77829456329346},
  ];

 // Construct the polygon.
 jsMaps.api.polygon(map,{
            paths: polygon,
            strokeColor: '#FF0000',
            strokeOpacity: 1.0,
            strokeWeight: 2,
            fillColor: '#FF0000',
            fillOpacity: 0.35,
            editable: true,
            draggable: true
 });

 var polyLine2 = [
    {lat: 32.083301785911715,lng: 34.78421688079834},
    {lat: 32.076683812735105,lng: 34.78292942047119},
    {lat: 32.079156518120385,lng: 34.79039669036865}
 ];

 // Construct the polygon.
 jsMaps.api.polygon(map,{
            paths: polyLine2,
            strokeColor: '#33D92E',
            strokeOpacity: 1.0,
            strokeWeight: 2,
            fillColor: '#33D92E',
            fillOpacity: 0.35,
            editable: true,
            draggable: true
 });

 jsMaps.api.removePolygon(map);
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
  var polygon = [
    {lat: 32.07959287095117, lng: 34.77048397064209},
    {lat: 32.084901663548315, lng: 34.771857261657715},
    {lat: 32.08395628469357, lng: 34.77966785430908},
    {lat: 32.07893834092388, lng: 34.77829456329346},
  ];

 // Construct the polygon.
 jsMaps.api.polygon(map,{
      paths: polygon,
      strokeColor: '#FF0000',
      strokeOpacity: 1.0,
      strokeWeight: 2,
      fillColor: '#FF0000',
      fillOpacity: 0.35,
      editable: true,
      draggable: true,
      polygonId: 1
 });

 var polyLine2 = [
    {lat: 32.083301785911715,lng: 34.78421688079834},
    {lat: 32.076683812735105,lng: 34.78292942047119},
    {lat: 32.079156518120385,lng: 34.79039669036865}
 ];

 // Construct the polygon.
 jsMaps.api.polygon(map,{
      paths: polyLine2,
      strokeColor: '#33D92E',
      strokeOpacity: 1.0,
      strokeWeight: 2,
      fillColor: '#33D92E',
      fillOpacity: 0.35,
      editable: true,
      draggable: true,
      polygonId: 2
 });

 jsMaps.api.removePolygon(map,[1]);
});
```

## Constructor Details ##
#### jsMaps.api.removePolygon ([[jsMaps.api.init]] map,[PolygonIds])
##### map 
An instance of [[jsMaps.api.init]].

##### PolygonIds *optional*
*(array)* An array of Polygon Ids, leaving this empty will delete all shapes on the map.