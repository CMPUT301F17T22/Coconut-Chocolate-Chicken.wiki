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
### ## US 04.01.01:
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
