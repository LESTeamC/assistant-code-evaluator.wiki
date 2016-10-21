# Examiner Workstation

## Mockup

![examiner_work](https://github.com/LESTeamC/assistant-code-evaluator/blob/master/mockups/Examiner_Work.png?raw=true)

## User Stories and Acceptance Tests:
**Assumptions:** The examiner is already logged in!

**As an examiner**<br>
**I want to** be able to see the submission’s code on an appropriate window<br>
**So that** I can be able to fill the criteria accordingly<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
Select one submission from the Home Screen and press Select| The Workstation screen is presented.
Verify  that there is a text area with the submission code| Verification done successfully.

**As an examiner**<br>
**I want to** be able to see the question of the exercise<br>
**So that** I be reminded of what the exercise demands<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
Verify that the question of the exercise is displayed on the top right side of the screen| Verification successfully.

**As an examiner**<br>
**I want to** be able to fill the grading criteria of the selected exercise<br>
**So that** I can me able to grade the submission<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
Verify that the different criteria belong to the exercise| Verification done successfully.
Change the grade of each criteria| The total grade of the submission changes accordingly.

**As an examiner**<br>
**I want to** see all the information about the submission, like the student and exam information<br>
**So that** I can have context about the submission<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
Verify that all the relevant exercise information is hown on the bottom of the screen| Verification done successfully.

**As an examiner**<br>
**I want to** be able to save my progress<br>
**So that** I avoid the risk of losing my work, as well as continue grading another time<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
Grade the exam| The Grade is displayed on the screen.
Press the "Save" button| A message is displayed showing the submission was saved successfully.
Return to the Dashboard screen| The information displayed on the exercise and submission list reflect the grade that was gived and saved.
Return to the Workstation by selecting the same submission| The grade did not change to it's original state.

**As an examiner**<br>
**I want to** be able to navigate to my home dashboard<br>
**So that** I can select another submission from the list.<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
Click on the Home icon| The Dashboard screen is presented.

**As an examiner**<br>
**I want to** be able to navigate to the previous and next exercise from the list<br>
**So that** I have a continuous workflow, while examining<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
Click on the "Right" arrow button| The following submission is presented.
Click on the "Left" arrow button| The previous submission is presented.
Navigate to the first submission| The "Left" arrow button is disabled.
Navigate to the last submission| The "Right" arrow button is disabled.

**As an examiner**<br>
**I want to** save my progress every time I navigate away from the submission screen.<br>
**So that** I never lose my progress<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
Click on the "Right" arrow button| The criteria and final score were saved.
Click on the "Left" arrow button| The criteria and final score were saved.
Click on the home button| The criteria and final score were saved.

**As an examiner**<br>
**I want to** be able to insert a plain text commentary to each submission<br>
**So that** I can have context when consulting the submission later.<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
Click on the Insert Comment button| A popup is presented with a text area
Insert a brief comment and click Cancel| The popup disappears.
Click on the Insert Comment button| A popup is presented without any text.
Fill the text area with a brief comment and click "Submit"| The popup disappears.
Click on the Insert Comment button| A popup is presented with the previously inserted text.

## Mockup: Insert Comment

![comment](https://github.com/LESTeamC/assistant-code-evaluator/blob/master/mockups/Examiner_Comment_Popup.png?raw=true)