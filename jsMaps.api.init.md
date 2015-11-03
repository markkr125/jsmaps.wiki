> [Wiki](Home) ▸ [[API Reference]] ▸ **jsMaps.api.init**

##### *** Work in progress *** #####
# jsMaps.api.init #
Creates a new map inside of the given HTML container, which is typically a DIV element.

## Constructor Details ##
##### jsMaps.api.init (HTMLElement|Selector id, options, additional_options) #####
###### Parameters: ######
| Name        | Description           |
| ------------|:-------------|
| HTMLElement&#124;Selector id      | Html element or a selector of an element into which the map will be generated| 
| options      | API Options, as documented bellow      | 
| additional_options | Backend specific options, see bellow | 


## Options
* [center](jsMaps.api.init#Options) - Set the map center, mandatory for most backends.
* [zoom](jsMaps.api.init#Options) - Set the map zoom level, mandatory for most backends.
* [mouse_scroll](jsMaps.api.init#Options) - Toggle mouse scroll state.
* [zoom_control](jsMaps.api.init#Options) - Show/hide zoom ui.
* [scale_control](jsMaps.api.init#Options) - Show/hide scale bar.
* [map_type](jsMaps.api.init#Options) - Show/hide map type selection menu.
* [street_view](jsMaps.api.init#Options) - Toggle mouse scroll state, has limited backend supported.

## Methods
* [getCenter](jsMaps.api.init#Methods.getCenter) - Get the current map center.
* [setCenter](jsMaps.api.init#Methods.setCenter) - Update the map center.
* [getBounds](jsMaps.api.init#Methods.getBounds) - Get the current map bounds
* [getZoom](jsMaps.api.init#Methods.getZoom) - Get the current map zoom level.
* [setZoom](jsMaps.api.init#Methods.setZoom) - Update the map zoom level.
* [fitBounds](jsMaps.api.init#Methods.fitBounds) - Sets the map to contain the given bounds.

## Properties
* [object](jsMaps.api.init#Properties.object) - Contains the backed's raw object, for example google's own class that is used this mapping api.

## Events
* [bounds_changed](jsMaps.api.init#Events.bounds_changed) - This event is fired when the map bounds have changed.
* [center_changed](jsMaps.api.init#Events.center_changed) - This event is fired when the map center changes.
* [click](jsMaps.api.init#Events.click) - This event is fired when the user clicks on the map.
* [dblclick](jsMaps.api.init#Events.dblclick) - This event is fired when the user double-clicks on the map.
* [drag](jsMaps.api.init#Events.drag) - This event is repeatedly fired while the user drags the map.
* [dragend](jsMaps.api.init#Events.dragend) - This event is fired when the user stops dragging the map.
* [idle](jsMaps.api.init#Events.idle) - This event is fired when the map becomes idle after dragging or zooming.
* [dragstart](jsMaps.api.init#Events.dragstart) - This event is fired when the user starts dragging the map.
* [maptypeid_changed](jsMaps.api.init#Events.maptypeid_changed) - This event is fired when the map type changes.
* [mousemove](jsMaps.api.init#Events.mousemove) - This event is fired whenever the user's mouse moves over the map container.
* [mouseout](jsMaps.api.init#Events.mouseout) - This event is fired when the user's mouse exits the map container.
* [mouseover](jsMaps.api.init#Events.mouseover) - This event is fired when the user's mouse enters the map container.
* [rightclick](jsMaps.api.init#Events.rightclick) - This event is fired when the DOM contextmenu event is fired on the map container.
* [tilesloaded](jsMaps.api.init#Events.tilesloaded) - This event is fired when the visible tiles have finished loading.
* [tilt_changed](jsMaps.api.init#Events.tilt_changed) - 
This event is fired when the map tilt changes.
* [zoom_changed](jsMaps.api.init#Events.zoom_changed) - This event is fired when the map zoom level changes.
* [mouseup](jsMaps.api.init#Events.mouseup) - This event is fired when the user releases the mouse button on the map.
* [mousedown](jsMaps.api.init#Events.mousedown) - This event is fired when the user pushes the mouse button on the map.