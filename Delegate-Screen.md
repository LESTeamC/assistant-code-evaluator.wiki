# Delegate Screen

## Mockup "DELEGATE"

![delegate](https://github.com/LESTeamC/assistant-code-evaluator/blob/master/mockups/DELEGATE.jpg?raw=true)

## User Stories and Acceptance Tests :
**Assumptions:** The administrator is already logged in and has some examiners available.

_PV 9.1_<br>
**As an administrator**<br>
**I want to** view a table with my exams, respective created questions and assigned examiners<br>
**So that** I can delegate exams to the examiners available.<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
Select "Delegate" from sidebar on the left side of the screen.| A table with my exams and created exercises appears.
Select a row in the table with an exam and respective exercise number.| Delegate option in bottom button becomes available to assign a examiner.



## Mockup "DELEGATE POPUP SCREEN"

![delegate_popup](https://github.com/LESTeamC/assistant-code-evaluator/blob/master/mockups/DELEGATE_POPUP.jpg?raw=true)

_PV 9.2_<br>
**As an administrator**<br>
**I want** to select, by username, a examiner available<br>
**So that** I can delegate him to an exercise from an exam<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
Select in popup window a examiner by his username.| Delegation done successfully: an examiner becomes associated to one exercise of an exam.