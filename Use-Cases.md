|US 01.01.01 |As a participant, I want to add a mood event to my mood history, each event with the current date and time, a required emotional state, optional trigger, and optional social situation.
|:----------------|:---------------
|US 01.02.01|As a participant, I want the emotional states to include at least: anger, confusion, disgust, fear, happiness, sadness, shame, and surprise.
|US 01.03.01|As a participant, I want consistent emoticons and colors to depict and distinguish the emotional states in any view.
|Use Case #| **1**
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
|Includes||
|Extends||
|Related Artifacts||
|Notes||
|Open Issues||


|US 01.04.01|As a participant, I want to view a given mood event and all its available details.|
|:----------------|:---------------
|Use Case #| **2**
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
|Notes||
|Open Issues||

|US 01.05.01|As a participant, I want to edit the details of a given mood event of mine.|
|:----------------|:---------------
|Use Case #| **3**|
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
|Includes||
|Extends||
|Related Artifacts||
|Notes||
|Open Issues||

|US 01.06.01|As a participant, I want to delete a given mood event of mine.|
|:----------------|:---------------
|Use Case #|**4**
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
|Includes||
|Extends||
|Related Artifacts||
|Notes||
|Open Issues||

|Use Cases V||
|:----------------|:---------------
|Use Case Name| AdminStoreImages|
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
|Notes||
|Open Issues||


