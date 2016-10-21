# User Stories

## Mockup

![image](https://github.com/LESTeamC/assistant-code-evaluator/blob/master/mockups/Create%20Exercise.png?raw=true)

![Create Exercise - 2nd Step](https://github.com/LESTeamC/assistant-code-evaluator/blob/master/mockups/Create%20Exercise%20Step%202.png?raw=true)

# User Stories and Acceptence Tests:

**Assumptions:**  The administrator is already logged in! <br> There must be at least one created exam. <br>

**As an administrator**<br>
**I want to** to create an exercise. 
**So that** I can put use it on an exam.

#### _Acceptance test_
Input | Expected Result
--- | --- |
Create Exercise| The Exercise is added to the Exam.

**As an administrator**<br>
**I want to** to create various criterias to an exercise. 
**So that** the Examiner knows how to evaluate the exercise.

#### _Acceptance test_
Input | Expected Result
--- | --- |
Create Criterias| The Criterias are associated to an Exercise.

**As an administrator**<br>
**I want to** to define a Gama-Value to a criteria of an exercise. 
**So that** the Examiner knows what values he must put whenver evaluating an exercise.

#### _Acceptance test_
Input | Expected Result
--- | --- |
Define an integer bigger or equals to 1| The Gama-Value is associated to the Criteria.
