# Examiner Dashboard / Home page

## Mockup

![examiner_home](https://github.com/LESTeamC/assistant-code-evaluator/blob/master/mockups/Examiner_Home.png?raw=true)

## User Stories and Acceptance Tests :
**Assumptions:** The examiner is already logged in!

**As an examiner**<br>
**I want to** see a list with all exercises that are assigned to me when I login<br>
**So that** I have the information about what exercises I will be grading<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
On the left side of the screen, there is a window with the student's submitted code| Verification done successfuly.

_****As an examiner**<br>**_
_****I want to** be able to filter my assigned exercises by status and degree<br>**_
_****So that** Search for my desired exercise efficiently<br>**_

_**#### _Acceptance test_**_
_**Input | Expected Result**_
_**--- | --- |**_
_**On the combobox, select one of the options for status| The list is filtered accordingly.**_
_**On the degree input field, Insert the name of a degree| The list is filtered accordingly.**_


**As an examiner**<br>
**I want** to see which exercises are already graded<br>
**So that** I can easily determine what exercises are in need of grading<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
Verify  that there is a Status column on the exercise table| Verification done successfully.
Verify  that the already graded exercises are correctly marked as complete| Verification done successfully.
Verify  that the exercises that are not graded are correctly marked as incomplete| Verification done successfully.

**As an examiner**<br>
**I want to** see the available submissions for each exercise<br>
**So that** I can easily select a submission and start grading<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
Click on one of the exercises| The submissions list is filled with the submissions for the selected exercise.
Click one another exercise| The submissions list is refreshed with the submissions for the selected exercise.

**As an examiner**<br>
**I want to** see which submissions are already graded<br>
**So that** I can direct my work to ungraded submissions<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
Click on one exercise that has one or more submissions| The submissions list is filled with the submissions for the selected exercise.
Verify  that there is a Status column on the submissions table| Verification done successfully.
Verify  that the already graded submissions are correctly marked as complete| Verification done successfully.
Verify  that the submissions that are not graded are correctly marked as incomplete| Verification done successfuly.