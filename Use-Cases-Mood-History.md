| US 04.01.01        | As a participant, I want to view as a list my mood history, sorted by date and time, in reverse chronological order (most recent coming first).  |       
| :------------- |:-------------| 
| Use Case Name    | ViewHistoryMood|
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
| Notes |  |
| Open Issues |  |




| US 04.02.01        | As a participant, I want to filter my mood history list to show only mood events that occurred in the most recent week. |       
| :------------- |:-------------| 
| Use Case Name    | ViewHistoryRecentFiltered |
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
| Notes |  |
| Open Issues |  |




| US 04.03.01 | As a participant, I want to filter my mood history list to show only mood events with a particular emotional state. |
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
| Notes |  |
| Open Issues |  |




| US 04.04.01 | As a participant, I want to filter my mood history list to show only mood events whose reason why text contains a given word. |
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
| Notes |  |
| Open Issues |  |