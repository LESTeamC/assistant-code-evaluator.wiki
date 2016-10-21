# User Stories

## Mockup

![Create Exam](https://github.com/LESTeamC/assistant-code-evaluator/blob/c969b1dfdc06a9e9850c17a682fbb33669e4c3c0/mockups/Create%20Exam.png?raw=true)

![Edit Exam](https://github.com/LESTeamC/assistant-code-evaluator/blob/c969b1dfdc06a9e9850c17a682fbb33669e4c3c0/mockups/Edit%20Exam.png?raw=true)

# User Stories and Acceptence Tests:

**Assumptions:**  The administrator is already logged in!

**As an administrator**<br>
**I want to** to create an exam. 
**So that** I can have an automatic evaluation.

#### _Acceptance test_
Input | Expected Result
--- | --- |
Create Exam| The Exam is saved and ready to be edited/updated.

**Assumptions:**  <br>The administrator is already logged in! <br>There must be an existing exam!


**As an administrator**<br>
**I want to** to edit an exam. 
**So that** I can have an automatic evaluation.

#### _Acceptance test_
Input | Expected Result
--- | --- |
EditExam| The Exam is updated.

**As an administrator**<br>
**I want to** be warned if the selected language isnt still prepared to be compiled by the system. 
**So that** I know if I can create a compilation criteria.

#### _Acceptance test_
Input | Expected Result
--- | --- |
Select an unrecognized language| An icon is shown next to the language input text.

**As an administrator**<br>
**I want to** want to view all students, exercises and other exam details on the same page. 
**So that** I avoid changing pages too often.

#### _Acceptance test_
Input | Expected Result
--- | --- |
Select Create or Edit Exam| All Exam details must appear on one page only.


