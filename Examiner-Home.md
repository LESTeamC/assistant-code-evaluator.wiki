# Examiner Dashboard / Home page

## Mockup

![examiner_home](https://github.com/LESTeamC/assistant-code-evaluator/blob/master/mockups/Examiner_Home.png?raw=true)

## User Stories and Acceptance Tests :
**Assumptions:** The examiner is already logged in!

_PV 11.1_<br>
**As an examiner**<br>
**I want to** see a list with all exercises that are assigned to me when I login<br>
**So that** I have the information about what exercises I will be grading<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
On the left side of the screen, there are all the exercises available on the platform with their respective information.| Verification done successfully.

_PV 11.4_<br>
**As an examiner**<br>
**I want to** be able to filter my assigned exercises by status and degree<br>
**So that** search for my desired exercise efficiently<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |**_**_
On the combobox, select one of the options for status| The list is filtered accordingly.
On the degree input field, insert the name of a degree| The list is filtered accordingly.

_PV 11.2_<br>
**As an examiner**<br>
**I want to** see the available submissions for each exercise<br>
**So that** I can easily select a submission and start grading<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
Click in one of the exercises| The submissions list, on the right side of the screen, is filled with the submissions for the selected exercise.
Click one another exercise| The submissions list, on the right side of the screen, is refreshed with the submissions for the selected exercise.

_PV 11.3_<br>
**As an examiner**<br>
**I want to** see which submissions and/or exercises are already graded<br>
**So that** I can easily determine which exercises and/or submissions are in need of grading<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
Click on one exercise that has one or more submissions| The submissions list is filled with the submissions for the selected exercise.
Verify  that there is a Status column on the submissions table| Verification done successfully.
Verify  that the already graded submissions are correctly marked as complete| Verification done successfully.
Verify  that the submissions that are not graded are correctly marked as incomplete| Verification done successfully.
Verify  that the already graded exercises are correctly marked as complete| Verification done successfully.
Verify  that the exercises that are not graded are correctly marked as incomplete| Verification done successfully.