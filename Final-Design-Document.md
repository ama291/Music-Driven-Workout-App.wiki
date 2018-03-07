# **Workouts**

### What is implemented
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

### What is not implemented
* Though the backend was complete for maintaining a user’s workout history (i.e. saved and in progress workouts), we did not have sufficient time to incorporate this into the front end. This means a user is not able to leave a workout incomplete or save a workout. 
* This is implemented, but not fully complete: currently a user can only do one workout (after quitting/completing the workout the workout button will be hidden), this is because there can only be one Spotify player in the app, and we haven’t yet figured out how to share that player across multiple workouts.
* In our very first submission, we mentioned having warm up, main, and cool down phases as well as potentially repeated sets in the workout. We elected to not include these components, deciding that it was sufficient to provide just the main workout. 
* Note: you can read about our known bugs to see what was implemented but not fully debugged

### Non-proposed functionality
* We did not introduce any non-proposed functionality.

### Who did what
* Manasvi and Larissa
  - added necessary columns to the exercises table in the database (duration range, increment, rpm, and bpm)
* Manasvi
  - wrote the unit tests for the Workout class
  - wrote the getBPM function in the Workout class 
  - wrote the acceptance tests for milestone 3b
  - wrote the unit tests for milestone 4a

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

# **Fitness Test**

### What Is Implemented
In this iteration, we finished implementing a back end for the calibration feature, and implemented a front end for both calibration and fitness test. In calibrating an exercise, a user does the exercise for 60 seconds at the rate at which they would like to work out at. If they choose to save this rate, then it is used as the exact frequency for determining workout recommendations. In the fitness test, a user does the exercise for 60 seconds as fast as they can. This allows a user to push themselves and see improvements over time on exercises which they are tracking. Each fitness test, they are given options to test on exercises that they are tracking, and additional exercises are recommended from the category of their choice. When the user is working out, a rate for each exercised is used to determine the tempo of music to be recommended, determined by the following algorithm:

1. If the user has a calibration saved for this exercise, then this rate is used.
2. If not, if the user has fitness tests for this exercise, then these times are used, scaled by a factor (around 80%) to account for how they may be pushing themselves harder in a 60 second fitness test than they want to be in the entire duration of a workout.
3. If not, if there are calibration or fitness test results for other users for this exercise in the database, then a weighted average of these is used to determine the rate, again with a scale for the fitness test.
4. There is a default value for each exercise in the database, chose by Larissa and Manasvi based on external research. This is used if there are no saved test results for a given exercise.
A multiple of this rate is then passed to the spotify API to determine the rate of the workout.

### What Is Not Implemented
We didn't implement a display for previous tracked exercises. This is a mostly aesthetic feature that we didn't have time to get to. Additionally, at one point we were considering using heart rate data to reward the user if they are in their target heart range during a cardio workout. This would have been a fairly involved feature, and we didn't have time to get to it.

### Non-proposed Functionality
Calibration was not a part of the original proposal. We decided to add it, because it is easier to implement from the front end, so it gave us a place to start. And since this time is used exactly for recommending songs, you can get a more accurate sense of how good our music recommendations are for acceptance tests.

### Who Did What
Lucy and Gregory were working on this feature. In the first iteration, Lucy worked on implementing routes for selecting a fitness test and tracking and un-tracking exercises, while Gregory developed the algorithm that determines frequency of the exercise from the motion sensing data. In the beginning of the second iteration, Lucy added back end functionality for the Calibration feature, and Gregory improved the frequency detection algorithm. The second week of this iteration, we worked together to complete the front end for the calibration and fitness test features.


# **Goals, Themes, Competitions**

### What is implemented 

We implemented most of the functionality we planned on, minus competitions, and with the addition of Spotify integration. Users can view their current goals and themes by going to the "Goals" and "Themes" pages from the main menu. They can also go to the "Add Goal" and "Add Theme" pages to add goals and themes, and select specific goals and themes to remove. To add a theme, users can enter a query in the search bar on the "Add Theme" page that uses the Spotify API to find relevant artists. 

### What is not implemented

We did not implement competitions. This feature was lower priority since it is not required for the integration of the main features of the app. The most important part of our work was themes, since it is necessary integration with workouts, so we wanted to focus on connecting themes with the Spotify API. 

Association of goals with specific muscle groups and categories was also not implemented on the front end, and the number of workouts associated with a theme does not actually limit the number of workouts the theme can be used for.  

We worked closely with the Workouts and Frontend teams to add Spotify functionality to the app, creating the login screen and connecting it to API calls so that the user can login with Spotify only rather than having to login with Spotify and then enter a username and password that is associated with the app's database as well. We worked on initializing the player, and playing, pausing, and switching tracks in the app.

### Non-proposed functionality
* We did not introduce any non-proposed functionality.

### Who Did What

Both Julia and Jessica worked on implementing backend functionality, as described in previous documentation.

Julia worked on the Goals/Themes UIs, ensuring that users could see their current goals/themes as they are in the database in the main "Goals"/"Themes pages, and smooth navigation between those pages, add goal/theme pages, and the main menu. She also worked on the app's login process and using the Spotify iOS SDK so that users can login to Spotify and either go through the "Create User" process or proceed to the main menu depending on whether or not their Spotify username is connected to an existing user in the database. She also worked with the Spotify iOS SDK to enable and control Spotify playback in the iOS app during a workout (play, pause, skip) and on querying the Spotify API when searching for artists to add to themes, and generating the results in a usable format.

Jessica worked on the UI for Themes (ThemesMenuViewController, ThemesAddViewController, ThemesViewController) and the UI for Goals (GoalsMenuViewContoller, GoalsAddViewController, GoalViewController) to allow a user to navigate between their list of current themes/goals in the database. She also worked on connecting the Add/Remove Goals and Themes API functionality to the iOS app and worked on writing API calls for Goals and Themes. 

# **Front End & Infrastructure**
### Implemented
The app. Created an aesthetic, easy-to-use interface for:
* Login Screen
* Workouts
* Fitness Tests and Calibration Exercises
* Goals and Themes

### Workflow
1. Learn Swift and XCode
2. Create the <a href=https://docs.google.com/drawings/d/1D-Ky7AeJO76EZFbQIF8An-GPB5pjLO9zqRpSkIncV6Q/edit>Design Blueprint</a>
3. Create all of the Storyboards and Scenes
4. Parallelize the workflow
  - XCode has an annoying feature where you can't merge storyboard changes. In order to make it so that multiple people could develop the App at the same time, it was necessary for us to divide our single Storyboard up into separate Storyboards, each representing one "flow" through the app.
  - We followed this <a href=https://www.newventuresoftware.com/blog/organizing-xcode-projects-using-multiple-storyboards> Helpful Tutorial </a>
5. Code/Implement

### Challenges
* Making API Calls in Swift
* Parsing JSON in Swift
* Dynamically Filling Tables
* Spotify Implementation

### Not Implemented
* Saved Workouts
  - There was not enough time for us to reliably implement the user interface for saving and resuming saved workouts
* Profile
  - There was an initial proposal to have a scene that displayed all of the user's information including total workouts completed, their Spotify ID, their username, etc... This feature was rather low priority on our implementation list as it was not a crucial feature for the app. 

### Who did what
The Front End was mainly managed by Alex and Chris with a lot of coding help from the other subgroups.
* Chris
  - File structure of .storyboard, .swift, and image files in the XCode IDE
  - Separation of Storyboards to enable parallel workflow.
  - Creation of the Global class which allows for easy passing of global variables and methods throughout all the scenes
  - Wrote a lot of the code for WorkSummaryViewController
  - Managed segues and storyboard projections
* Alex
  - Server configuration
  - Set up Python Virtualenv and shell scripts for running the project
  - Created the Flask API and set up multi-thread workers using Gunicorn and Nginx
  - Set up the SQLite database and created the API for queries
  - Set up Jenkins for continuous integration and database backups
  - Front end API HTTP requests, JSON parsing, View data sharing, and the displaying of data in the UI, with a focus on the Workouts scenes
  - Wrote a lot of the code for WorkSelectionViewController and WorkExerciseViewController