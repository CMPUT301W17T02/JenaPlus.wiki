| US 05.01.01 | As a participant, I want to ask another participant to follow their most recent mood event. |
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
| Notes |  |
| Open Issues |  |




| US 05.02.01 | As a participant, I want to grant another participant permission to follow my most recent mood event. |
| :--- | :--- |
| Use Case Name | **followPermission** |
| Participating Actors | Participant |
| Goal | Accept/deny request from another Participant permission to follow |
| Trigger | Participant chooses option to accept or deny follow request  |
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
| Notes |  |
| Open Issues |  |




| US 05.03.01 | As a participant, I want to view as a list the most recent mood events of the participants I am granted to follow, sorted by date and time, in reverse chronological order (most recent coming first). |
| :--- | :--- |
| Use Case Name | **viewFollowingMoodList** |
| Participating Actors | Participant |
| Goal | View the list of mood events of participants following in reverse chronological order |
| Trigger | Participant chooses option to view feed  |
| Precondition | Participant has been granted permission to follow other participants |
| Postcondition | On success, mood events of participants following displayed in reverse chronological order |
| **Basic Flow** |  |
| 1 | Participant chooses option to view feed of mood events of participants following |
| 2 | System displays list of following participants' mood events |
| **Exceptions** |  |
| 2 | Participant not following any other participants |
| 2.1 | System displays message that participant is not following anybody |
| Qualities |  |
| Constraints | Must be granted follow from other participants in order to view mood events |
| Includes |  |
| Related Artifacts |  |
| Notes |  |
| Open Issues |  |




| US 05.04.01 | As a participant, I want to filter my mood following list to show only mood events that occurred in the most recent week. |
| :--- | :--- |
| Use Case Name | **viewFollowingMoodList** |
| Participating Actors | Participant |
| Goal | View the list of mood events of participants following in reverse chronological order |
| Trigger | Participant chooses option to view feed  |
| Precondition | Participant has been granted permission to follow other participants |
| Postcondition | On success, mood events of participants following displayed in reverse chronological order |
| **Basic Flow** |  |
| 1 | Participant chooses option to view feed of mood events of participants following |
| 2 | System displays list of following participants' mood events |
| **Exceptions** |  |
| 2 | Participant not following any other participants |
| 2.1 | System displays message that participant is not following anybody |
| Qualities |  |
| Constraints | Must be granted follow from other participants in order to view mood events |
| Includes |  |
| Related Artifacts |  |
| Notes |  |
| Open Issues |  |