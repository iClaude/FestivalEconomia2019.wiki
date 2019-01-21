**MapFragment** displays a map with event's locations.
There are some things worth mentioning about the implementation of MapFragment:
* since Fragment(s) are swapped at runtime using a NavHostFragment, I'm using a **MapView** to load the map
* the initial layout of the map is created using the **DataBinding libray** via custom binding adapters and observable fields, i.e.:
```
@BindingAdapter("mapCenter")
fun mapCenter(mapView: MapView, cameraUpdate: CameraUpdate) {
    Log.d(TAG, "binding adapter")
    mapView.getMapAsync {
        it.moveCamera(cameraUpdate)
    }
}
```
* any business logic is managed by a dedicated ViewModel, implementing the **MVVM pattern**
![](https://www.c2dh.uni.lu/sites/default/files/styles/full_width/public/field/image/capture.png?itok=REb8jh_H)
