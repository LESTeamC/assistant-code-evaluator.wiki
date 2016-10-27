# Edit Examiner

## Mockup

![admin_import](https://github.com/LESTeamC/assistant-code-evaluator/blob/master/mockups/examiner_edit-examiner.png?raw=true)

## User Stories and Acceptance Tests:
**Assumptions:** The administrator is already logged in!

**As an administrator**<br>
**I want to** edit the profile of an examiner in the platform<br>
**So that** I can update his data.<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
Click on the edit button - View button | Information successfully updated and action declared by a sign..

**As an administrator**<br>
**I want to** be alerted if I am trying to change the password of an examiner<br>
**So that** I can prevent this action or execute it, if my intention. <br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
Click on the edit button | A dialog window appears with two buttons: to confirm or cancel my action.

**As an administrator**<br>
**I want to** be alerted if I am trying to change the examiner’s info without name and/or username and/or email <br>
**So that** I can prevent this action.<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
Click on the edit button | Warning sign appears mentioning the field(s) with no information.

**As an administrator**<br>
**I want to** be notified by email, as well as the examiner, when the said examiner is edited<br>
**So that** I have a record of my action and the examiner gets its updated platform credentials.<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
click on the Edit button with success | email notification sent to both admin and examiner with new examiner's credentials.
