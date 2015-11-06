> [Wiki](Home) ▸ [[API Reference]] ▸ [[Events|API Reference#events]] ▸ [[jsMaps.api.attach_event]] ▸ **jsMaps.Event**

# jsMaps.Event #
This object is returned on the first parameter of an event call back function.
##### Example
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

  // Alert mouse coordinates on click
  jsMaps.api.attach_event(map,'click',function(event) {
     alert(event.getCursorPosition());
  });
});
```
## Methods
#### getCursorPosition() : {lat: float, lng: float}
Return the map cursor latitude and longitude.
#### stopPropagation()
Prevents further propagation of the current event.
#### getEventName() : (string)
Returns the current event name.

## Properties
#### eventObject
The browser or mapping backend event object.
#### eventName
Current event name.
#### container
Map object that this event is triggered on.