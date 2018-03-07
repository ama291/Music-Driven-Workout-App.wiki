# Login

# Fitness Test

* If there are no exercises in the database for a given combination of category and equipment, then an empty list is returned on the next page and the user must go back to restart.
* The app will crash at the Test Exercise page on the simulator since it is not receiving motion data.
* The fitness test and calibration timers don't work for the fitness test on the simulator.
* The Python backend function assumes that the user selects a non-empty list of tracked exercises, and we realized this too late to fix it. Since we need to allow the user to select no tracked exercises their first time using the app, we fixed this by hard-coding that a certain exercise (id = 144) would be chosen if they don’t choose any tracked exercises.
* Loading the Checkpoint page is really slow.
* We don't yet have a text description of the app.

# Goals and Themes
* As we mentioned in the Final Design Document, the user may have to refresh the page/hit the "Add" button more than once in order to see new goals/themes added to the "My Goals"/"Themes" pages, and similarly may need to refresh the page in order to see goals/themes removed from the main pages and hit the "Delete" button more than once; they can easily do this by navigating away from the "My Goals"/"Themes" pages and then going back.
* The number of workouts the user can assign to themes does not actually limit the number of workouts the user can use the theme for.
* On some devices the keyboard may not close after typing the theme or goal name. You can test goals and themes on the simulator if this is the case. 
* Add Theme will crash if the user attempts to add a theme after ending a workout.

# Working Out
* You can only work out once per login sessions. This is due to Spotify API usage restrictions.
* The workout will always be started with the last theme on the list, or "Any" if there are no themes on the list. This was a very last-minute bug that we didn't have time to fix. You can test how it works for different themes by adding and removing themes.