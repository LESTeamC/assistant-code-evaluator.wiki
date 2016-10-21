# Create Examiner

## Mockup

![admin_import](https://github.com/LESTeamC/assistant-code-evaluator/blob/master/mockups/examiner_create-examiner.png?raw=true)

![admin_import](https://github.com/LESTeamC/assistant-code-evaluator/blob/master/mockups/examiner_create-examiner-warnings.png?raw=true)

## User Stories and Acceptance Tests:
**Assumptions:** The administrator is already loged in!

**As an administrator**<br>
**I want to** create new examiners attributing them a name, username, email and password<br>
**So that** I can add new examiners' profiles to the platform.<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
click on the Create button | warning sign indicating that a new examiner entry has been created.

**As an administrator**<br>
**I want to** be alerted if I am trying to create an examiner’s info without name and/or username and/or password    <br>
**So that** I can prevent this action. <br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
click on the Create button | warning sign mentioning the field(s) with no information.

