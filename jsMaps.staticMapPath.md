> [Wiki](Home) ▸ [[API Reference]] ▸ [[Static API|API Reference#static-api]] ▸ [[jsMaps.api.staticMap]] ▸ **jsMaps.api.staticMapPath**

# jsMaps.api.staticMapPath #
An object that holds the path of coordinates and the path configuration for a shape on a static map.
##### Example:
```javascript
        var paths = [
            {lat: 51.509407,lng: -0.130628},
            {lat:51.509476,lng: -0.130142},
            {lat:51.509771,lng: -0.130153},
            {lat:51.509678,lng: -0.130839},
            {lat:51.509875,lng: -0.130563}
        ];

        var path = jsMaps.staticMapPath('green', 5, paths, 'green');
```
## Constructor Details ##
#### jsMaps.api.staticMapPath (color, weight,path, fillColor)
##### color
*(string)* Stroke color, can use any hex color or one of the predefined colors:
* black (#000000)
* brown (#A52A2A)
* green (#008000)
* purple (#800080)
* yellow (#FFFF00)
* blue (#0000FF)
* gray (#808080)
* orange (#FFA500)
* red (#FF0000)
* white (#FFFFFF)

##### weight
*(int)* The stroke width in pixels

##### path
*(array)* The ordered sequence of coordinates of the shape. 
##### fillColor
*(string)* You you are drawing a polygon, the this will be the color. Not all suppliers support this option.