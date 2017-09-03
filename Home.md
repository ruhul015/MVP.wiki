# What & Why is MVP?
MVP an architecture that provides code reusability and testability and help to work within a team those are being needed to follow any architecture for code readability.

/Users/mdruhulamin/Downloads/mvp.png

# MVP application is divided into three parts
* Model
* View
* Presenter

### Model
* handles the data part of the application.
* interact directly with Presenter by providing or getting data to or from presenter (vice versa).

### View
* handles the presentation of the layout only responsibility is to draw ui with data as per the instructions provided by Presenter. Activities, fragment, dialogs, custom views are the view part of the application.

### Presenter
* each view has a presenter.
* acts as an instructor to the View.
* bridge between model and view as they do not interact each other directly.


# MVP's rules for implementation at below,
* View, only responsible for layouting/drawing UI as instructed by the Presenter.
* View delegates all the user interactions to its Presenter.
* View never communicates with Model directly.
* Presenter is responsible for delegating View’s requirements to Model and instructing View with actions for specific events.
* Model is responsible for uploading/fetching the data to/from server, database and file system.



### Learning Resources,
* https://blog.mindorks.com/essential-guide-for-designing-your-android-app-architecture-mvp-part-1-74efaf1cda40
