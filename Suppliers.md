> [Wiki](Home) ▸ [[API Reference]] ▸ [[Core Functions|API Reference#core-functions]] ▸ [[jsMaps.api.init]] ▸ Suppliers

## Available suppliers ##
##### native
Requires no external JavaScript libraries, but it requires a working tiles server that provides 256x256 map tiles.
```javascript
// Example using OpenStreetMap
var tiles = new jsMaps.Native.Tiles();
tiles.addTileLayer("http://{s}.tile.osm.org/{z}/{x}/{y}.png",['a','b','c'],'&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap contributors</a>.','OpenStreetMap');
```
##### google
Supported API: [Google v3](https://developers.google.com/maps/)
##### here
Requires setting an app-id and app-code before initializing the map.
```javascript
jsMaps.config.here.app_id = 'here-app-id';
jsMaps.config.here.app_code = 'here-app-code';
```
[Here Maps Home Page](https://developer.here.com/) 
##### bing
Requires an application key  before initializing the map..
```javascript
jsMaps.config.bing.key = 'your-bing-key';
```
[Bing Maps Home Page](https://msdn.microsoft.com/en-us/library/dd877180.aspx)
##### yandex
Supported API: [Yandex Maps v2.1](https://tech.yandex.com/maps/)
