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

Example of input to test the Themes UI:
- On the Main Menu, click on the Themes Button
- Redirects user to a view of his/her current themes
   - Clicking on the back button on the top right corner should return the user to the Main Menu
- Clicking "Add Theme" redirects user to a page with input fields for Theme Name and Spotify Search bar
- The user can enter inputs into these fields but the new Theme will not be added to the user's database of Themes at the moment
   - Clicking the "Save Theme" or the Back button should return the user to their current list of Themes in the database


Example of input to test the Goals UI:
- On the Main Menu, click on the Goals Button
- Redirects user to a view of his/her current goals
   - Clicking on the back button on the top right corner should return the user to the Main Menu
- Clicking "Add Goal" redirects user to a page with input fields for Goal Name and Goal description
- The user can enter inputs into these fields but the new Goal will not be added to the user's database of Goals at the moment
   - Clicking the "Save Goal" button or the Back button at the top right corner should return the user to their current list of Goals in the database

## Changes

While we have the backend functionality for viewing, adding and deleting goals, themes, and competitions, and created API routes for viewing, adding and removing goals and themes that interact with the database, we only put viewing functionality into the iOS application, so they can view their current goals and themes. We did create pages for adding goals and themes, but these pages do not make API calls or save new information to the database. 
We also did not implement competitions in the application, since it was low priority from the beginning, and there were higher priority tasks. 
We worked closely with the Workouts and Frontend teams to add Spotify functionality to the app, creating the login screen and connecting it to API calls so that the user can login with Spotify only rather than having to login with Spotify and then enter a username and password that is associated with the app's database as well. We worked on playing, pausing, and switching tracks in the app.

## Who Did What

Julia worked on the Goals UI, ensuring that users could see their current goals as they are in the database in the main "Goals" page, that they could easily navigate from the Goals page back to the main menu as well as to an Add Goals page. She also worked on the app's login process and using the Spotify iOS SDK so that users can login to Spotify and either go through the "Create User" process or proceed to the main menu depending on whether or not their spotify username is connected to an existing user in the database. She also worked on adding pausing, resuming, and skipping (i.e. playing a different track than currently) functionality for Spotify tracks that the user listens to while working out. Jessica worked on the UI for Themes (ThemesMenuViewController and ThemesAddViewController) to allow a user to navigate between their list of current themes in the database, the Add Theme page, and the main menu. Jessica is also working on integrating the API routes, add/removeTheme and add/removeGoal, with the UI and will likely have it functioning in the near future.