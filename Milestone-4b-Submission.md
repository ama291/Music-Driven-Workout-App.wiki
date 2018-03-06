# How The Application Works
We built an iOS front end in Swift. The front end makes requests to our Flask API, which then runs the necessary Python scripts to perform various functionality and read/modify the database.

## Server Structure

Our server is currently hosted on a remote DigitalOcean box ```138.197.49.155```

For development purposes, we have configured Continuous Integration via a Jenkins instance at http://138.197.49.155:7777. We have multiple jobs configured to help with server administration, such as an automatic rebuild of the server with an email notification of the build status upon a push to the master branch.

The server hosts our Flask app and SQLite database. Our API with documentation can be found at http://138.197.49.155:8000, and the database API route is isolated at http://138.197.49.155:5000/api/database/.


# Installing The App
Because we do not have a $99 Apple Developer account and cannot list the app on the App Store, you need to build the application for your device and sign it manually.

Open the project file ```iOS/Music-Driven-Workout-App/Music-Driven-Workout-App.xcodeproj``` in XCode

Plug in your device and make sure you can select it as a build target:
[[https://www.dropbox.com/s/31nogimrsm2tzbv/Screen%20Shot%202018-03-01%20at%201.14.23%20PM.png?dl=0]]

Click on the Music-Driven-Workout-App project on the top of the folder view and under Signing, add our Apple ID softconmusicapp@uchicago.edu as a team.
[[https://www.dropbox.com/s/dvuvu7uj2g1zsxv/Screen%20Shot%202018-03-01%20at%201.25.41%20PM.png?dl=0]]

You should now be able to build the app and run it on your device. You may need to go to Settings->General->Device Management and accept the certificate for the Apple ID.

# Using The App
When opening the app, the user is presented with a login page that has one button. The user must click the button once and wait for the safari page for the Spotify login to completely load. Then once it is fully loaded they must log in with their Spotify information (username and password); the user must wait for the Safari page (and cannot click the "Continue" button that may briefly appear). The user must have a Spotify Premium account to play music from Spotify. Larissa has Spotify Premium and has made her account available for testing. Please use the username cloptla and password softcon when logging in.

After logging in and saying "Okay" to connecting Spotify with our app, a pop up will appear that asks if you want to open the page in the app and the user must hit "Open" once. The user cannot log in multiple times or say "Cancel" to opening the page in our app. Once they are logged in, another screen will appear with a "Continue" button, and the user must click that once. Then, if the user is already in our database, they will proceed to the main menu, and if not, they must first go through the "Create User" process, where they input valid, positive integers for Height, Weight, and Year. 

Please note that the information related to Larissa's account is already in the database, so using her account will bring you directly to the main menu. If you do choose to use a different account (another reminder it must be Spotify Premium to work for playback), there was a bug that we didn't notice until Friday in going from the "Create User" page to the main menu that must have been introduced during a merge (as we had this functionality working on a different branch). This bug has since been resolved in the aesthetics branch.

### Who did what

Alex worked on additional server configuration and the modification of API routes. Chris worked on creating the visual scenes for the iOS UI, creating and designing most of the scenes in the application. Both Alex and Chris worked on the core aspects of the front end - API HTTP requests, JSON parsing, View data sharing, and the displaying of data in the UI, with a focus on the Workouts scenes. Alex worked on Login, Work Selection, Work Summary, and Work Exercise. Chris worked on Login, Main Menu, and Work Summary.

# Features

## Workouts

### Description

The user can provide information according to their interests, and the application will provide an exercise plan with song recommendations. On the Workout Selection page, the user will select from a group of Categories or Muscle Groups, and then from a group of Equipment. The user will then select the desired difficulty and duration of the exercise. Themes is currently not integrated into the workout process yet, but will be done as future extension work.  

These inputs will be used as parameters for an API request, and the API will return the suggested workout, paired with recommended songs based on the workout from Spotify. The Workout Summary page will display information about the workout, at which point the user can decide if they want to begin the workout (pressing back to go to the previous page otherwise). Pressing the begin workout button make an API request to start the workout for the current user.

Upon starting the workout, the user is brought to the Exercise page, where the user will be shown information about the exercise and a timer will begin with a song playing from Spotify. Here the user is expected to perform the workout along with the song and timer. The user can hit 'Pause' to pause the song and exercise, and 'Play' to resume it. The user can also skip an exercise, moving the playback to the songs recommended for that exercise (as noted below, this functionality is not yet in place). The user can also quit the workout, at which point an API request will be made to stop the current workout. 

Currently, at the start of the workout, all songs for the first exercise are loaded into the play queue, and those songs will be played out to completion, no matter where you move to in the app. What we still need to do is clear out the queue when moving to the next exercise in the workout (either from a skip or because the exercise time was up) and refill the queue with the songs of the new exercise. The Spotify iOS SDK use to have this functionality but it has since been removed, and we are still trying to figure out a workaround. In general, there has been frustrations with the Spotify iOS SDK due to changing/removing functionality in current releases and poor documentation.

Right now, when the workout is complete the app closes, as we still need to finish the interface for saving a workout. Once that is done, when the workout is complete, it will be stopped via the API call, and the user is shown a summary of the workout and given the option to save this workout to their account, which can then be accessed from a button on the main menu.

### Spotify Recommendation

The Spotify API is used to make music recommendations based on a set of seeds and a target bpm. The API allows us to input up to 5 seeds and each seed can be an artist or a track or a genre. We extract these seeds by first checking if the user has themes set (currently not integrated into the app). If they have themes, we use the themes as input seeds. A theme can be either an artist or a track or a genre. If the user does not have any themes, we check if they have a private playlist with workout or Workout in the title. When logging in via Spotify, the user gives our app authorization to look at their private playlists. If they have multiple such workout playlists, we pick one randomly and get up to 3 artists randomly from this playlist. Similarly we get up to two different tracks randomly from the playlist. If the user does not have any workout playlists, we
pull a random playlist from the workout category on Spotify and use it to get up to 3 artists and up to 2 tracks as before. Please note that Larissa only has one private workout playlist comprised of all Latin music, so when using her account you will likely only get Latin music for the workout. Once themes are integrated, the user will have more flexibility to get variety in music recommendations. The user can also get more variety in music recommendations if they create various private workout playlists on their account.

We also input a target bpm when getting music recommendations from the Spotify API. We need the bpm to match the rpm but the rpm itself is usually too low to use as a reasonable bpm for the songs. We calculate the target bpm for each exercise by assigning a maximum beats per minute to each category and then picking an even multiple of the rpm that is closest to but still under this maximum bpm. If there is no even multiple of rpm that is below the maximum bpm, we assign the rpm as the bpm. We determine the maximum bpm for each category through looking at research on the matching music to different exercises.

#### Changes

We made a handful of changes to our unit tests now that we have incorporated Spotify recommendation. To begin, we have added in realistic themes in the getWorkout section of testDriver.py, there are tests with and without themes. 

The string generated by jsonpickle on a Workout instance was becoming long because of unnecessary fields, so to clean it up some properties of the Exercise class were removed, and the unit tests covering these properties in testExercise.py and testWorkout.py have been commented out. 

The themes class was also updated to include the spotifyId (a string), which is what is actually passed to the Spotify API to get recommendations. The unit tests for this class have been updated accordingly.

The workout class has been updated to also take in the accessToken that is required to make authorized requests to the Spotify API.  The getRecommendations and getSeed tests in testWorkout.py cannot be passed without a real accessToken, unless themes have been applied in which case the accessToken is not used, so some test cases have had to be commented out.

### Acceptance tests

Once logged in and authenticated with Spotify, click on the Workout! button.

Select either from Categories or Muscle Groups, for example "Neck" and "Traps". Scroll down (there is a known bug that the view does not resize properly for Category) and select from Equipment, for example "Body Only". Select a Duration in minutes from the slider, for example 10, and choose a difficulty, for example Beginner.

Press Get Workout and the exercise summary page will display, with the names of the exercises in the workout.

Pressing Begin Workout will go to the exercise page, displaying the exercise name and image, and the corresponding music will play. The song and workout timer can be paused and resumed. An exercise can be skipped if desired (but the Spotify song will not skip due to complications with the API, which we are currently working on solving).

Once the exercise is complete, or the quit button is pressed, the app will terminate (when we finalize the save workouts interface, this action will no longer happen and the workout can be saved).

### Who did what

Manasvi wrote the unit tests for the music recommendation related functions. Manasvi worked on adding target bpm to the database and calculating the bpm from the rpm. Larissa worked on getting recommendations from the Spotify API and worked with the front end team on playback via the Spotify iOS SDK.

## Fitness Tests and Calibration

### Description

In this iteration, we finished implementing a back end for the calibration feature, and implemented a front end for both calibration and fitness test. In _calibrating_ an exercise, a user does the exercise for 60 seconds at the rate at which they would like to work out at. If they choose to save this rate, then it is used as the exact frequency for determining workout recommendations. In the _fitness test_, a user does the exercise for 60 seconds as fast as they can. This allows a user to push themselves and see improvements over time on exercises which they are tracking. Each fitness test, they are given options to test on exercises that they are tracking, and additional exercises are recommended from the category of their choice. When the user is working out, a rate for each exercised is used to determine the tempo of music to be recommended, determined by the following algorithm:

1. If the user has a calibration saved for this exercise, then this rate is used.
2. If not, if the user has fitness tests for this exercise, then these times are used, scaled by a factor (around 80%) to account for how they may be pushing themselves harder in a 60 second fitness test than they want to be in the entire duration of a workout.
3. If not, if there are calibration or fitness test results for other users for this exercise in the database, then a weighted average of these is used to determine the rate, again with a scale for the fitness test.
4. There is a default value for each exercise in the database, chose by Larissa and Manasvi based on external research. This is used if there are no saved test results for a given exercise.

A multiple of this rate is then passed to the spotify API to determine the rate of the workout. 

#### Changes

At the beginning of this iteration, we had planned to implement a heart rate feature for cardio workouts, where the UI would have a display to reward the user for maintaining their target heart rate. We decided not to implement this feature. 

Additionally, we did not implement a rendering of a verbal description of each exercise in the exercise description slide. There was initially an issue with loading the guide into the database, since the text was not in the proper format, and we didn’t have time to add it and render.

#### Known bugs

* If there are no exercises in the database for a given combination of category and equipment, then an empty list is returned on the next page and the user must go back to restart.
* The Python backend function assumes that the user selects a non-empty list of tracked exercises, and we realized this too late to fix it. Since we need to allow the user to select no tracked exercises their first time using the app, we fixed this by hard-coding that a certain exercise (id = 144) would be chosen if they don’t choose any tracked exercises. 
* We did not finish implementing segues for all of the “back” buttons. We need to pass variables to the previous scene if a user chooses to go back, but we have not done this.
* Loading the Checkpoint page is really slow, and we think it may be a bug in our code.
* There are a number of issues with rendering, including the distorted workout image.

#### Plans for Tuesday

We hope to fix these bugs, if possible, by tuesday, and additionally add the guide to the database and render it, and make some improvements to the attractiveness of the UI.

### Acceptance tests

You can test our features by interacting with the app on your phone. Try pressing the buttons in any order, keeping in mind that there are some buttons we know don’t work (i.e., the back buttons where information needs to be saved). You can test the frequency detection algorithm by moving your phone in a relatively regular pattern for the duration of the test.

### Who did what

Lucy and Gregory were working on this feature. In the beginning of this iteration, Lucy added back end functionality for the Calibration feature, and Gregory improved the frequency detection algorithm. The second week of this iteration, we worked together to complete the front end for the calibration and fitness test features.

## Goals, Themes, and Competitions

Users can view their current goals and themes by going to the "Goals" and "Themes" pages from the main menu. They can also go to the "Add Goal" and "Add Theme" pages, however, they cannot add goals and themes to the database (and thus cannot update them in the app). 

### Acceptance Tests

Example of input to test the Themes UI:
- On the Main Menu, click on the Themes Button
- Redirects user to a view of his/her current themes
   - Clicking on the back button on the top right corner should return the user to the Main Menu
- Clicking "Add Theme" redirects user to a page with input fields for Theme Name and Spotify Search bar
- The user can enter inputs into these fields but the new Theme will not be added to the user's database of Themes at the moment
   - Clicking the "Save Theme" or the Back button should return the user to their current list of Themes in the database

Example of input to test the Goals UI:
- After logging in, on the Main Menu, click on the Goals Button
- Redirects user to a view of his/her current goals
   - Clicking on the back button on the top right corner should return the user back to the Main Menu
- Clicking "Add Goal" takes user to a page with input fields for Goal Name and Goal description
- The user can enter inputs into these fields but the new Goal will not be added to the user's database of Goals at the moment
   - Clicking the Back button at the top right corner of the "Add Goal" screen should return the user back to their current list of Goals in the database

Acceptance tests for Spotify integration:
- clicking "login" on the first screen of the app will bring you to the Spotify validation page in Safari; user can log in with Spotify premium credentials (or Facebook/normal Spotify credentials, but they will not be able to play any tracks from Spotify)
- After logging in and saying "Okay" to connecting our app to user's Spotify account, user gets directed to "Continue" screen and presses the continue button, which takes them to the main menu or to "create user" screen depending on if their Spotify username is associated with a registered user in our database
- User can play and pause songs while working out

### Changes

While we have the backend functionality for viewing, adding and deleting goals, themes, and competitions, and created API routes for viewing, adding and removing goals and themes that interact with the database, we only put viewing functionality into the iOS application, so they can view their current goals and themes. We did create pages for adding goals and themes, but these pages do not make API calls or save new information to the database. 
We also did not implement competitions in the application, since it was low priority from the beginning, and there were higher priority tasks. 
We worked closely with the Workouts and Frontend teams to add Spotify functionality to the app, creating the login screen and connecting it to API calls so that the user can login with Spotify only rather than having to login with Spotify and then enter a username and password that is associated with the app's database as well. We worked on playing, pausing, and switching tracks in the app.

### Who Did What

Julia worked on the Goals and Themes UIs, ensuring that users could see their current goals/themes as they are in the database in the main "Goals" and "Themes pages, that they could easily navigate from the Goals/Themes pages back to the main menu as well as to Add Goals/Add Themes pages. She also worked on the app's login process and using the Spotify iOS SDK so that users can login to Spotify and either go through the "Create User" process or proceed to the main menu depending on whether or not their Spotify username is connected to an existing user in the database. She also worked on adding pausing, resuming, and skipping (i.e. playing a different track than currently; this function was written and tested though not currently integrated with the workouts process) functionality for Spotify tracks that the user listens to while working out. 
Jessica worked on the UI for Themes (ThemesMenuViewController and ThemesAddViewController) to allow a user to navigate between their list of current themes in the database, the Add Theme page, and the main menu. Jessica is also working on integrating the API routes, add/removeTheme and add/removeGoal, with the UI and will try to have it functioning in the near future.