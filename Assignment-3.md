NOTE: Going to be changed in 2018...

# Testing

The focus of this assignment is to perform tests on the system in order to make sure the system is as reliable as possible and also doing the right thing. To do this properly it is important to find out what to test and also who’s responsibility it is to actually correct a problem that occurs.

Do not forget to work with your time log, make estimations, track actual time, learn.

Remember that all assignments are individual!

## Task 1 ­­ Test Plan
To get an overall structure to test, the first task is to create a test plan. Use the discussion in the lectures for a structure and additionally get some inspiration from http://epf.eclipse.org/wikis/openup/ ­­ you will not find a template as such there, but lots of information on what you need to include. You can also use other sources for inspiration and
search for templates, as long as they seem to be valid. Make use of your requirements from the previous assignment and possibly additional material from Assignment 2. Don’t forget that the quality requirements will require a special
treatment. Identify objectives, objects and create a work breakdown structure using test management processes, dynamic test processes, and possibly static processes for objects and objectives. Specify suitable techniques for testing in the processes you have identified. Write down your reflections on creating a test plan with about 100 words.

## Task 2 ­­ Test Cases
Take the two use cases that you identified in assignment 2 and create test cases for them. Describe what it is you are going to test, how you are going to do it and what outcome you expect from different tests. In addition, write down your reflections with about 100 words.

## Task 3 ­­ Unit tests
Create the unit tests necessary to perform the test cases that you have developed in task 2. You will find some examples of how this is done in the file PingTest in the system. All tests will be executed when you perform a vagrant reload​and if a test fails, the building will stop. Also, write down your reflections on unit tests with about 100 words.

## Task 4 ­­ API tests
Perform additional test on the API for the system by creating tests for all the resources that are available in the API specification. You will find some examples of how this is done in the file PingResourceTest​. All tests will be executed when you perform a vagrant reload​and if a test fails, the building will stop. Lastly, write down your reflections on testing APIs with about 100 words.

## Include in the submission
All text/diagrams must be handed in PDF format. The following should be included in the submission that you hand in via Moodle:
* Test plan
* Test cases
* Implementation (/src​ for Java and /app​for Node.js)
* Test Code Implementation
* Report with all personal reflections
* Time log