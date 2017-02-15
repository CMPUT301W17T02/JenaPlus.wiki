| Use Case 1       | Attach location to Mood Event           
| -------------:|:-------------
| Use Case Name| _**AttachLocation**_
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
|Notes|
|Open Issues|  


| Use Case 2       | See map of mood events from personal filtered list           
| -------------:|:-------------
| Use Case Name| _**viewMapPersonalFilteredList**_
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
|Notes|
|Open Issues|  

| Use Case 3       | See map of mood events from followers filtered list           
| -------------:|:-------------
| Use Case Name| _**viewMapFollowersFilteredList**_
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
|Notes|
|Open Issues|  

| Use Case 4 | View map of most recent mood of every participant w/in 5 km         
| -------------:|:-------------
| Use Case Name| _**viewMapEveryParticipant5km**_
| Participating Actors| Participant (primary)  
| Goal|View a map of most recent mood of every participant (showing emotional state) if event has location and w/in 5 km
| Trigger|Participant chooses the filter option
|Precondition|Participant must have internet connectivity
|Postcondition|On success, map of participants who are 5 km of current location displayed
| **Basic Flow**           
| 1| Participant chooses who's near me option
| 2| System displays visual of map of participants (showing most recent emotional state) who are 5 km of current location
|**Exceptions**
|1| If don't have internet connectivity
|1.1| Display error message
|1.2| Proceed without without showing map
|Qualities|
|Constraints|
|Includes|
|Related Artifacts|
|Notes|
|Open Issues|  


    
