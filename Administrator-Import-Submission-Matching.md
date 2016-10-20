# Administrator Matching Screen - Submission Import

## Mockup

![examiner_work](https://github.com/LESTeamC/assistant-code-evaluator/blob/master/mockups/Admin_Import_Match.png?raw=true)

## User Stories and Acceptance Tests:
**Assumptions:** The administrator is already loged in!

**As an administrator**<br>
**I want to** See a list of the students with valid submissions after the file import<br>
**So that **easily see what students have invalid submissions<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
Import a valid file| The matching screen is presented.
On the matching screen, verify the following criteria<br>
- Lines without a student name (has file, but student was not imported in CSV) are marked red<br>
- Lines without submission (student did not submit file) are marked red<br>
- Lines with name and submission are not marked red| Verification is done successfully.

**As an administrator**<br>
**I want to** Be able to submit the archived file with submissions, or cancel my actions<br>
**So that** I can correct my actions and notice mistakes.<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
Click on the Insert Comment button| A popup is presented with a text area
Insert a brief comment and click Cancel| The popup disappears.
Click on the Insert Comment button| A popup is presented without any text.

**As an administrator**<br>
**I want to** upload a .zip file with .c files on the platform<br>
**So that **I have all exams within the file available on the platform.<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
Click on the Insert Comment button| A popup is presented with a text area
Insert a brief comment and click Cancel| The popup disappears.
Click on the Insert Comment button| A popup is presented without any text.
Fill the text area with a brief comment and click "Submit"| The popup disappears.
Click on the Insert Comment button| A popup is presented with the previously inserted text.