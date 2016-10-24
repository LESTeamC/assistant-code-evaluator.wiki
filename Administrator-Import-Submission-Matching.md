# Administrator Matching Screen - Submission Import

## Mockup

![examiner_work](https://github.com/LESTeamC/assistant-code-evaluator/blob/master/mockups/Admin_Import_Match.png?raw=true)

## User Stories and Acceptance Tests:
**Assumptions:** The administrator is already logged in!

**As an administrator**<br>
**I want to** See a list of the students with valid submissions after the file import<br>
**So that** I can easily see which students have invalid submissions<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
Import a valid file| The matching screen is presented.
On the matching screen, verify the following criteria: Lines without a student name (has file, but student was not imported in CSV) are marked red; Lines without submission (student did not submit file) are marked red; Lines with name and submission are not marked red| Verification is done successfully.

**As an administrator**<br>
**I want to** Be able to submit the archived file with submissions, or cancel my actions<br>
**So that** I can correct my actions and notice mistakes.<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
Click on the cancel button| The home screen is presented

**As an administrator**<br>
**I want to** upload a .zip file with .c files on the platform<br>
**So that** I have all exams within the file available on the platform.<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
Click on the confirmation button| The home screen is presented. The file was successfully uploaded
