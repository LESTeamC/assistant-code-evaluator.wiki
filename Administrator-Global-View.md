# Exam Global View

## Mockup

![admin_global](https://github.com/LESTeamC/assistant-code-evaluator/blob/master/mockups/Admin_Global.png?raw=true)

![admin_global_popup](https://github.com/LESTeamC/assistant-code-evaluator/blob/master/mockups/Admin_Global_Sub.png?raw=true)

## User Stories and Acceptance Tests :
**Assumptions:** The admin is already logged in!

_PV 6.1_<br>
**As an administrator**<br>
**I want to** see a list with all exercises and submissions from a selected Exam<br>
**So that** have control over the exams grading process.<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
Select an Exam and press Global View| The screen is presented with a list of the Exam's exercises.
Select One exercise| The list of submissions is filled with the correct submissions for the exercise.

_PV 6.2_<br>
**As an administrator**<br>
**I want to** be able to see the details of a given submission<br>
**So that** I can control its grading process.<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
Select one submission of the submissions' list| The Submission details button becomes enable.
Press the Submission details button| An informative popup appears with the correct details of the submission.

_PV 6.3_<br>
**As an administrator**<br>
**I want** to see the grades of a given exam by student and by exercise<br>
**So that** I can have an overview of the grading process of the exam.<br>

#### _Acceptance test_
Input | Expected Result
--- | --- | 
Verify that there is a grid on the screen with all the grades by student and exercise| Verification done successfully.
Verify that the list identifies missing submissions| Verification done successfully.

