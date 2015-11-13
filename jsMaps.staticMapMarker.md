> [Wiki](Home) ▸ [[API Reference]] ▸ [[Static API|API Reference#static-api]] ▸ [[jsMaps.api.staticMap]] ▸ **jsMaps.api.staticMapMarker**

# jsMaps.api.staticMapMarker #
A static marker generated on a static map image, this is not the [[interactive map marker|jsMaps.api.marker]].

##### Example:
```javascript
jsMaps.staticMapMarker('blue','A', 51.509407,-0.130628)
```
## Constructor Details ##
#### jsMaps.api.staticMapMarker (color,label, lat, lng)
##### color
*(string)* Marker color, can use any hex color or one of the predefined colors:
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

###### Please note: Not all suppliers support drawing markers on a static map, and also not all suppliers support custom map colors.
##### label
*(string)* Label displayed inside the marker, not supported by some suppliers.
##### lat
*(float)* Marker latitude position.
##### lng
*(float)* Marker longitude position.