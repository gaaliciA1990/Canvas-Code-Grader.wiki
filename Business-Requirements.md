# Overview 
Canvas is widely used in the Seattle University CS department for course material sharing and assignment submissions. However, code assignment submission for core CS courses like Programming and Problem Solving I and II, and Data Structures, is currently handled separately. Students in these classes usually submit their code by copying their files to the department’s CS1 Linux Server and running an instructor provided script to perform compilation checks, in addition to copying the files to a grading location. Instructors must prepare the submission script for each assignment and produce their own solution to enforce deadlines. Instructors and graders also connect to CS1 to review, test and grade the assignments. Finally, instructors and graders enter the grades in Canvas. In some sections, students upload the code files to Canvas, but then the instructor/grader must manually download, compile, and run the code on their own. If any of the submitted code fails to be compiled, the student will not get credit for the assignment.  

To alleviate this manual submission process for students, graders, and instructors, this project intends to simplify the code assignment submission process by 1) allowing students to submit their code files on Canvas, 2) evaluate student code on submissions and provide live feedback, and 3) enable instructors and graders to view and execute the code in Canvas while grading. 

# Milestones
<html>
<body>
<!--StartFragment-->

No | Milestone | Deadline | Progress
-- | -- | -- | --
0 | Have specification document finalized and signed off | 10/28/2022 | DONE
1 | Extract a student submission file from Canvas, securely send it to remote server, and receive a response from the server and display it | 11/17/2022 | DONE
2 | Student can submit their assignment, click on the compile button from the extension, and received a visual response on their web-browser | 12/30/2022 | DONE
3 | Instructors can see the student’s assignment submission in the grading rubric Canvas page as read-only view. | 1/27/2023 | DONE
4 | Instructor view has an SSH terminal embedded in the UI. The instructor can interact with the student’s code submission during runtime and see the code output in the terminal. | 2/24/2023 | DONE

<!--EndFragment-->
</body>
</html>
Table 1. Project Milestones 

#Requirements 

The product will be able to validate student code submissions and inform the student if their submission passes or fails the validation check. The code file(s) shall be displayed in a readable format for the grader or instructor for .cpp, .h, and necessary .txt files (csv, dat, and makefiles). Instructors/graders may view the student’s code in a read-only format alongside the Canvas SpeedGrader rubric. Instructors/graders' view will allow them to interact with the program during run time to enter input values when the student’s code prompts. The application will display an output view of the results in Canvas so the grading rubric can be updated simultaneously. 

All privacy, security, and full Canvas functionality are still observed and managed within Canvas during the submission and grading process. Students will not be able see each other’s work, while instructors and graders can see all submitted assignments. The established Canvas submission process will be maintained according to the courses submission policies. 

# User Stories 
<html>
<body>
<!--StartFragment-->

USER STORY - STUDENT | PRIORITY
-- | --
As a student,  I want to upload my code file within the Canvas assignment So that I do not need to manage a virtual Linux connection with custom scripts for handing in coding assignments | P0
As a student,  I want to be alerted when my uploaded assignment does/does not pass the instructor validation script So that I know if I need to resubmit a corrected file/folder. | P0
As a student,  I want to be alerted when my uploaded assignment does/does not pass my validation script So that I know if I need to resubmit a corrected file/folder. | P0
As a student,  I want to be able upload multiple times So that if I need to make a change to my file, I can upload the latest version of my work. | P0

<!--EndFragment-->
</body>
</html>
Table 2. Student User Stories 

<html>
<body>
<!--StartFragment-->

USER STORY – INSTRUCTOR/GRADER | PRIORITY
-- | --
As an instructor/grader,  I want the product to be compatible with .cpp/.h and .txt files (makefiles) So that professors teaching ungraduated programming courses can use the software with their students. | P0
As an instructor/grader,  I want Canvas to validate the student’s submission passes the Instructor validation script before accepting submissions So that I know the assignment compiles before grading. | P0
As an instructor/grader,  I want Canvas to validate the student’s submission passes the student validation script before accepting submissions So that I know the assignment compiled at submission, even if it doesn’t compile for grading. | P0
As an instructor/grader,  I want to accept individual and multiple code files for coding assignments So that the evaluation script can run against the student’s submitted code. | P0
As an instructor/grader,  I want to see the student’s submitted source code in read only format next to the grading rubric So that I can grade the assignment in a single window | P0
As an instructor/grader,  I want to maintain Canvas security during the submission process So that students cannot access each other’s submissions or bypass submission protocols in Canvas. | P0
As an instructor/grader,  I want to accept compressed file submissions (tar/zip) for coding assignments So that the evaluation script can run against the student’s submitted code. | P1
As an instructor/grader,  I want to be able to upload a data file to interact with the submitted assignment  So that I can validate the code works against different data. | P1
As an instructor/grader,  I want to be able to interact with the student running programming  So that that I can respond to input prompts from the students submitted code. | P1
As an instructor/grader,  I want to specify the evaluation script that can validate student submitted file(s) So that the student can be alerted of errors during submission. | P2

<!--EndFragment-->
</body>
</html>
Table 3. Instructor & Grader User Stories 
<html>
<body>
<!--StartFragment-->

USER STORY – SEATTLE UNIVERISTY & CDLI | PRIORITY
-- | --
As Seattle University and the CDLI team,  I want student data to continue to be protected with this app,  So that student information is not at risk of being exposed. | P0
As Seattle University and the CDLI team,  I want the app to continue to follow FERPA regulations,  So that student data is protected. | P0
As Seattle University and the CDLI team,  I want the application to undergo full security review prior to enterprise use, So that we can validate the application meets SU security requirements. | P0
As Seattle University and the CDLI team,  I want accessibility options to be available, So that all students can use the extension. | P1

<!--EndFragment-->
</body>
</html>
Table 4. Seattle University and Center for Digital Learning & Innovation User Stories 

# Proposed Solution
We will develop a browser extension, named Canvas Code Grader, with V1 being a chrome extension application that has oAuth2 login with Canvas. Both the students and the instructors will be required to download the extension onto their chrome browser and sign into their Canvas accounts to grant file read permissions for students and file read and write permissions for instructors and graders.  

The V1 extension will implement an overlay onto Canvas, showing an Evaluate button that students will click to evaluate the code files before submitting the assignment on Canvas. The results of evaluation will be displayed on the Canvas page, indicating a successful pass, or a failure with the error message, so they can address the issues and resubmit.  

We have simplified the evaluation process for instructors by only requiring a makefile, referred to as validation script for this project, to validate the student code compiles on submission. This eliminates the CS1 Perl scripts that were being run to create directories and folders to store students code, as the extension handles that on the backend. These validation scripts must be uploaded by the instructor or the student, depending on the assignment type. For simple coding assignments that require the student’s code to follow the instructor’s requirements, the validation script must be uploaded to the Files section in Canvas under a folder named after the assignment ID (generated after an assignment is created). This will allow the extension to access the validation script during the validation check and to execute the code for grading. For more complex coding assignments where the instructor doesn’t have requirements for code structure, the student will be required to supply their validation script when they submit their assignment on Canvas. Our extension will use the student’s validation script to ensure their submission compiles, however we are not validating the assignment meets requirements from the Instructor, only that their submission compiles. So should the Student force the validation script to auto-compile, this will affect the ability to run their code during grading.  

Instructors and graders will have an overlay view in Canvas’s Speedgrader page for the submitted assignment alongside the rubric. The overlay will execute the student’s submitted code and return the results to an output terminal window. The code will be in read only view, showing the students code files and the accompanying evaluation script, to avoid editing the student’s submission. During runtime, the extension will SSH into the SU server so the instructor can interact with code to enter inputs and receive output from the code.  

This solution will require us to access submitted files through Canvas’s API, therefore relying on Canvas’s framework to handle student submissions to avoid copying another student’s work or submitting assignments past the deadline. The student, grader, and instructor will need to be logged in and authenticated so we can generate an access token with Canvas for API calls. The application will operate as a stateless server, deleting all data after each submission and grading instance.  

## Features Not Supported 

This application will not support the following features, at this time: 

1. The Canvas Submit button cannot be used as the evaluation button as this would require integrating with Canvas’s system to intercept the upload process attached to the Canvas submission ‘On-click’.  
    1. We are inserting a separating Evaluate button to handle this separately and guide students on whether their files are good to submit 
1. If the extension is not installed on the student’s browser, the code evaluation check is not supported. 
1. Custom integrated scripts into the extension – instructors will need to provide these on Canvas for their class assignments. 
1. Cheating system check for students (i.e., copied code from another student’s homework) 
1. Write access for the submitted student code during grading – we are supporting read only views.

## Browser Extension Permissions and Risks 
These risks are specific to Chrome Extensions and are being used as guidelines for how we will be managing permissions for our browser extension application. 
<html>
<body>
<!--StartFragment-->

Risk Level | Permission | Type | Description
-- | -- | -- | --
Low | fileBrowserHandler | Read | Use chrome.fileBrowserHandler API to extend Chrome OS file browser.   Use Case: Allow users to upload files to our extension directly.
Low | Notifications | write | Allow for popups on users' desktop. Allows for the usage of google alerts that appear as popups within the webpage.  Use Case: Notify users of success or failure of uploaded homework.
Low | ttsEngine | read/write | Read all text spoken using synth speech.  Use Case: For hearing impaired individuals.
Medium | filesystem | Read | Read files in folder that the user has selected  Use Case: If the user wants to upload a file from their computer directly the application needs permissions to open a file directory window.
Medium | Filesystem.directory | Read | Read any file in the directory user selects
Medium | activeTab | Read/Write | Provides extension temporary access to the active tab when the user invokes the extension. Access is revoked when the user moves away or closes the tab.  Use Case: Allow for JS injection into the webpage. Is required for any frontend element this includes, but is not limited to embedding buttons, overlays, and reading/writing elements to the canvas UI.
Medium | tts | Read | Text to speech accessibility API.  Use Case: Access to API for vision disabilities.
High | Scripting | write | Required for access to chrome.scripting API which is used to send messages between content, background, and popup scripts.

<!--EndFragment-->
</body>
</html>
Table 5. Chrome Extension Risk Assessment 

# Extension UI Mockups
![image](https://user-images.githubusercontent.com/32443614/226434468-9c730249-41fe-4b00-972c-239d28a4ee54.png)

Figure 1. Student Upload Evaluation Check

![image](https://user-images.githubusercontent.com/32443614/226434542-4ea4c3fb-411a-453c-98fc-04a2bbcd576c.png)

Figure 2. Student Upload Failed Evaluation Check

![image](https://user-images.githubusercontent.com/32443614/226434610-7e48f016-2f48-4fa6-9540-18daf5336ce3.png)

Figure 3. Student Upload Passed Evaluation Check

![image](https://user-images.githubusercontent.com/32443614/226434704-e4681a6e-9ce4-434a-ae30-ef3063976aad.png)

Figure 4. Grading View

![image](https://user-images.githubusercontent.com/32443614/226434780-41774ff8-752e-4a09-990e-2b0d1a5a8b39.png)

Figure 5. Code Read View with input and output views 