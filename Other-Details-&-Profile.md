**AddMood**

| Item                 | Description|
| -------------        |:-------------:|
|Use Case Name         | AddMood|
|Participating Actors  | Participant |
|Goal                  | Add a new mood  |
|Trigger               |Participant chooses the Add option|
|Precondition          |Participant knows what mood to choose|
| Postcondition          |On success, new mood stored|
|Basic Flow|1.Participant choose a mood
           |2.Participant enter reason using textual explanation|
           |3.Participant choose a photograph|
           |4.Participant specify the social situation|
           |5.Participant attach his current location |
           |5.Participant confirm what entered |
           |5.System save and upload to server  |
|Expections|1.Participant did not choose mood
           |2.Application lost connection to the server
           |3.System fails to upload to server
|Related Use Cases||
|Related User Stories|US 01.01.01, US 02.01.01, US 02.02.01,02.04.01|


**selectPhoto**

| Item                 | Description|
| -------------        |:-------------:|
|Use Case Name         | selectPhoto|
|Participating Actors  | Participant, Administrator |
|Goal                  | Select a photo  |
|Trigger               |Participant chooses the Photo option|
|Precondition          |Participant wants to add a photo to describe the reason why they choose a mood |
|Postcondition         |On success, a photo added to a mood event|
|Basic Flow|1.Participant click photo button
           |2.System loads local photo library |
           |3.Participant select a photograph|
           |4.Participant confirm what selected |
           |5.System save and upload the photo selected  |
           |6.System close local photo library |
|Expections|1.System fails to open local photo library
           |2.Administrator finds photo is larger than 65536 bytes|
           |3.Application lost connection to the server
           |4.System fails to upload to server
           |5.System fails to close local photo library
|Related Use Cases||
|Related User Stories|US 02.02.01|

  
**selectSituation**

| Item                 | Description|
| -------------        |:-------------:|
|Use Case Name         | selectSituation|
|Participating Actors  | Participant|
|Goal                  | Select a social situation  |
|Trigger               |Participant chooses a social situation|
|Precondition          |Participant click Situation button |
|Postcondition         |On success, a social situation to a mood event|
|Basic Flow|1.Participant choose a situation
           |4.Participant confirm what selected |
           |5.System save and upload the situation selected  |
|Expections|3.Application lost connection to the server
           |4.System fails to upload to server
|Related Use Cases||
|Related User Stories|US 02.04.01 |



