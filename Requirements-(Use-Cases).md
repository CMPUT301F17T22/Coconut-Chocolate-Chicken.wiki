## Profile Use Cases:
### US 03.01.01:
**Use Case Name:** Uniquely Identifiable  
**Participating Actors:** Participant  
**Goal:** To allow the participant to be uniquely identifiable  
**Trigger:** participant creates a new account  
**Precondition:** Participant creates a new account  
**Postcondition:** Participant is assigned a new unique id  
**Basic Flow:**  
1. Participant creates a new account  
2. Participant is assigned an unique id  
## Habit History:
### US 04.01.01:
**Use Case Name:** View Habit History  
**Participating Actors:** Participant  
**Goal:** To allow the participant to view their own habit history, sorted in reverse chronological order  
**Trigger:** participant clicks on habit history button  
**Precondition:** Participant requests their habit history by pressing the habit history button  
**Postcondition:** Participant can view their habit history  
**Basic Flow:**  
1. Participant logs into their account  
2. Participant chooses “habit history” from the main drop down menu  	
3. Participant can view their habit history  
### US 04.02.01:
**Use Case Name:** Filter Habit History By Type  
**Participating Actors:** Participant  
**Goal:** To allow the participant to filter their habit history by type of habit  
**Trigger:** Participant clicks on “filter by habit type” button  
**Precondition:** Participant requests their habit history be filtered by habit type  
**Postcondition:** Participant can view their habit history by habit type  
**Basic Flow:**   
1. Participant logs into their account  
2. Participant chooses “habit history” from the main drop down menu  	
3. Participant chooses/clicks on “filter by habit type”  
4. Participant can filter their habit history by habit type   
### US 04.03.01:
**Use Case Name:** Filter Habit History By Comment Text  
**Participating Actors:** Participant  
**Goal:** To allow the participant to filter their habit history by a given word contained in a habit event’s comment  
**Trigger:** Participant clicks on “filter by word” button  
**Precondition:** Participant requests their habit history be filtered by a given word found in a habit event’s comment   
**Postcondition:** Participant can view their habit history with a given word found in a habit event’s comment filtered to the top  
**Basic Flow:**  
1. Participant logs into their account  
2. Participant chooses “habit history” from the main drop down menu  	
3. Participant chooses/clicks on “filter by word”  
4. Participant types the word they wish to filter the habit history by  
5. Participant can filter habit history by that word   
## Habit Following and Sharing:  
### US 05.01.01:  
**Use Case Name:** Follow Another Participant  
**Participating Actors:** Participant  
**Goal:** To allow the participant to follow another participant’s habits and for each of their habits, its most recent event  
**Trigger:** Participant clicks the follow button  
**Precondition:** Participant requests to follow another participant  
**Postcondition:** Participant can follow another participant’s habits and for each of their habits, its most recent event   
**Basic Flow:**   
1. Participant logs into their account	
2. Participant chooses “Find Friends” from the main drop down menu	
3. Participant types in the name/id of the user they wish to find
4. Participant clicks on the user they wish to view
5. Participant clicks the follow button at the bottom of the user’s (that they wish to follow) profile
6. Participant is now awaiting the user to accept the follow request  
### US 05.02.01:  
**Use Case Name:** Accept Follow Requests  
**Participating Actors:** Participant  
**Goal:** To allow the participant to accept follow requests from other participants  
**Trigger:** A user requests to follow the participant  
**Precondition:** A user requests to follow the participant  
**Postcondition:** Participant can accept/deny the follow request from another user  
**Basic Flow:**  
1. A User logs into their account and requests to follow the participant
2. Participant logs into their account	
3. Participant chooses “Follow Request” from the main drop down menu	
4. Participant can view the follow requests from other users
5. Participant can accept or deny the follow requests by pressing the accept button or deny button next to the user’s name/id
6. If the participant accepts the request, the participant now has a new follower which increments the participant’s follower count on their profile
7. If the participant denies the request, the participant’s follower count remains the same on their profile
### US 05.03.01:
**Use Case Name:** View Habit Status Of Followers  
**Participating Actors:** Participant  
**Goal:** To allow the participant to view the habit statuses of followers  
**Trigger:** The participant logs into the app and clicks on the “Friend’s Habits” button on the main view/window  
**Precondition:** Participant clicks on the “Friend’s Habits” button  
**Postcondition:** Participant can view friend’s habits, ordered by participant id then habit title  
**Basic Flow:**  
1. Participant logs into their account	
2. Participant clicks on the “Friend’s Habits” button 	
3. Participant can view their friend’s habits/statuses, ordered by participant id then habit title 

## Geolocation and Maps:
### US 06.01.01:
**Use Case Name:** Attach Current Location To A Habit Event  
**Participating Actors:** Participant  
**Goal:** To allow the participant to attach a current location to a habit event  
**Trigger:** The participant clicks the “Attach Current Location” button when creating a habit event  
**Precondition:** Participant clicks on the “Attach Current Location” button  
**Postcondition:** Participant can attach the current location to the habit event  
**Basic Flow:**  
1. Participant logs into their account	
2. Participant selects “Create Habit” from drop down menu
3. Participant clicks on the “Attach Current Location” button 
4. The current location is attached to the event	
### US 06.02.01:  
**Use Case Name:** View Map of Participant’s Habit Events  
**Participating Actors:** Participant  
**Goal:** To allow the participant to see a map of the habit events from the participant’s filtered habit history list  
**Trigger:** The participant chooses “My Habit Events” from the drop down menu in the geolocation activity  
**Precondition:** Participant clicks on the “My Habit Events” option from the drop down menu in the geolocation activity   
**Postcondition:** Participant can see a map of habit events (that have locations) from their own habit history list  
**Basic Flow:**  
1. Participant logs into their account	
2. Participant selects “Geolocation” from drop down menu
3. Participant selects “My Habit Events” from the drop down menu
4. Participant can now see a map of the habit events (that have locations) from the participant’s own filtered habit history list
### US 06.03.01:
**Use Case Name:** View Map of Friend’s Habit Events  
**Participating Actors:** Participant  
**Goal:** To allow the participant to see a map of the participant’s friends’ habit events   
**Trigger:** The participant chooses “My Friend’s Habit Events” from the drop down menu in the geolocation activity  
**Precondition:** Participant clicks on the “My Friend’s Habit Events” option from the drop down menu in the geolocation activity  
**Postcondition:** Participant can see a map of habit events (that have locations) of their friends  
**Basic Flow:**  
1. Participant logs into their account	
2. Participant selects “Geolocation” from drop down menu
3. Participant selects “My Friend’s Habit Events” from the drop down menu
4. Participant can now see a map of the habit events (that have locations) from their friends
### US 06.04.01:
**Use Case Name:** Highlight Events  
**Participating Actors:** Participant  
**Goal:** To allow the participant to highlight events of the participants or events of the participant’s friends that are within 5km of the participant’s current location   
**Trigger:** The participant clicks on the event on the geolocation map and selects the “Highlight” option  
**Precondition:** The participant clicks on the event on the geolocation map and selects the “Highlight” option  
**Postcondition:** Participant can highlight an event on the map that is within 5km of the participants current location  
**Basic Flow:**  
1. Participant logs into their account	
2. Participant selects “Geolocation” from drop down menu
3. Participant selects an event from the map 
4. Participant selects the “Highlight” option that pops up after selecting an event on the map 
5. The event is now highlighted on the map 

## Offline Behaviour: 
### US 07.01.01:
**Use Case Name:** Add/Edit/Delete Event Offline   
**Participating Actors:** Participant  
**Goal:** To allow the participant to add/edit/delete an event while offline and have these changes synchronized once the participant gains connectivity  
**Trigger:** The participant adds/edits/deletes an event while offline  
**Precondition:** The participant can add/edit/delete an event while offline  
**Postcondition:** Participant can add/edit/delete an event while offline and those changes are synchronized once the participant gains connectivity   
**Basic Flow: **  
1. Participant is offline. Participant logs into their account	
2. Participant creates a new habit
3. Participant edits an existing habit
4. Participant deletes an existing habit  
5. Participant gains connectivity
6. The changes the participant made while offline are synchronized  

## Adding Habits:
### Use case - Adding New Habits (contains 01.01.01 and 01.06.01)
Actor: End user
Goal: To allow the user to add new habits to their account
Preconditions:
  A user is logged in on device (offline or online)
Postconditions: 
  Users list of habits is updated with new habit
Trigger:
  User selects option to create new habit
Use case flow:
1. User presented with display of required fields to describe habit (Title, reason, date to start, type)
		-Fields should list any restrictions (20 char for title, 30 for reason)
2. User fills in fields until complete
3. User selects finished, clicks button to confirm the details
4. Program checks for breach of field conditions (too long, empty, illegal characters) and displays error message for problems found 
5. Program checks for identical duplicate habits, if found prompt user to confirm they want duplicate
6. Program saves habit to that users list of habits and displays a screen showing details of the new habit
7. Program prompts user if they would like to add optional fields, if yes link to those use cases

### Use case - Edit existing habits (contains 01.02.01-1.04.01)
Actor: End user
Goal: To allow the participant to make changes to their existing habits
Preconditions: 
  User is logged in
  User has a pre-existing habit
Postconditions:
  Selected habit is saved if any changes were confirmed
If no changes were made, return to home screen
Trigger:
  User selects an existing habit to view and update
Use Case Flow:
1. User presented with details of selected habit (name, reason, start date/all possible fields, some may be blank)
2. User selects a habit field
3. User makes changes to values for that field (add days of week schedule, changes name etc.)  
4. Once user is making changes, clicks button to finish and prompted to confirm changes
5. Program displays habit view screen with highlighted sections for changes made
6. On confirmations program updates the saved habit with any changes made


### Use Case - Delete Habit (Contains 01.05.01)
Actor: End user
Goal: To allow the participant to delete existing habits
Precondition:
  User is logged in
  User has at least one saved habit
Postcondition:
  Existing habit for that user is removed 
Trigger:
  User selects habit to delete
Use case flow:
1. User selects to view details of a habit
2. From details view, user selects delete habit button
3. User is prompted to confirm with a warning deletion is permanent
4. Program erases data related to the selected habit and returns to habit screen

### Use case - Daily Task Schedule (Contains 01.07.01)
Actor: End User
Goal: To allow the participant to view all habits scheduled on a given day
Precondition:
  User is logged in
Postcondition:
  User is returned to home screen
Trigger:
  User selects the daily calendar option (may be displayed on home screen)
Use case flow:
1. User selects calendar option from home screen
2. User presented with a daily task view, displays all habits with a schedule for current system day
3. User browses daily tasks view
4. User selects finished button, program returns to home screen

### Use Case - View Habit Statistics (01.08.01)
Actor: End user
Goal: To allow the user to view statistics related to their adherence to scheduled habits
Precondition:
  User is logged in
Postcondition:
  User is returned to home screen
Trigger:
  User selects View Habit statistics from home screen
Use case flow:
1. User selects view habit stats button
2. Program displays a list of that user’s habit types
3. User selects a habit type
4. User presented with statistical habit status (% of successfully completed habits) and visual representation
	-May include options for all time stats, last month stats
	-Visual representation may include happy/sad emojis, green-red scale bar
5. User browses until finished, clicks return button
6. User returned to list of user’s habits
7. Repeat 3-6 until user is satisfied, user selects finished browsing button
8. Program returns to home screen

### Use case - Create habit event (contains 02.01.01-02.03.01 and 02.07.01)
Actor: End User
Goal: To allow the user to create event records for habit accomplishments, including images and comments
Preconditions:
  User is logged in
  User has at least one existing habit
Postcondition:
  Users habit history is updated with a new entry
Trigger:
  User confirms completion of a habit
Use case flow:
1. User confirms a daily habit was completed
2. User Is prompted, asked whether or not they want to add a comment or image
3. If user chose to edit habit event details present habit event edit view
	-comment field should limit to 20 characters and display that limit
	-If user chooses to add an image prompt to choose an image from local image folder or take a photo using          built-in camera
	-open camera app to take photo or check file size of chosen upload image
	-if image is too large, present error prompt to user, ask to choose another image or cancel
5. Once user has finished editing event details, on finish button click bring up prompt to confirm changes
      

### Use case - Edit event details (US 02.05.01)
Actor: End User
Goal: To allow the user to make changes to existing habit event records
Preconditions:
  User is logged in
  User has at least one past habit event
Post Conditions:
  Changes to user’s event history is saved
Trigger:
  User selects a past habit event
Use case flow:
1. User selects a past habit event from habit event history
2. User is presented with a habit event details view
3. User selects one or more fields and makes changes (add or edit comments, remove/add image)
   -Changes should have char limit and image size restrictions
4. User selects finished making changes
5. Program saves changes and returns to habit event history

### Use case - Delete habit event (US 02.06.01)
Actor: End User
Goal: To allow the user to make delete existing habit event records
Preconditions:
  User is logged in
  User has at least one past habit event
Post Conditions:
  Chosen event history is deleted
Trigger:
  User selects a past habit event
Use case flow:
1. User selects a past habit event from habit event history
2. User is presented with a habit event details view
3. User selects the delete option
4. User prompted to confirm deletion and warned the change will be permanent
5. Program removes event record and returns to habit event history

