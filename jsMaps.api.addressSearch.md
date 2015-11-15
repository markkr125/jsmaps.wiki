> [Wiki](Home) ▸ [[API Reference]] ▸ [[Static API|API Reference#static-api]] ▸ **jsMaps.api.addressSearch**

# jsMaps.api.addressSearch #
Use the mapping supplier's geocoding API to turn an address into map coordinates.
##### Example:
```javascript
jsMaps.loader(function (){
   jsMaps.api.addressSearch('google','Eiffel Tower, Avenue Anatole France, Paris, France',function (data){
     console.log(data);
   });
});
```

##### Returned data Example:
```javascript
{
  "results": [
    {
      "address": "Eiffel Tower, 5 Avenue Anatole France, 75007 Paris, France",
      "result_type": [
        "premise"
      ],
      "partial": false,
      "geometry": {
        "location": {
          "lat": 48.8582606,
          "lng": 2.2945071000000326
        },
        "view_port": {
          "getTopLeft": {
            "lat": 48.8596096302915,
            "lng": 2.295856030291475
          },
          "getBottomRight": {
            "lat": 48.8569116697085,
            "lng": 2.293158069708511
          },
          "location_type": "ROOFTOP"
        }
      }
    }
  ]
}
```
## Constructor Details ##
#### jsMaps.api.addressSearch(supplier,address,callback)
##### supplier
*(string)* Mapping supplier to use, [[available values|Suppliers]]. The "native" backend has no static map api.
##### address
*(string)* Free text string to search.
##### callback
*(function)* Callback function that will be called when the geocoding results are ready. It will receive a parameter with a object containing the results. 
## Response Object ##
### results ###
An array of multiple geocoder results.

##### _address_
*(string)* The address as the mapping suppliers understood it.

##### _result_type_
*(string)* The address type, based on the list from [Google's geocoder API](https://developers.google.com/maps/documentation/geocoding/intro#Types), using similar types names. Other mapping suppliers are mapped to these types.
Available types: 
* **street_address -** indicates a precise street address.
* **route -** indicates a named route (such as "US 101").
* **intersection -** indicates a major intersection, usually of two major roads.
* **political -** indicates a political entity. Usually, this type indicates a polygon of some civil administration.
* **country -** indicates the national political entity, and is typically the highest order type returned by the Geocoder.
* **administrative_area_level_1 -** indicates a first-order civil entity below the country level. Within the United States, these administrative levels are states. Not all nations exhibit these administrative levels.
* **administrative_area_level_2 -** indicates a second-order civil entity below the country level. Within the United States, these administrative levels are counties. Not all nations exhibit these administrative levels.
* **administrative_area_level_3 -** indicates a third-order civil entity below the country level. This type indicates a minor civil division. Not all nations exhibit these administrative levels.
* **administrative_area_level_4 -** indicates a fourth-order civil entity below the country level. This type indicates a minor civil division. Not all nations exhibit these administrative levels.
* **administrative_area_level_5 -** indicates a fifth-order civil entity below the country level. This type indicates a minor civil division. Not all nations exhibit these administrative levels.
* **colloquial_area -** indicates a commonly-used alternative name for the entity.
* **locality -** indicates an incorporated city or town political entity.
* **ward -** indicates a specific type of Japanese locality, to facilitate distinction between multiple locality components within a Japanese address.
* **sublocality -** indicates a first-order civil entity below a locality. For some locations may receive one of the additional types: sublocality_level_1 to sublocality_level_5. Each sublocality level is a civil entity. Larger numbers indicate a smaller geographic area.
* **neighborhood -** indicates a named neighborhood
* **premise -** indicates a named location, usually a building or collection of buildings with a common name
* **subpremise -** indicates a first-order entity below a named location, usually a singular building within a collection of buildings with a common name.
* **postal_code -** indicates a postal code as used to address postal mail within the country.
* **natural_feature -** indicates a prominent natural feature.
* **airport -** indicates an airport.
* **park -** indicates a named park.
* **point_of_interest -** indicates a named point of interest. Typically, these "POI"s are prominent local entities that don't easily fit in another category, such as "Empire State Building" or "Statue of Liberty."

##### _partial_
*(boolean)* Indicates that the geocoder did not return an exact match for the original request, though it was able to match part of the requested address.

##### _[[geometry|jsMaps.api.addressSearch#geometry-1]]_
*(object)* Contains the geographic details about the results including the coordinates and the rectangle geographical area for this result.

### geometry ###
##### _location_
*(object)* The result location on the map, uses the following format:
```javascript
{lat: float,lng: float}
``` 
##### _[[view_port|jsMaps.api.addressSearch#view_port-1]]_
*(object)* Contains the rectangle geographical area.

### view_port ###
##### _getTopLeft_
*(object)* The top-left corner of the rectangular area, uses the following format:
```javascript
{lat: float,lng: float}
``` 
##### _getBottomRight_
*(object)* The bottom-right corner of the rectangular area, uses the following format:
```javascript
{lat: float,lng: float}
``` 
##### _location_type_
*(string)* One or more location types, separated by a pipe (|). Based on the list from [Google's geocoder API](https://developers.google.com/maps/documentation/geocoding/intro#ReverseGeocoding)
Available types:
* **ROOFTOP** restricts the results to addresses for which we have location information accurate down to street address precision.
* **RANGE_INTERPOLATED** restricts the results to those that reflect an approximation (usually on a road) interpolated between two precise points (such as intersections). An interpolated range generally indicates that rooftop geocodes are unavailable for a street address.
* **GEOMETRIC_CENTER**restricts the results to geometric centers of a location such as a polyline (for example, a street) or polygon (region).
* **APPROXIMATE** restricts the results to those that are characterized as approximate.


