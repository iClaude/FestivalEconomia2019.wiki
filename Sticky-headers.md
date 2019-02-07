Just like the Google IO 2018 app, **time sticky headers** are used to display the time of the event's sessions.
Sticky headers are **dynamic headers** placed on the left of the list that scroll as the user scrolls the list of sessions, displaying the time of each sessions and **grouping together** sessions with the same starting time.

The files involved are the following:
* [SessionListTimeHeaderDecoration.kt](https://goo.gl/LTmCMf): creates and manages RecyclerView.ItemDecoration used to display sticky headers displaying the time of each session
* [SessionListFragment.kt](https://goo.gl/p4avCE): add ItemDecoration (sticky headers) to the RecyclerView in the method initializeList()
* also notice the margin used in the layout of each item of the list ([item_session.xml](https://goo.gl/4BaswT)) to leave room for sticky headers

![](https://user-images.githubusercontent.com/8618582/52438051-accf7f80-2b18-11e9-9861-f99d5f39aa13.jpg)
