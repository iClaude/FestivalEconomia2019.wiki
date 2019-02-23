To filter sessions by topic, type of session and favorite events, I added a **BottomSheet** that appears when tapping the dedicated green button. The BottomSheet looks like this:

![](https://user-images.githubusercontent.com/8618582/53290730-852f1700-37a8-11e9-8dbb-da6de954add5.png)

When a filter is applied and the BottomSheet is collapsed, a list of the selected tags appears at the bottom of the screen:

![](https://user-images.githubusercontent.com/8618582/53290731-86604400-37a8-11e9-8f22-e0002684baaf.png)

Since filters are tightly connected to the list of sessions, I managed filtering data and BottomSheet state inside **SessionListViewModel class**.
Some of the methods worth mentioning are:
* **data binding** with included layouts and custom binding adapters for displaying data, attaching listeners and adding views to the layout
* LiveData and **observable fields** to automatically update the UI when data in the view model changes
* Kotlin extension functions for filtering data

I also added a fade-in/fade-out animation to the BottomSheet's title and an elevation animation when the scrolling view Y offset changes.
