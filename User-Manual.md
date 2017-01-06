# Use Cases by user role #

## Login ##
###Choose login###

_As an administrator I want to have an option in login page only for ADMIN so that I can introduce the administrator credentials_

**First**, to login in the system you must select your user type (Admin or Examiner) by clicking the option on the right side of the application.

**Then**, insert your credentials.

**Notice**, if you don't have a credential, you must ask the system admin for one.

![Edit Exam Tutorial](https://github.com/LESTeamC/assistant-code-evaluator/blob/master/deliverables/loginGif.gif?raw=true)

## Admin ##
###Create Exam###

_As an Administrator I want to create an exam So that I can have an automatic evaluation._

**First**, to create an Exam, you must fill all the exam info: Exam Name, Degree, Couse, Code Language and the Exam Date.

**Then**, after all the form has been fulfilled you can click the “Create Exam” button, located at the bottom of the page.

![Edit Exam Tutorial](https://github.com/LESTeamC/assistant-code-evaluator/blob/master/deliverables/createExam.gif?raw=true)

###Create Exercise###
_As an Administrator I want to create an exercise So that I can use it on an exam._

**First**, select the “Create Exams” located in the left navigation menu.

**Then**, you must click at the “Add Exercise” button.

**Then**, fill the Create Exercise form that is presented. 

![Edit Exam Tutorial](https://github.com/LESTeamC/assistant-code-evaluator/blob/master/deliverables/createExercise.gif?raw=true)

**Notice**: 

•	The weight all questions combined must be equals to 100%

        Ex: Question 1 = weight 50%

        Ex: Question 2 = weight 50%

        Total: weight 100%.


•	The descriptions weight of all Criterias combined must be equals to 100%

        Criteria description 1 = Gama 1, weight 60%

        Criteria description 2 = Gama 1, weight 40%

        Criteria Total = weight 100%

**Libraries**: 
Some exercises require a library to be loaded so that the software can compile the code.

To upload a library you must simple select the “Import Libraries” button at the bottom of the Create Exercise form.
The libraries have some unique Compilation and Execution commands.

**Notice**:

Compilation: 
In the command build, where the name of the specific file should be, put something in square brackets. 

        Example: "gcc [file name] library.c"

Execution: For the execution command, in the place where the name of the file should be, insert square brackers. 

        Example: "[file name] arg1 arg2"

The created exercise will now be presented at the “Create Exams” view.


###Edit Exam###
_As an Administrator I want to edit an exam. So that I can modify it when I want._

**First**, select the “View Exams” button locate in the left part of the screen. 

**Then**, select an exam and click the “Edit” button.

**Then**, you can edit the exam’s Name, Degree, Couse, Code Language, Date, and each exercises’ degree weight. Click the “Submit” button to save all changes.

![Edit Exam Tutorial](https://github.com/LESTeamC/assistant-code-evaluator/blob/master/deliverables/editExam.gif?raw=true)

###Delete Exam###
_As an administrator I want to be able to delete exams So that I can exclude them from the system._

**First**, select the “View Exams” button locate in the left part of the screen. 

**Then**, select an exam and click the “Delete” button. 

**Then**, confirm again by selecting yes. 

![Delete Exam Tutoriakl](https://github.com/LESTeamC/assistant-code-evaluator/blob/master/deliverables/deleteExam.gif?raw=true)


###Global View of an Exam###
_As an administrator. I want to view a table with my exams, respective created questions and assigned examiners. So that I can delegate exams to the examiners available._

**First**, select the “View Exams” button locate in the left part of the screen. 

**Then**, select an exam and click the “Global View” button. 

**Then**, you can view all the exercises’ assigned Examiners and each student’s grades.

![Global View Tutorial](https://github.com/LESTeamC/assistant-code-evaluator/blob/master/deliverables/globalView.gif?raw=true)


###Export Grades###
_As an administrator I want to Export grades so that I can save the grades and evaluate the students for the semester._

**First**, to export an exam grade you must select the exam at the “View Exams” tab and press the “Export Grade” button.

**Notice**, This action will result in a CSV with all the exam information. The file is downloaded automatically by your browser.

![Global View Tutorial](https://github.com/LESTeamC/assistant-code-evaluator/blob/master/deliverables/exportGrade.gif?raw=true)


###Import Submissions###
_As an administrator I want to have an import submissions option So that I can be redirected to the import screen._ 

**First**, select the “View Exams” button locate in the left part of the screen. 

**Then**, select an exam and click the “Import Submissions” button.

**Then**, click on the “Import Submissions” button and select a ZIP file containing all students’ submissions.

**Then**, selecting the ZIP file a table is presented containing all students’ submissions

**Notice**: 

•	Each file must have the following syntax: “[username]_[exercise name]”. 

•	If a student is already present in the database and has the exam’s exercises already assigned to him, the column “Name” will have the student’s name and each exercises’ column will have a green icon. 

•	If a student is not already stored at the database, it will appear in a red color. Consequently, that student will be automatically created. 

•	If a student has not the exercise already assigned to him, a red icon will be shown in the exercise’s column. Consequently, the system will automatically assign the exercise to the student. 

•	After importing the submissions, the system will automatically compile and execute each submission asynchronously. 

![Import Submissions Tutorial](https://github.com/LESTeamC/assistant-code-evaluator/blob/master/deliverables/importSubmissions.gif?raw=true)

###Create Examiner###
_As an administrator. I want to create new examiners attributing them a name, username, email and password. So that I can add new examiners' profiles to the platform._

**First**, select the “Create Examiner” button located in the left part of the screen.

**Then**, write the Name, Username, Email, and Password of the desired examiner. Click the “Create” button to create the examiner.

**Notice:**

•	The username must be unique. 

•	After creating an examiner, a registration notification will be sent to the examiner’s email. 

![Create Examiner Tutorial](https://github.com/LESTeamC/assistant-code-evaluator/blob/master/deliverables/createExaminer.gif?raw=true)


###Edit Examiner###
_As an administrator I want to be notified by email, as well as the examiner, when the said examiner is edited/created so that I have a record of my action and the examiner gets its platform credentials._

**First**, as an administrator you must select the “View Examiners” tab on the right side. 

**Then**, you must select an examiner that is presented on the list and select the “Edit” or “Delete” button.

**Then**, you must fill the form that is presented. The account will be updated as you selected. If you would like to change the password you must select the “Change Password” otherwise the password will remain the same as before.

**Notice**: An email containing the user information will be sent to the edited user.

 ![Create Examiner Tutorial](https://github.com/LESTeamC/assistant-code-evaluator/blob/master/deliverables/editexaminer.gif?raw=true)

###Delegate Exercise to Examiner###

_As an administrator I want to select, by username, an examiner available So that I can delegate him to an exercise from an exam._

**First**, as an administrator select the “Delegate Exercise” tab from the right side menu.

**Then**, select an exercise that you want to delegate an examiner.

**Then**, select an examiner available from the examiner list so you can delegate the exam.

 ![Create Examiner Tutorial](https://github.com/LESTeamC/assistant-code-evaluator/blob/master/deliverables/delegateExercise.gif?raw=true)

##Examiner##
###Login###
![Examiner Login](https://github.com/LESTeamC/assistant-code-evaluator/blob/master/deliverables/login-examiner.gif?raw=true)

###Evaluate Exercise###
_As an examiner I want to be able to see the question and fill the grading criteria of the selected exercise So that I can be able to grade the submission._

**First**, as an examiner login in the Examiners Login Page. 

**Then**, select an exercise and a student submission. 

**Notice:**

•	When selecting an exercise, you can filter the results by choosing the exam Status (“Open/Closed”) and by degree. 

•	When selecting a student submission, some may be already evaluated with an assigned grade. After evaluated a student submission changes from “Open” status to “Closed”. 

**Then**, the selected student submission is presented showing his code in the “Submission Code” label and the output of the submission in the “Code Output” label. With this two labels, you can assign a grade for each criteria.
After assigning the grade click on the “Save Evaluation” button.

**Notice:**

•	The student submission code, after compilation and execution, and its output are presented in the “Code Output” label. If some error occurs on compilation or execution the error will also be presented in the code output. 

•	You are not obliged to comment each student submission. 

•	After filling the criteria, the final grade is presented in percentage and value (out of 20). 

![Evaluate Exercise Tutorial](https://github.com/LESTeamC/assistant-code-evaluator/blob/master/deliverables/evaluateExercise.gif?raw=true)


**For a PDF version please select the link below**

[Manual PDF](https://github.com/LESTeamC/assistant-code-evaluator/blob/master/deliverables/AssistantCodeEvaluatorManual.pdf)
