# View Examiner Option Screen

## Mockup "View Examiners"

![view_examiner](https://github.com/LESTeamC/assistant-code-evaluator/blob/master/mockups/VIEW_EXAMINER.png?raw=true)

## User Stories and Acceptance Tests :
**Assumptions:** The administrator is already logged in.

_PV 12.4_<br>
**As an administrator**<br>
**I want** to view the available examiners in the platform by name and username<br>
**So that** I can further, manage them, delegating to an exam question.<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
Select option "Examiners - View" in left sidebar.| A table with available examiners sorted by name and username appears on the right side of screen.

## Mockups "Edit Examiner"

![edit_examiner](https://github.com/LESTeamC/assistant-code-evaluator/blob/master/mockups/examiner_edit-examiner.png?raw=true)

_PV 12.1_<br>
**As an administrator**<br>
**I want** to edit the profile of an examiner in the platform<br>
**So that** I can update his data.<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
Select option "Examiners - View" in left sidebar.| A table with available examiners sorted by name and username appears.
Select a examiner from the table and press "Edit" button on the bottom of the screen.| Redirected to new window where can update data of the selected examiner.
Verify that the fields available for update are: name, username, email and as optional password. |Verification done succesfully.

![edit_examiner_password](https://github.com/LESTeamC/assistant-code-evaluator/blob/master/mockups/examiner_edit-examiner-password.png?raw=true)

**Assumptions:** The administrator is already logged in and has at least one examiner available in the platform.
<br>

_PV 12.2_<br>
**As an administrator**<br>
**I want to** be alerted if I am trying to change the password of an examiner<br>
**So that** I can prevent this action or execute it, if my intention.<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
Choose option to change password in "Edit Examiner".| Form fields become available.
Fill the fields of password from the selected examiner.| Password updated.
Fill the field "confirm password" with a different value from "password" field.| A popup window appears warning for this situation.

## Mockup "Delete Examiner"

![delete_examiner](https://github.com/LESTeamC/assistant-code-evaluator/blob/master/mockups/DELETE_EXAMINER_POPUP.png?raw=true)

## User Stories and Acceptance Tests:
**Assumptions:** The administrator is already logged in and has at least one examiner available in the platform.

_PV 12.6_<br>
**As an administrator**<br>
**I want to** be alerted if I am trying to delete an examiner<br>
**So that** I can prevent this action or execute it, if my intention.<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
Click "delete" button on the bottom of "View Examiners" screen.| A pop-up window appears with two available options: yes or no.
Verify that by clicking "yes" on popup window an examiner is deleted. | Verification done succesfully: the selected examiner does not appear on the table.