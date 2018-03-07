# **Workouts**

## What is implemented
* All of the backend was completed for workouts, including
  - Getting a workout based on a set of filters, with songs paired to each exercise based on bpm (which is mapped from rpm) and a set of recommendation seeds (from themes or Spotify workout category playlists)
  - Starting a new workout or a saved workout (i.e. adding the workout to the user’s in progress workouts)
  - Pausing a workout (i.e. updating the current exercise of the in progress workout)
  - Quitting a workout (i.e. removing the workout from the user’s in progress workouts)
  - Saving a workout (i.e. adding the workout to the user’s in progress workouts)
  - Un-saving a workout (i.e. removing the workout to the user’s in progress workouts)
  - Getting in progress workouts
  - Getting saved workouts
* Integration with other components
  - Themes can be applied to a workout, affecting music recommendation
  - If a user has tested on an exercise or set a specific rpm for that exercise, that is used instead of the suggested rpm in the exercises table
* These features were implemented in the workout.py and user.py classes in the Scripts folder. Workout generation and music recommendation using the Spotify Web API via the spotipy Python package can all be found in the Workout class. The driver.py file represents the next level on top of these functions, using the effects of these functions to update the database or manipulating the return values of these functions into something usable by the API (for example turning the result into a json string). The top level of the backend is then in server.py, parsing and providing inputs to these driver functions, and return the results back to the app. Relevant unit tests were written for the functions in all of these files.
* The following front end features have been implemented for workouts:
  - Selecting the various filters for a workout, and getting a workout based on those filters
  - Displaying a summary of the generated workout, namely an ordered list of exercises and songs in the workout
  - Going through the workout one exercise at a time, with detailed information about the current exercise displayed on the page (including name, image, equipment required, rpm, current song, time remaining)
  - Playing the accompanying recommended music alongside the exercise, using the SPTAudioStreamingController from the Spotify iOS SDK
  - Pausing/playing the current song and exercise or skipping to the next exercise and its accompanying set of songs
  - Quitting or completing a workout and returning to the main menu
* Note: more detailed notes about the front end for workouts can be found in the README page in the Wiki

## What is not implemented
* Though the backend was complete for maintaining a user’s workout history (i.e. saved and in progress workouts), we did not have sufficient time to incorporate this into the front end. This means a user is not able to leave a workout incomplete or save a workout. 
* This is implemented, but not fully complete: currently a user can only do one workout per login session (after quitting/completing the workout the workout button will be hidden), this is because there can only be one Spotify player in the app, and we haven’t yet figured out how to share that player across multiple workouts.
* Lastly, the front end for themes was completed at such a time that we were not able integrate applying themes when selecting a workout.
* In our very first submission, we mentioned having warm up, main, and cool down phases as well as potentially repeated sets in the workout. We elected to not include these components, deciding that it was sufficient to provide just the main workout. 

## Non-proposed functionality
* We did not introduce any non-proposed functionality.

## Who did what
* Manasvi and Larissa
  - added necessary columns to the exercises table in the database (duration range, increment, rpm, and bpm)
* Manasvi
  - wrote the unit tests for the Workout class
  - wrote the getBPM function in the Workout class
  - wrote the acceptance tests for milestone 3b
* Larissa 
  - wrote the unit tests for the workout-related functions in the User class and in driver.py
  - implemented all workout-related functions in the User class, all workout-related functions in driver.py, and all functions in the Workout class (including workout generation and music recommendation algorithms) except for getBPM
  - handled all of Spotify recommendation, working with the spotipy Python package
  - provided the front end team with a detailed UI design for workouts
  - set up the backend for getting a user’s information based on their Spotify username and completing the onboarding process for a new user
  - together, Larissa and Julia (from the goals and themes group) worked on the front end for the login and onboarding process, with Julia specifically handling Spotify authentication
  - worked with the Spotify iOS SDK to enable and control Spotify playback in the iOS app during a workout (play, pause, queue, skip)
  - added finishing touches to the WorkExerciseViewController
  - handled most of the documentation for workouts

# **Goals, Themes, Competitions**

### What is implemented 

We implemented most of the functionality we planned on, minus competitions, and with the addition of Spotify integration. Users can view their current goals and themes by going to the "Goals" and "Themes" pages from the main menu. They can also go to the "Add Goal" and "Add Theme" pages to add goals and themes, and select specific goals and themes to remove. To add a theme, users can enter a query in the search bar on the "Add Theme" page that uses the Spotify API to find relevant artists. 

### What is not implemented

We have the backend functionality for viewing, adding and deleting goals, themes, and competitions, created API routes for viewing, adding and removing goals and themes that interact with the database, and goals and themes functionality into the iOS application so users can view, add, and delete their current goals and themes. 

We did not implement competitions in the application, since it was low priority from the beginning, and there were higher priority tasks (i.e. Spotify integration was prioritized above competitions). Association of goals with specific muscle groups and categories was also not implemented, and the number of workouts associated with a theme does not actually limit the number of workouts the theme can be used for.  

We worked closely with the Workouts and Frontend teams to add Spotify functionality to the app, creating the login screen and connecting it to API calls so that the user can login with Spotify only rather than having to login with Spotify and then enter a username and password that is associated with the app's database as well. We worked on initializing the player, and playing, pausing, and switching tracks in the app.

## Non-proposed functionality
* We did not introduce any non-proposed functionality.

### Who Did What

Both Julia and Jessica worked on implementing backend functionality, as described in previous documentation.

Julia worked on the Goals/Themes UIs, ensuring that users could see their current goals/themes as they are in the database in the main "Goals"/"Themes pages, and smooth navigation between those pages, add goal/theme pages, and the main menu. She also worked on the app's login process and using the Spotify iOS SDK so that users can login to Spotify and either go through the "Create User" process or proceed to the main menu depending on whether or not their Spotify username is connected to an existing user in the database. She also worked with the Spotify iOS SDK to enable and control Spotify playback in the iOS app during a workout (play, pause, skip) and on querying the Spotify API when searching for artists to add to themes, and generating the results in a usable format.

Jessica worked on the UI for Themes (ThemesMenuViewController, ThemesAddViewController, ThemesViewController) and the UI for Goals (GoalsMenuViewContoller, GoalsAddViewController, GoalViewController) to allow a user to navigate between their list of current themes/goals in the database. She also worked on connecting the Add/Remove Goals and Themes API functionality to the iOS app and worked on writing API calls for Goals and Themes. 