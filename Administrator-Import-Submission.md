# Administrator Initial Import Screen

## Mockup

![admin_import](https://github.com/LESTeamC/assistant-code-evaluator/blob/master/mockups/Admin_Import.png?raw=true)

## User Stories and Acceptance Tests:
**Assumptions:** The administrator is already logged in!

**As an administrator**<br>
**I want to** be warned if the submitted file is doesn’t have the required format<br>
**So that** I can correct my mistake and submit a valid file<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
Click on the Import Button| A popup is presented with the computer directories
Select a file with an invalid extension and submit it| A message is shown on the screen informing of the invalid submission.

**As an administrator**<br>
**I want to** return to my home screen by means of a “cancel” button<br>
**So that** I can dismiss the file import and return to other tasks<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
Click on the Cancel button| The Home screen is presented.

**As an administrator**<br>
**I want to** Be able to select a .zip file from my computer<br>
**So that** I can submit the students' submissions<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
Click on the Import Button| A popup is presented with the computer directories
Select a file with an .zip extension and submit it| The matching screen is presented