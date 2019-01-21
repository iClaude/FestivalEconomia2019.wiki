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
