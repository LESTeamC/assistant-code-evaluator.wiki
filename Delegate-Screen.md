# Delegate Screen

## Mockup "DELEGATE"

![delegate](https://github.com/LESTeamC/assistant-code-evaluator/blob/master/mockups/DELEGATE.pdf)

## User Stories and Acceptance Tests :
**Assumptions:** The administrator is already logged in and has some examiners available.

**As an administrator**<br>
**I want to** assign exercises per exercice number to examiners<br>
**So that** I can delegate examinations<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
Select a row in the table with an exam and respective question number.| Delegate option in bottom button becomes available to assign a examiner.


**As an administrator**<br>
**I want to** select the examiners available to evaluate from a list<br>
**So that** I can delegate an examiner per exam question<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
Select a row in the table with an exam and respective question number.| Delegate option in bottom button becomes available to assign a examiner. ???


## Mockup "DELEGATE POPUP SCREEN"

![delegate_popup](https://github.com/LESTeamC/assistant-code-evaluator/blob/master/mockups/DELEGATE_POPUP.pdf)

**As an administrator**<br>
**I want** to select, by username, a examiner available<br>
**So that** I can delegate him to a question from an exam<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
Select in popup window a examiner by his username.| Delegation done successfuly: an examiner becomes associated to one question of an exam.


**As an administrator**<br>
**I want** to be able to cancel a professor selection<br>
**So that** I can come back to the list with no change<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
Select "Cancel" button in popup window.| Redirected to delegate window.