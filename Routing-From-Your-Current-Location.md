To calculate a route between the current location and a point of interest, follow these steps:

1. In your implementation of `PwMappingFragment`, invoke `createRoute` method on `PwBuildingMapManager` object:
    ```java
long endPOIId = ...;
boolean isAccessible = ...; // true for Accessible route, false for any route.

mPwBuildingMapManager.createRoute(
    applicationContext, 
    endPOIId, 
    isAccessible);
    ```

2. After you have finished with routing, you can remove it from the map by calling `clearRoutes` on `PwBuildingMapManager` object:

    ```java
mPwBuildingMapManager.clearRoutes();
    ```
