To calculate a route between two points of interest, follow these steps:

1. In your implementation of `PwMappingFragment`, invoke `createRoute` method on `PwBuildingMapManager` object:
    ```java
long startPOIId = ...;
long endPOIId = ...;
boolean isAccessible = ...; // true for Accessible route, false for any route.

mPwBuildingMapManager.createRoute(
    applicationContext, 
    startPOIId, 
    endPOIId, 
    isAccessible);
    ```

2. After you have finished with routing, you can remove it from the map by calling `clearRoutes` on `PwBuildingMapManager` object:

    ```java
mPwBuildingMapManager.clearRoutes();
    ```
