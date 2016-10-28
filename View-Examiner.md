# View Examiner Option Screen

## Mockup

![view_examiner](https://github.com/LESTeamC/assistant-code-evaluator/blob/master/mockups/VIEW_EXAMINER.png?raw=true)

## User Stories and Acceptance Tests :
**Assumptions:** The administrator is already logged in.

**As an administrator**<br>
**I want** to view the available examiners in the platform by name and username<br>
**So that** I can further, manage them, delegating to an exam question.<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
Select option "Examiners - View" in left sidebar.| A table with available examiners sorted by name and username appears.

**As an administrator**<br>
**I want** to delete an examiner of the platform<br>
**So that** I can remove it from the available list.<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
Select a examiner from the table and press "delete" button on the bottom of the screen.| A popup window appears allerting to delete option.

**As an administrator**<br>
**I want** to edit the profile of an examiner in the platform<br>
**So that** I can update his data (username or login).<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
Select a examiner from the table and press "delete" button on the bottom of the screen.| Redirected to new window where can update username and login of the selected examiner.


## Mockup "Delete Examiner"

![delete_examiner](https://github.com/LESTeamC/assistant-code-evaluator/blob/master/mockups/DELETE_EXAMINER_POPUP.png?raw=true)

## User Stories and Acceptance Tests :
**Assumptions:** The administrator is already logged in and has at least one examiner available in the platform.

**As an administrator**<br>
**I want to** be alerted if I am trying to delete an examiner<br>
**So that** I can prevent this action or execute it, if my intention.<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
A popup window appears when pressing "delete" button.| Two options become available: yes or no.


## Mockups "Edit Examiner"

![edit_examiner](https://github.com/LESTeamC/assistant-code-evaluator/blob/master/mockups/examiner_edit-examiner.png?raw=true)

## User Stories and Acceptance Tests :
**Assumptions:** The administrator is already logged in and has at least one examiner available in the platform.

**As an administrator**<br>
**I want to** be alerted if I am trying to change the examiner's info without name and/or username and/or email<br>
**So that** I can prevent this action.<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
Click on "EDIT" button.| Warning sign appears mentioning the filed(s) with no information.

<br>

![edit_examiner_password](https://github.com/LESTeamC/assistant-code-evaluator/blob/master/mockups/examiner_edit-examiner-password.png?raw=true)

**As an administrator**<br>
**I want to** be alerted if I am trying to change the password of an examiner<br>
**So that** I can prevent this action or execute it, if my intention.<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
Click on "EDIT" button.| A dialog window appears with two buttons: to confirm or cancel my action.