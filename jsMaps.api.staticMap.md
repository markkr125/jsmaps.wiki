> [Wiki](Home) ▸ [[API Reference]] ▸ [[Core Functions|API Reference#static-api]] ▸ **jsMaps.api.staticMap**

# jsMaps.api.staticMap #
Generates a link to a static map image.

##### Example:
```javascript
jsMaps.loader(function (){
        // polyline path
        var paths = [
            {lat: 51.509407,lng: -0.130628},
            {lat:51.509476,lng: -0.130142},
            {lat:51.509771,lng: -0.130153},
            {lat:51.509678,lng: -0.130839},
            {lat:51.509875,lng: -0.130563}
        ];
        
        var path = jsMaps.staticMapPath('green', 5, paths, 'green');
        
        // array of static markers
        var markers = [
            jsMaps.staticMapMarker('blue','A', 51.509407,-0.130628),
            jsMaps.staticMapMarker('brown','B',51.509407,-0.130142),
            jsMaps.staticMapMarker('yellow','C',51.509771,-0.130153),
            jsMaps.staticMapMarker('orange','D',51.509678,-0.130839),
            jsMaps.staticMapMarker('red','E',51.509875, -0.130563)
        ];
        
        // Generates the static map link using google
        var mapLink = jsMaps.api.staticMap('google', {
            center: {lat: 51.509875, lng:  -0.130628},
            zoom: 18,
            size: {width: 400, height: 389}
        },markers, path);
        
        // print the map link to the console
        console.log(mapLink);
});
```
## Constructor Details ##
#### jsMaps.api.staticMap (supplier,options,markers,path)
##### supplier
*(string)* Mapping supplier to use, [[available values|Suppliers]]. The "native" backend has no static map api.
##### options
API Options, as documented [bellow](#options-1).
##### markers 
*(array)* An array of [[jsMaps.staticMapMarker]].
##### path 
*(object)* An instance [[jsMaps.staticMapPath]].
## Options
#### center
*(object)* Map center, accepts the following format: 
```javascript
{lat: float,lng: float}
``` 
#### zoom
*(int)* Map zoom level.
#### size
*(object)* Map size in pixels.
```javascript
{width: int,height: int}
``` 
#### maptype
*(string)* Map layer that will be used. Content and quality depends on the supplier used. Supported types are 'roadmap','satellite' and 'terrain'.
