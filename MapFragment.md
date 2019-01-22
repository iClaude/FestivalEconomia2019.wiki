**MapFragment** displays a map with the event's locations.

MapFragment applies the **MVVM pattern**. Event's data are parsed from a JSON file using [EventDataRepository](https://github.com/iClaude/FestivalEconomia2019/blob/master/app/src/main/java/iclaude/festivaleconomia2019/model/repository/EventDataRepository.kt). The information is retrieved in a worker thread, using **Kotlin coroutines**, and exposed through LiveData variables. [MapFragment](https://github.com/iClaude/FestivalEconomia2019/blob/master/app/src/main/java/iclaude/festivaleconomia2019/ui/map/MapFragment.kt) subscribes to this observable and, when the data is fetched, asks [MapViewModel](https://github.com/iClaude/FestivalEconomia2019/blob/master/app/src/main/java/iclaude/festivaleconomia2019/ui/map/MapViewModel.kt) to prepare the information needed to load the map (calculating the center of the map, adding custom markers for each locations, etc.). MapViewModel updates the map using LiveData variables connected to the layout through the **Data Binding library.**

There are some things worth mentioning about the implementation of MapFragment:
* since Fragment(s) are swapped at runtime using a NavHostFragment, I'm using a **MapView** to load the map
* the initial layout of the map is created using the **DataBinding libray** via custom binding adapters and observable fields, i.e.:
```
/**
 * Sets the center of the map's camera. Call this every time the user selects a marker.
 */
@BindingAdapter("app:mapCenter")
fun mapCenter(mapView: MapView, event: Event<CameraUpdate>?) {
    val update = event?.getContentIfNotHandled() ?: return
    mapView.getMapAsync {
        it.animateCamera(update)
    }
}

/**
 * Adds markers to the map.
 */
@BindingAdapter("app:mapMarkers")
fun mapMarkers(mapView: MapView, event: Event<List<Location>>?) {
    val locations = event?.getContentIfNotHandled() ?: return

    mapView.getMapAsync { gMap ->
        locations.forEach { loc ->
            gMap.addMarker(
                MarkerOptions()
                    .position(LatLng(loc.lat, loc.lng))
                    .icon(BitmapDescriptorFactory.fromResource(R.drawable.marker))
            ).apply {
                title = loc.name
                tag = loc
            }


        }
    }
}
```
* data binding uses LiveData variables and a special class, [Event](         https://github.com/iClaude/FestivalEconomia2019/blob/master/app/src/main/java/iclaude/festivaleconomia2019/ui/utils/Event.kt       ), used as a wrapper for data that is exposed via a LiveData
* any business logic is managed by a dedicated ViewModel, implementing the **MVVM pattern**
* the layout uses a custom Toolbar which is basically a FrameLayout with a TextView with proper styling
```
<FrameLayout
    android:id="@+id/appbar"
    style="@style/MyAppBarStyle"
    android:background="@color/mapFragmentAppbarColor"
    android:layout_width="match_parent"
    android:layout_height="wrap_content" app:layout_constraintStart_toStartOf="parent"
    app:layout_constraintEnd_toEndOf="parent"
    app:layout_constraintTop_toTopOf="parent">

    <TextView
        android:id="@+id/title"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_gravity="center"
        android:gravity="center"
        android:minHeight="?actionBarSize"
        android:text="@string/title_map"
        android:textAppearance="@style/ToolbarTitleStyle"/>

</FrameLayout>
```
```
<!-- Appbar style. -->
<style name="MyAppBarStyle" parent="@style/Widget.Design.AppBarLayout">
    <item name="android:background">@color/statusBarColor</item>
    <item name="android:elevation">8dp</item>
    <item name="android:orientation">vertical</item>
</style>

<!-- Toolbar style. -->
<style name="ToolbarTitleStyle" parent="@style/TextAppearance.Widget.AppCompat.Toolbar.Title">
    <item name="android:fontFamily">@font/google_sans</item>
</style>
```
![](https://www.c2dh.uni.lu/sites/default/files/styles/full_width/public/field/image/capture.png?itok=REb8jh_H)
