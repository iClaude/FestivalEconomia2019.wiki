For this app I'm using [Firebase Firestore](https://firebase.google.com/docs/firestore/) as a backend.
The choice was made for the following reasons:
* Firestore supports **realtime updates**: although the main database is mostly static, there are some data that chould change at the last time. Having realtime updates avoids the need of updating the entire app every time. In addition to that, users should be able to star their favorite sessions and partecipate in discussions with the other users on the different topics. This feature is supported by Firestore
* Firestore offers **offline support**: Cloud Firestore caches data that your app is actively using, so the app can write, read, listen to, and query data even if the device is offline. When the device comes back online, Cloud Firestore synchronizes any local changes back to Cloud Firestore.
* The way client app read data from Firestore is through listeners that get called with updates to data as it's written. This allows you to easily keep your app's UI fresh with the latest data. It turns out that this model of listening to database changes works really well **Android Architecture Components and MVVM pattern**, as explained in this [Firebase Blog post](https://firebase.googleblog.com/2017/12/using-android-architecture-components.html).

![](https://cdn-images-1.medium.com/max/1600/1*a2Da_CQHUsSKTCTRI2tYhQ.png)
