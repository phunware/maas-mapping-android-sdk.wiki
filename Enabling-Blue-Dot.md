If you would like to display the user's current location on the map with a pulsating blue dot, follow these steps:

*. Instantiate one of the location managers that implements to the interface `PwLocationProvider`.
    > There are several different location managers provided with the SDK, each with a custom initializer that matches its configuration requirements.

    ```java
String venueGuid = ...;

final PwMseLocationProvider locationProvider = PwLocationProviderFactory.getPwMseLocationProvider(
    applicationContext,
    new PwLocationProviderConnectivityDetector(),
    venueGuid
);
    ```

*. Register the location provider with your `PwBuildingMapManager`. Upon doing so, the map view will be the delegate of the location provider.

    ```java
mPwBuildingMapManager.requestLocationUpdates(
    applicationContext, 
    locationProvider
);
    ```

*. And you have the option of receiving updates. By registering a `PwLocationListener`with your `PwBuildingMapManager`.

    ```java
mPwBuildingMapManager.setPwLocationListener(new PwLocationListener() {
    @Override
    public void onLocationUpdateFailed(PwLocationUpdateResult pwLocationUpdateResult) {
        
    }

    @Override
    public void onLocationChanged(Location location) {

    }

    @Override
    public void onStatusChanged(String s, int i, Bundle bundle) {

    }

    @Override
    public void onProviderEnabled(String s) {

    }

    @Override
    public void onProviderDisabled(String s) {

    }
});
    ```