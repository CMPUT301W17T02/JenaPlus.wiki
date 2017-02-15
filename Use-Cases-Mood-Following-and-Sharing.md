WILL FORMAT LATER

**US 05.01.01: As a participant, I want to ask another participant to follow their most recent mood event.**

Actor: Participant

Goal: Participant sends follow request to Searched Participant

Trigger: Participant chooses Search option to follow Searched Participant

Precondition: Participant knows username of Participant they want to follow (valid username)

Postcondition: On success, return to previous view with confirmation message; Searched Participant is notified of follow request (given option to accept or deny).

Basic Flow:
1. Participant clicks on search to look for username of person to follow
2. Participant enters username in search bar
3. System notifies Searched Participant of follow request
4. System sends Participant back to previous screen

Exceptions:
- Username does not exist (System displays message that non-existent user was searched; Participant prompted to enter valid username)

Qualities:
- System adds username once searched in under 2s 

Constraints:
- Participant not allowed to enter their own username




US 05.02.01: As a participant, I want to grant another participant permission to follow my most recent mood event.

Actor: Participant

Goal: Accept/deny request from another Participant permission to follow

Trigger: Participant chooses option to accept or deny follow request 

Precondition: Participant knows whether to grant permission or not to user that sent request

Postcondition: On success, return to previous view with with confirmation message; Participant that sent request is notified of 

