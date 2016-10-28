# Delegate Screen

## Mockup "DELEGATE"

![delegate](https://github.com/LESTeamC/assistant-code-evaluator/blob/master/mockups/DELEGATE.jpg?raw=true)

## User Stories and Acceptance Tests :
**Assumptions:** The administrator is already logged in and has some examiners available.

**As an administrator**<br>
**I want to** view a table with my exams and respective created questions<br>
**So that** I can delegate examiners to questions from an exam.<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
Select "Delegate" from sidebar on the left side of the screen.| A table with my exams and created exercises appears.

**As an administrator**<br>
**I want to** select the examiners available to evaluate from a list<br>
**So that** I can delegate an examiner per exam exercise.<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
Select a row in the table with an exam and respective exercise number.| Delegate option in bottom button becomes available to assign a examiner.



## Mockup "DELEGATE POPUP SCREEN"

![delegate_popup](https://github.com/LESTeamC/assistant-code-evaluator/blob/master/mockups/DELEGATE_POPUP.jpg?raw=true)

**As an administrator**<br>
**I want** to select, by username, a examiner available<br>
**So that** I can delegate him to an exercise from an exam<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
Select in popup window a examiner by his username.| Delegation done successfuly: an examiner becomes associated to one exercise of an exam.


**As an administrator**<br>
**I want** to be able to cancel a professor selection<br>
**So that** I can come back to the list with no change.<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
Select "Cancel" button in popup window.| Redirected to delegate window.