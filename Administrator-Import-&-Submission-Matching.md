# Administrator Submission Import & Matching Screen

## Mockup

![admin_import](https://github.com/LESTeamC/assistant-code-evaluator/blob/master/mockups/Admin_Import.png?raw=true)

## User Stories and Acceptance Tests:
**Assumptions:** The administrator is already logged in!<br>

_PV 4.1_<br>
**As an administrator**<br>
**I want to** upload a .zip file with .c files on the platform and be warned if it does not have the required format<br>
**So that** I have all the correct exams within the file available on the platform.<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
Click on the Import Button| A popup is presented with the computer directories
Select a file with an invalid extension and submit it| A message is shown on the screen informing of the invalid submission
Select a file with an .zip extension and submit it| The matching screen is presented
Click on the confirmation button| The home screen is presented. The file was successfully uploaded

## Mockup

![examiner_work](https://github.com/LESTeamC/assistant-code-evaluator/blob/master/mockups/Admin_Import_Match.png?raw=true)

## User Stories and Acceptance Tests:
**Assumptions:** The administrator is already logged in!

_PV 4.2_<br>
**As an administrator**<br>
**I want to** See a list of the students with valid submissions after the file import<br>
**So that** I can easily see which students have invalid submissions<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
Import a valid file according to the instructions on the screen| The matching screen is presented.
On the matching screen, verify the following criteria: Lines without a student name (has file, but student was not imported in CSV) are marked red; Lines without submission (student did not submit file) are marked red; Lines with name and submission are not marked red| Verification is done successfully.


