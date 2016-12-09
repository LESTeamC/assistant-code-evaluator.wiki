# User Stories

## Mockup

![Create Exam](https://github.com/LESTeamC/assistant-code-evaluator/blob/c969b1dfdc06a9e9850c17a682fbb33669e4c3c0/mockups/Create%20Exam.png?raw=true)

![Edit Exam](https://github.com/LESTeamC/assistant-code-evaluator/blob/c969b1dfdc06a9e9850c17a682fbb33669e4c3c0/mockups/Edit%20Exam.png?raw=true)

# User Stories and Acceptance Tests:

**Assumptions:**  The administrator is already logged in!

_PV 5.1_<br>
**As an administrator**<br>
**I want to** to create an exam.<br>
**So that** I can have an automatic evaluation.

#### _Acceptance test_
Input | Expected Result
--- | --- |
Select "Exam - Create Exam" in left sidebar.| An Exam window appears on the right side of the screen: a new exam is ready to be created.


**Assumptions:** The administrator is already logged in! <br>There must be an existing exam!

_PV 5.3_<br>
**As an administrator**<br>
**I want to** to edit an exam.<br>
**So that** I can modify it when I want.

#### _Acceptance test_
Input | Expected Result
--- | --- |
Select "Exam - View Exam" in left sidebar.| An already created Exam appears on the right side of the screen: exam is ready to be updated.

_PV 5.4_<br>
**As an administrator**<br>
**I want to** want to view all students, exercises and other exam details on the same page.<br>
**So that** I can avoid changing pages too often.

#### _Acceptance test_
Input | Expected Result
--- | --- |
Select "Create" or "Edit" - Exam in left sidebar.| All Exam details must appear on one page only, in the right side of the screen.
