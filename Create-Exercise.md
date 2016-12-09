# User Stories

## Mockup

![image](https://github.com/LESTeamC/assistant-code-evaluator/blob/master/mockups/Create%20Exercise.png?raw=true)

![Create Exercise - 2nd Step](https://github.com/LESTeamC/assistant-code-evaluator/blob/master/mockups/Create%20Exercise%20Step%202.png?raw=true)

# User Stories and Acceptance Tests:

**Assumptions:**  The administrator is already logged in! <br> There must be at least one exam created. <br>

_PV 8.1_<br>
**As an administrator**<br>
**I want to** to create an exercise.<br> 
**So that** I can use it on an exam.

#### _Acceptance test_
Input | Expected Result
--- | --- |
Select "Exercise - Create" on the left sidebar.| The right side of the window allows you to create an exercise to an Exam.

_PV 8.3_<br>
**As an administrator**<br>
**I want to** to create several criterias to an exercise.<br>
**So that** the Examiner knows how to evaluate the exercise.

#### _Acceptance test_
Input | Expected Result
--- | --- |
Select "add Criteria" in popup window.| The Criteria becomes associated to an Exercise.

_PV 8.4_<br>
**As an administrator**<br>
**I want to** to define a Range to a criteria of an exercise.<br>
**So that** the Examiner knows what values he must assign when evaluating an exercise.

#### _Acceptance test_
Input | Expected Result
--- | --- |
Define an integer bigger or equal to 1 in "Range" column of the popup window.| The "Range" becomes associated to the respective Criteria of an exercise.

_PV 8.5_<br>
**As an administrator**<br>
**I want to** define a percentage to an exercise.<br>
**So that** the Examiner knows the weight of the exercise in the whole exam.

#### _Acceptance test_
Input | Expected Result
--- | --- |
Define an integer percentage value in "Percentage" column of the popup window.| The percentage becomes associated with an exercise.

_PV 8.2_<br>
**As an administrator**<br>
**I want to** save an exercise.<br>
**So that** I have the guarantee that I do not lost my work.

#### _Acceptance test_
Input | Expected Result
--- | --- |
Select button "SAVE" in right side of the popup window.| The exercise is saved becoming a part of an exam.

_PV 8.7_<br>
**As an administrator**<br>
**I want to** submit the libraries of my exercise.<br>
**So that** the Examiner can Compile and Execute exercise.

#### _Acceptance test_
Input | Expected Result
--- | --- |
Select button "IMPORT LIBRARY" in the window.| The ZIP is saved in the database, associated to the exercise.

_PV 8.6_<br>
**As an administrator**<br>
**I want to** submit the students.<br>
**So that** the Examiner evaluate them.

#### _Acceptance test_
Input | Expected Result
--- | --- |
Select button "IMPORT Students" in the window.| The CSV containning the students is saved in the database, associated to the exercise.