# Create Examiner

## Mockup

![admin_import](https://github.com/LESTeamC/assistant-code-evaluator/blob/master/mockups/examiner_create-examiner.png?raw=true)

![admin_import](https://github.com/LESTeamC/assistant-code-evaluator/blob/master/mockups/examiner_create-examiner-warnings.png?raw=true)

## User Stories and Acceptance Tests:
**Assumptions:** The administrator is already loged in!

_PV 7.1_<br>
**As an administrator**<br>
**I want to** create new examiners attributing them a name, username, email and password<br>
**So that** I can add new examiners' profiles to the platform.<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
Select "Examiners -  Create" option in sidebar | Screen for new examiners creation appears with a form to be fulfill.
Click on the Create button | Warning sign indicating that a new examiner entry has been created.

_PV 7.2_<br>
**As an administrator**<br>
**I want to** be alerted if the "password" and "confirm password" fields do not match<br>
**So that** I can prevent this action. <br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
Insert a password in "password" field and a different password in "confirm password" field. Click Create button| Alert appears mentioning the fields do not match.

_PV 7.3_<br>
**As an administrator**<br>
**I want to** be notified by email, as well as the examiner, when the said examiner is created/edited<br>
**So that** I have a record of my action and the examiner gets its platform credentials.<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
Insert all the mandatory fields in the form, then click on the Create button with success | Email notification sent to administrator.
