# Working Out

## Description

## Acceptance Tests

## Changes

## Who Did What

# Fitness Test

## Description

## Acceptance Tests

## Changes

## Who Did What

# Goals, Themes, and Competitions

## Description

Users can view their current goals and themes by going to the "Goals" and "Themes" pages from the main menu. They can also go to the "Add Goal" and "Add Theme" pages, however, they cannot add goals and themes to the database (and thus cannot update them in the app). 

## Acceptance Tests


## Changes

While we have the backend functionality for viewing, adding and deleting goals, themes, and competitions, and created API routes for viewing, adding and removing goals and themes that interact with the database, we only put viewing functionality into the iOS application, so they can view their current goals and themes. We did create pages for adding goals and themes, but these pages do not make API calls or save new information to the database. 
We also did not implement competitions in the application, since it was low priority from the beginning, and there were higher priority tasks. 
We worked closely with the Workouts and Frontend teams to add Spotify functionality to the app, creating the login screen and connecting it to API calls so that the user can login with Spotify only rather than having to login with Spotify and then enter a username and password that is associated with the app's database as well. We worked on playing, pausing, and switching tracks in the app.

## Who Did What

Julia worked on the Goals and Themes UIs, ensuring that users could see their current goals/themes as they are in the database in the main "Goals" and "Themes pages, that they could easily navigate from the Goals/Themes pages back to the main menu as well as to Add Goals/Add Themes pages. She also worked on the app's login process and using the Spotify iOS SDK so that users can login to Spotify and either go through the "Create User" process or proceed to the main menu depending on whether or not their Spotify username is connected to an existing user in the database. She also worked on adding pausing, resuming, and skipping (i.e. playing a different track than currently) functionality for Spotify tracks that the user listens to while working out.