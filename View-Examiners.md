# View Examiners

## Mockup

![admin_import](https://github.com/LESTeamC/assistant-code-evaluator/blob/master/mockups/examiner_view-examiners.png?raw=true)

![admin_import](https://github.com/LESTeamC/assistant-code-evaluator/blob/master/mockups/examiner_selecting-examiners.png?raw=true)

## User Stories and Acceptance Tests:
**Assumptions:** The administrator is already loged in!

**As an administrator**<br>
**I want to** view the available examiners in the platform by name, username and email<br>
**So that** I can view the available ones and manage them.<br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
click on the sidebar Examiners - View button | display a list with rows representing available examiners information.

**As an administrator**<br>
**I want to** be able to access the existing examiners’ information<br>
**So that** I can edit their information. <br>

#### _Acceptance test_
Input | Expected Result
--- | --- |
click on a examiner row presented at the Examiners - View | redirects to the edit view from that examiner.