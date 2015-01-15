You can add custom markers to `PwMap` that can be configured to your specifications and displayed alongside building markers by using the steps below.

Create a `PwMarkerOptions` object and provide the necessary values. Then, add the custom marker options object to PwMap.

In your `PwMappingFragment` implementation: 
```java
final LatLng position = ...;
final String title = ...;
final String snippet = ...;
final BitmapDescriptor defaultIcon = ...;
final boolean visible = ...;
final float anchorU = ...;
final float anchorV = ...;
final String iconImageURL = ...;
final float minZoomLevel = ...;
final long floorId = ...;
final long pointId = ...;

// Add icon marks.
final PwMarkerOptions markerOptions = new PwMarkerOptions()
    .position(position)
    .title(title)
    .snippet(snippet)
    .icon(defaultIcon)
    .visible(visible)
    .anchor(anchorU, anchorV)
    .imageURL(iconImageURL)
    .minMarkerZoomLevel(minZoomLevel)
    .floorId(floorId)
    .pointId(pointId)
    ;

// Creates PwMarker.
mPwMap.addMarker(markerOptions);
```