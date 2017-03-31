|Use Case #| **1**
|:----------------|:---------------
|Use Case Name| **AddMood**|
|Participating Actors| Participant
|Goal| Add Mood|
|Trigger|Participant chooses to Add their current mood
|Precondition|Participant would like to add a new mood event, based on the current mood 
|Postcondition|On success, the new mood event is added to mood history and displayed on top of the main page
|**Basic Flow**|| 
|1|Participant clicks on the Add mood event button
|2|Adding mood event page is displayed
|3|Participant prompts to select emotional state by choosing one mood from list of emoticons
|4|Participant chooses to express the trigger reason for a mood event in a text box
|5|Participant chooses to express the reason for a mood event using a photograph
|6|Participant chooses to specify the social situation for a mood event 
|7|Participant saves and the mood event is added to mood history with current date and time with required emotional state
|8|Participant is back to the main page
|**Exceptions**||
|2|Participant is able to add a mood event while offline
|2.1|When internet connection is available, sync changes
|3|The required emotional states is not selected by the participant
|3.1|Participant is prompt to select the emotional state or cancel and return to the main page
|Qualities||
|Constraints|Use lists of emoticons to display emotional state|
|Includes|[US 07.01.01](https://github.com/CMPUT301W17T02/JenaPlus/wiki/User-Stories)|
|Extends||
|Related Artifacts||
|Notes|[US 01.01.01,US 01.02.01,US 01.03.01](https://github.com/CMPUT301W17T02/JenaPlus/wiki/User-Stories)|
|Open Issues||

|Use Case #| **2**
|:----------------|:---------------
|Use Case Name| **ViewMood**|
|Participating Actors| Participant
|Goal| View Mood|
|Trigger|Participant chooses to view mood that has been added and all its available details
|Precondition|Participant would like to view mood
|Postcondition|On success, the selected mood event is displayed
|**Basic Flow**|| 
|1|Participant clicks on the Mood event 
|2|The given mood event is displayed showing all the details that the participant has added
|**Exceptions**||
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes|[US 01.04.01](https://github.com/CMPUT301W17T02/JenaPlus/wiki/User-Stories)|
|Open Issues||

|Use Case #| **3**|
|:----------------|:---------------
|Use Case Name| **EditMood**|
|Participating Actors| Participant
|Goal| Edit Mood|
|Trigger|Participant chooses Edit option
|Precondition|Participant would like to make change or edit the details given mood event
|Postcondition|On success, the selected mood event is updated
|**Basic Flow**|| 
|1|Participant long clicks on the selected mood event
|2|Participant clicks on the Edit option
|3|The selected mood event is displayed
|4|Participant chooses which field to edit 
|5|Participant saves and update the mood event
|6|Participant is back to the main page
|**Exceptions**||
|2|Participant is able to edit a mood event while offline
|2.1|When internet connection is available, sync changes
|4|The required emotional states is not selected by the participant
|4.1|Participant is prompt to select the emotional state or cancel and return to the main page
|Qualities||
|Constraints|Use lists of emoticons to display emotional state|
|Includes|[US 07.01.01](https://github.com/CMPUT301W17T02/JenaPlus/wiki/User-Stories)|
|Extends||
|Related Artifacts||
|Notes|[US 01.05.01,US 07.01.01](https://github.com/CMPUT301W17T02/JenaPlus/wiki/User-Stories)|
|Open Issues||

|Use Case #|**4**
|:----------------|:---------------
|Use Case Name| **DeleteMood**|
|Participating Actors| Participant
|Goal| Delete Mood|
|Trigger|Participant chooses to delete selected the mood event
|Precondition|Participant would like to delete selected mood event
|Postcondition|On success, the selected mood event is deleted 
|**Basic Flow**|| 
|1|Participant long clicks on the selected mood event
|2|Participant clicks on the Delete option
|3|The selected mood event is deleted and removed from the main page
|**Exceptions**||
|2|Participant is able to delete a mood event while offline
|2.1|When internet connection is available, sync changes
|Qualities||
|Constraints||
|Includes|[US 07.01.01](https://github.com/CMPUT301W17T02/JenaPlus/wiki/User-Stories)|
|Extends||
|Related Artifacts||
|Notes|[US 01.06.01,US 07.01.01](https://github.com/CMPUT301W17T02/JenaPlus/wiki/User-Stories)|
|Open Issues||

|Use Case #|**5**
|:----------------|:---------------
|Use Case Name| **AdminStoreImages**|
|Participating Actors|System Administrator
|Goal|Storing all photographic images under 65536 bytes|
|Trigger|System Administrator tries to store the image
|Precondition|There is an image to be stored
|Postcondition|On success, the images are stored
|**Basic Flow**|| 
|1|A request to store the selected image 
|2|System Administrator store the image
|3|The image is stored
|**Exceptions**||
|2|The image being stored is over 65536 bytes
|2.1|Display error that the image is too large
|2.2|Attempts to store an image under 65536 bytes
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes|[US 02.03.01](https://github.com/CMPUT301W17T02/JenaPlus/wiki/User-Stories)|
|Open Issues||

|Use Case #|**6**
|:-------------        |:-------------|
|Use Case Name         | **AddMoodText**|
|Participating Actors  | Participant |
|Goal                  | Add a new mood  |
|Trigger               |Participant chooses the Add option|
|Precondition          |Participant knows what mood to choose|
| Postcondition          |On success, new mood stored|
|**Basic Flow**|| 
|1|Participant choose a mood
|2|Participant enter reason using textual explanation
|3|Participant choose a photograph
|4|Participant specify the social situation
|5|Participant attach his current location
|6|Participant confirm what entered
|7|System save and upload to server
|**Exceptions**||
|1|Participant did not choose mood
|2|Application lost connection to the server
|3|System fails to upload to server
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes|[US 01.01.01, US 02.01.01, US 02.02.01,02.04.01](https://github.com/CMPUT301W17T02/JenaPlus/wiki/User-Stories)|
|Open Issues||

|Use Case #|**7**
|:-------------        |:-------------|
|Use Case Name         | **selectPhoto**|
|Participating Actors  | Participant, Administrator |
|Goal                  | Select a photo  |
|Trigger               |Participant chooses the Photo option|
|Precondition          |Participant wants to add a photo to describe the reason why they choose a mood |
|Postcondition         |On success, a photo added to a mood event|
|**Basic Flow**||
|1|Participant click photo button
|2|System loads local photo library |
|3|Participant select a photograph|
|4|Participant confirm what selected |
|5|System save and upload the photo selected  |
|6|System close local photo library |
|Exceptions**||
|1|System fails to open local photo library
|2|Administrator finds photo is larger than 65536 bytes
|3|Application lost connection to the server
|4|System fails to upload to server
|5|System fails to close local photo library
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes|[US 02.02.01](https://github.com/CMPUT301W17T02/JenaPlus/wiki/User-Stories)|
|Open Issues||

|Use Case #|**8**
|:-------------        |:-------------|
|Use Case Name         | **selectSituation**|
|Participating Actors  | Participant|
|Goal                  | Select a social situation  |
|Trigger               |Participant chooses a social situation|
|Precondition          |Participant click Situation button |
|Postcondition         |On success, a social situation to a mood event|
|**Basic Flow**||
|1|Participant choose a situation
|2|Participant confirm what selected
|3|System save and upload the situation selected
|**Expections**||
|1|Application lost connection to the server
|2|System fails to upload to server
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes|[US 02.04.01 ](https://github.com/CMPUT301W17T02/JenaPlus/wiki/User-Stories)|
|Open Issues||

|Use Case #|**9**
|:-------------        |:-------------|
|Use Case Name         | **Login**|
|Participating Actors  | Participant|
|Goal                  | Log in Mood+  |
|Trigger               |Participant open Mood+ |
|Precondition          |Participant does not log in yet|
|Postcondition         |On success, participant login Mood+|
|**Basic Flow**||
|1|Participant open Mood+
|2|Participant enter a user name
|3|System upload username
|4|System check if username already exist |
|5|Participant login
|**Exceptions**||
|1|Participant enter a username does not exist then system create a new username and login 
|2|Application lost connection to the server
|3|System fails to upload to server
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes|[US 03.01.01](https://github.com/CMPUT301W17T02/JenaPlus/wiki/User-Stories) |
|Open Issues||

|Use Case #|**10**      
| :------------- |:-------------| 
| Use Case Name    | **ViewHistoryMood**|
| Participating Actors    | Participant      |  
| Goal | View a sorted list of mood history in reverse chronological order   | 
| Trigger |  The participant chooses option to view own mood history list     | 
| Precondition | The participant wishes to view their mood history list     | 
| Postcondition | On success, the participant would see their mood history list       |
| **Basic Flow** |  |
| 1 | Participant chooses option to view his/her own list of mood events |
| 2 | System displays list of participant's mood history list |
| **Exceptions** |  |
| 1 | The Participant's mood history list is empty |
| 1.1 | System displays message that there are no Mood Events to display |
| Qualities |  |
| Constraints |  |
| Includes |  |
| Related Artifacts |  |
| Notes | [US 04.01.01](https://github.com/CMPUT301W17T02/JenaPlus/wiki/User-Stories) |
| Open Issues |  |

|Use Case #|**11**        
| :------------- |:-------------| 
| Use Case Name    | **ViewHistoryRecentFiltered** |
| Participating Actors    | Participant      |  
| Goal | View a sorted list of mood history in reverse chronological order, filtered to only show events that occurred in the most recent week  | 
| Trigger |  The participant chooses option to filter most recent      | 
| Precondition | The participant wishes to view their mood history list and Participant is viewing own history list     | 
| Postcondition | On success, the participant would see their mood history list, filtered to show only events that occured in the most recent week       |
| **Basic Flow** |  |
| 1 | Participant chooses option to filter by most recent week |
| 2 | System displays filtered list of participant's history list mood events |
| **Exceptions** |  |
| 2 | No mood events exist for the most recent week |
| 2.1 | System displays message that there are no existing mood events for most recent week |
| 3.2 | System sends Participant back to filtered options view |
| Qualities |  |
| Constraints |  |
| Includes |  |
| Related Artifacts |  |
| Notes | [US 04.02.01](https://github.com/CMPUT301W17T02/JenaPlus/wiki/User-Stories) |
| Open Issues |  |

|Use Case #|**12** 
| :--- | :--- |
| Use Case Name | **viewHistoryMoodFiltered** |
| Participating Actors | Participant |
| Goal | View a sorted list of mood history in reverse chronological order, filtered to chosen emotional state |
| Trigger | Participant chooses option to filter by emotional state |
| Precondition | There are mood events shared with particular emotional state and Participant is viewing own history list |
| Postcondition | On success, the participant would see their mood history list, filtered to show only events that are given the desired emotional state |
| **Basic Flow** |  |
| 1 | Participant chooses option to filter by emotional state |
| 2 | System displays chart of emotional states |
| 3 | Participant chooses desired emotional state |
| 4 | System displays filtered list of participants history list mood events |
| **Exceptions** |  |
| 3 | Specific emotional-state mood events do not exist |
| 3.1 | System displays message that there are no existing mood events for given emotional state |
| 3.2 | System prompts user to choose emotional state that have existing mood events |
| Qualities |  |
| Constraints |  |
| Includes |  |
| Related Artifacts |  |
| Notes | [US 04.03.01](https://github.com/CMPUT301W17T02/JenaPlus/wiki/User-Stories) |
| Open Issues |  |

|Use Case #|**13** 
| :--- | :--- |
| Use Case Name | **viewHistoryTextFiltered** |
| Participating Actors | Participant |
| Goal | View a sorted list of mood history in reverse chronological order, filtered to show events that contain keyword entered by user |
| Trigger | Participant chooses option to filter by text |
| Precondition | There are mood events shared with whose reason why text contains entered keyword and Participant is viewing own history list |
| Postcondition | On success, the participant would see their mood history list, filtered to show only events that are given the desired emotional state |
| **Basic Flow** |  |
| 1 | Participant chooses option to filter by keyword |
| 2 | System prompts Participant to enter keyword |
| 3 | Participant enters desired keyword |
| 4 | System displays filtered list of participant's history list of mood events that contain keyword |
| **Exceptions** |  |
| 4 | Keywords does not match with existing mood events |
| 4.1 | System displays message that there are no existing mood events that contain entered keyword |
| 4.2 | System prompts user to enter another keyword |
| Qualities |  |
| Constraints |  |
| Includes |  |
| Related Artifacts |  |
| Notes | [US 04.04.01](https://github.com/CMPUT301W17T02/JenaPlus/wiki/User-Stories) |
| Open Issues |  |

|Use Case #|**14** 
| :--- | :--- |
| Use Case Name | **followUser** |
| Participating Actors | Participant |
| Goal | Participant sends follow request to Searched Participant |
| Trigger | Participant chooses Search option to look up Searched Participant |
| Precondition | Participant knows username of Participant they want to follow |
| Postcondition | On success, return to previous view with confirmation message; Searched Participant is notified of follow request (given option to accept or deny). |
| **Basic Flow** |  |
| 1 | Participant chooses search option to look for username of person to follow |
| 2 | Participant enters username in search field |
| 3 | System displays list of matched usernames |
| 4 | Participant chooses desired user to follow |
| 5 | System notifies Searched Participant of follow request |
| 6 | System send Participant back to list of matched usernames |
| **Exceptions** |  |
| 1 | Username does not exist |
| 1.1 | System displays message that non-existent user was searched |
| 1.2 | System sends participant back to previous screen |
| Qualities |  |
| Constraints | Participant not allowed to enter their own username |
| Includes |  |
| Related Artifacts |  |
| Notes | [US 05.01.01](https://github.com/CMPUT301W17T02/JenaPlus/wiki/User-Stories) |
| Open Issues |  |

|Use Case #|**15** 
| :--- | :--- |
| Use Case Name | **followPermission** |
| Participating Actors | Participant |
| Goal | Accept/deny request from another Participant permission to follow |
| Trigger | Participant chooses option to accept or deny follow request |
| Precondition | Participant knows whether to grant permission or not to user that sent request |
| Postcondition | On success, return to previous view with with confirmation message; Participant that sent request is notified of response |
| **Basic Flow** |  |
| 1 | System notifies Participant of received follow request |
| 2 | Participant chooses option to accept or deny request |
| 3 | System notifies requester Participant |
| 4 | System sends Participant back to previous view |
| **Exceptions** |  |
| Qualities |  |
| Constraints |  |
| Includes |  |
| Related Artifacts |  |
| Notes | [US 05.02.01](https://github.com/CMPUT301W17T02/JenaPlus/wiki/User-Stories) |
| Open Issues |  |

|Use Case #|**16** 
| :--- | :--- |
| Use Case Name | **viewFollowingList** |
| Participating Actors | Participant |
| Goal | View the list of mood events of participants following in reverse chronological order |
| Trigger | Participant chooses option to view feed  |
| Precondition | Participant has been granted permission to follow other participants |
| Postcondition | On success, mood list of participants following displayed |
| **Basic Flow** |  |
| 1 | Participant chooses option to view list of mood events of participants following |
| 2 | System displays list of following participants' mood events |
| **Exceptions** |  |
| 2 | Participant not following any other participants |
| 2.1 | System displays message that participant is not following anybody |
| Qualities |  |
| Constraints | Must be granted follow from other participants in order to view mood events |
| Includes |  |
| Related Artifacts |  |
| Notes | [US 05.03.01](https://github.com/CMPUT301W17T02/JenaPlus/wiki/User-Stories) |
| Open Issues |  |

|Use Case #|**17** 
| :--- | :--- |
| Use Case Name | **viewFollowingRecentFilteredList** |
| Participating Actors | Participant |
| Goal | View the filtered list of mood events of participants following only in the most recent week |
| Trigger | Participant chooses option to filter most recent |
| Precondition | There are mood events shared within the most recent week and Participant is viewing Following List |
| Postcondition | On success, filtered mood list of participants following displayed |
| **Basic Flow** |  |
| 1 | Participant chooses option to filter by most recent week |
| 2 | System displays filtered list of following participants' mood events |
| **Exceptions** |  |
| 2 | Participant not following any other participants |
| 2.1 | System displays message that participant is not following anybody |
| 3 | No mood events exist for the most recent week |
| 3.1 | System displays message that there are no existing mood events for most recent week |
| 3.2 | System sends Participant back to filtered options view |
| Qualities |  |
| Constraints | Must be granted follow from other participants in order to view mood events |
| Includes |  |
| Related Artifacts |  |
| Notes | [US 05.04.01](https://github.com/CMPUT301W17T02/JenaPlus/wiki/User-Stories) |
| Open Issues |  |

|Use Case #|**18** 
| :--- | :--- |
| Use Case Name | **viewFollowingMoodFilteredList** |
| Participating Actors | Participant |
| Goal | View the filtered list of mood events of participants following by chosen emotional state |
| Trigger | Participant chooses option to filter by emotional state |
| Precondition | There are mood events shared with particular emotional state and Participant is viewing Following List |
| Postcondition | On success, filtered mood list of participants following displayed |
| **Basic Flow** |  |
| 1 | Participant chooses option to filter by emotional state |
| 2 | System displays chart of emotional states |
| 3 | Participant chooses desired emotional state |
| 4 | System displays filtered list of following participants' mood events |
| **Exceptions** |  |
| 2 | Participant not following any other participants |
| 2.1 | System displays message that participant is not following anybody |
| 4 | Specific emotional-state mood events do not exist |
| 4.1 | System displays message that there are no existing mood events for given emotional state |
| 4.2 | System prompts user to choose emotional state that have existing mood events |
| Qualities |  |
| Constraints | Must be granted follow from other participants in order to view mood events |
| Includes |  |
| Related Artifacts |  |
| Notes | [US 05.05.01 ](https://github.com/CMPUT301W17T02/JenaPlus/wiki/User-Stories) |
| Open Issues |  |

|Use Case #|**19** 
| :--- | :--- |
| Use Case Name | **viewFollowingKeyWordFilteredList** |
| Participating Actors | Participant |
| Goal | View the filtered list of mood events of participants following that contains entered keyword |
| Trigger | Participant chooses option to filter by keyword  |
| Precondition | There are mood events shared whose reason why text contains entered keyword and Participant is viewing Following List |
| Postcondition | On success, filtered mood list of participants following displayed |
| **Basic Flow** |  |
| 1 | Participant chooses option to filter by keyword |
| 2 | System prompts Participant to enter keyword |
| 3 | Participant enters desired keyword |
| 4 | System displays filtered list of following participants' mood events that contain keyword |
| **Exceptions** |  |
| 2 | Participant not following any other participants |
| 2.1 | System displays message that participant is not following anybody |
| 5 | Keywords does not match with existing mood events |
| 5.1 | System displays message that there are no existing mood events that contain entered keyword |
| 5.2 | System prompts user to enter another keyword |
| Qualities |  |
| Constraints | Must be granted follow from other participants in order to view mood events |
| Includes |  |
| Related Artifacts |  |
| Notes | [US 05.06.01](https://github.com/CMPUT301W17T02/JenaPlus/wiki/User-Stories)  |
| Open Issues |  |

|Use Case #|**20**         
| -------------:|:-------------
| Use Case Name| **AttachLocation**
| Participating Actors| Participant (primary)  
| Goal|Optionally add a location to a mood   
| Trigger|Participant chooses the add geolocation option
|Precondition|Participant has the intent to add current location
|Postcondition|On success, geolocation option changes color
| **Basic Flow**           
| 1| Participant chooses the option to add geolocation
| 2| Geolocation option visually changes
|**Exceptions**
| 1| If user is not connected to the internet
|1.1| System displays an error
|1.2| Geolocation option does not change color
|1.3| System proceeds 
|Qualities|
|Constraints|Must have internet connectivity
|Includes|
|Related Artifacts|
|Notes|[US 06.01.01](https://github.com/CMPUT301W17T02/JenaPlus/wiki/User-Stories)
|Open Issues|  


|Use Case #|**21**              
| -------------:|:-------------
| Use Case Name| **viewMapPersonalFilteredList**
| Participating Actors| Participant (primary)  
| Goal|View a map of mood events from filtered mood history list
| Trigger|Participant chooses the filter option
|Precondition|There must be previous moods that have locations
|Postcondition|On success, mood list and small visual of map under each mood is displayed
| **Basic Flow**           
| 1| Participant chooses filter option
| 2| Participant submits filter keywords
| 3| System displays list of moods along with username and emotional states with visual of map
|**Exceptions**
| 3| If no moods have a location
|3.1| System displays moods without the visual of the map
|Qualities|
|Constraints| Use filtered results
|Includes|
|Related Artifacts|
|Notes|[US 06.02.01	](https://github.com/CMPUT301W17T02/JenaPlus/wiki/User-Stories)
|Open Issues|  

|Use Case #|**22**            
| -------------:|:-------------
| Use Case Name| **viewMapFollowersFilteredList**
| Participating Actors| Participant (primary)  
| Goal|View a map of mood events from filtered mood history list
| Trigger|Participant chooses the filter option
|Precondition|There must be previous moods that have locations
|Postcondition|On success, mood list and small visual of map under each mood is displayed
| **Basic Flow**           
| 1| Participant chooses filter option
| 2| Participant submits filter keywords
| 3| System displays list of moods along with username and emotional states with visual of map
|**Exceptions**
| 3| If no moods have a location
|3.1| System displays moods without the visual of the map
|Qualities|
|Constraints|Use filtered results
|Includes|
|Related Artifacts|
|Notes|[US 06.03.01](https://github.com/CMPUT301W17T02/JenaPlus/wiki/User-Stories)
|Open Issues|  

|Use Case #|**23**           
| -------------:|:-------------
| Use Case Name| **viewMapEveryParticipant5km**
| Participating Actors| Participant (primary)  
| Goal|View a map of most recent mood of every participant (showing emotional state) if event has location and w/in 5 km
| Trigger|Participant chooses the filter option
|Precondition|Participant must have internet connectivity
|Postcondition|On success, map of participants who are 5 km of current location displayed
| **Basic Flow**||           
| 1| Participant chooses who's near me option
| 2| System displays visual of map of participants (showing most recent emotional state) who are 5 km of current location
|**Exceptions**||
|1| If don't have internet connectivity
|1.1| Display error message
|1.2| Proceed without without showing map
|Qualities|
|Constraints|
|Includes|
|Related Artifacts|
|Notes|[US 06.04.01](https://github.com/CMPUT301W17T02/JenaPlus/wiki/User-Stories)
|Open Issues|  

|Use Case #|**24**            
| -------------:|:-------------
| Use Case Name| **offlineBehavior**
| Participating Actors| Participant (primary)  
| Goal|While offline, add, edit, or delete a mood event and once there is connectivity, synchronize changes.
| Trigger|Participant reconnects to the internet.
|Precondition|The participant has made changes (saved to local disc) to the mood event.
|Postcondition|On success, changes to any mood events are synchronized once connection is re-established.
| **Basic Flow**           
| 1| Participant re-establishes internet connectivity
| 2| System synchronizes changes made to mood events
|**Exceptions**
|Qualities|
|Constraints|
|Includes|
|Related Artifacts|
|Notes|[US 07.01.01](https://github.com/CMPUT301W17T02/JenaPlus/wiki/User-Stories)
|Open Issues|  

|Use Case #|**24**            
| -------------:|:-------------
| Use Case Name| **displayStatistics**
| Participating Actors| Participant (primary)  
| Goal|View different graphs of the mood event data
| Trigger|Participant selects Statistics option
|Precondition|The participant has mood events entered in their mood history list.
|Postcondition|On success, display mood event data as graphs.
| **Basic Flow**           
| 1| Participant chooses Stastics option 
| 2| System displays graph of participant's mood event data
|**Exceptions**
| 1 | The Participant's mood history list is empty |
| 1.1 | System displays message that there are no Mood Events to display |
|Qualities|
|Constraints|
|Includes|
|Related Artifacts|
|Notes|Mood +'s Wow Factor/ extra functionality.
|Open Issues|