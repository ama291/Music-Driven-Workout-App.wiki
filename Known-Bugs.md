# Login

* This isn't necessarily a bug, but it should be reiterated that you must login with a Spotify Premium account if you want playback to work during workouts.
* When filling out the "Create User" page, you must input valid, positive integers for Height, Weight, and Year.

# Workouts

* Workout selection page does not resize for list of categories versus list of muscle groups.
* Applying themes to a workout
  - There is a picker for selecting themes to apply to the workout, but it is taking the last index instead of the one selected. This was a very last-minute bug that we didn't have time to fix. You can test how it works for different themes by adding and removing themes.
  - This is not necessarily a bug, but Spotify recommendations are pulled on an exercise by exercise basis, with the same themes applied to each exercise. So if exercises have similar BPMs and are using the same themes, they are likely to get similar songs. We were focusing on functionality first before creating a more advanced algorithm.
* Again, not a bug but something worthy to note, the filters you choose may not yield any exercises from the database resulting in an empty workout. In that case, press the back button and try a new set of filters.
* After you quit/complete a single workout, the workout button on the main menu is hidden until you close and restart the app, since we couldn't figure out how to share the Spotify player across multiple workouts. This is intentional.
* Going to add a theme after quitting/completing a workout causes the app to crash, likely because both rely on Spotify functionality.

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
* In the Add Theme scene, the app will crash if a user taps on the Spotify Search Bar then hits Go without entering anything. If they just hit Go on a blank query without tapping on the Spotify Search Bar, then it should operate fine. If they type anything into the Search Bar before hitting Go, it should operate fine.