To calculate a route between two points of interest, follow these steps:

1. In your implementation of `PwMappingFragment`, invoke the `createRoute` method on the `PwBuildingMapManager` object:
    ```java
long startPOIId = ...;
long endPOIId = ...;
boolean isAccessible = ...; // True for accessible routes, false for any other routes.

mPwBuildingMapManager.createRoute(
    applicationContext, 
    startPOIId, 
    endPOIId, 
    isAccessible);
    ```

2. After you have finished with routing, you can remove it from the map by calling `clearRoutes` on the `PwBuildingMapManager` object:

    ```java
mPwBuildingMapManager.clearRoutes();
    ```