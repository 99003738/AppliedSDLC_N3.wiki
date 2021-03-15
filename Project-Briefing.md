Welcome to the AppliedSDLC_N3 wiki!

# About Project

This project contain the basic structure followed for any project as business standards. The project start with user requirements and end with the implementation with following the standards of coding practices and finally tested with the unity test frame.

# Folder Structure

## Requirements

This folder contain the requirements of a particular problem and researched on various parameter to measure the feasibility of the project.

* Introduction

This part tell you the basics of the project and the similar project available in the market.

* Cost and Feature Matrices.

This column contain the research done on the market analysis and give a comparison between the different products available in the market with same features or with some different features, And also give a position where our product going to be take stand.

* 4W1H analysis

Contain the various parameter on which we can ask question to proceed the project with right and meaningful mind.

* SWOT Analysis

Again this section tell the strength and weakness of the project.

## Design

This folder have the starting implementation part or rather to say that form here the actual work started. So this  folder contain the actual requirements  in form of user stories and UML diagram formats. This block tell you all the High Level Requirements and corresponding Low Level Requirements for each set of requirements taken by the collaborator. This folder tell you about : 
     1. All the High Level Requirements
     2. All the Low Level Requirements.
     3. Behavioral Diagram corresponding each requirements.
     4. Structural diagram corresponding each requirements.
     5. Individual contributor parts.
     6. Algorithm to approach each and every part of requirements.
## Test Plan
 
This folder contain the test criteria for testing the defined requirements. The folder can be read by following steps.

* Step 1: Corresponding each high level requirements there is a unique test ID present and the test criteria for them.
* Step 2: Since all the things done in the tabular format therefore it is easily to find out what is the input and expected output.
* Step 3: All the requirements contain the basic inputs to pass the criteria and also the corner test cases and boundary test cases for each and every 
        problem requirements.

## Implementation

This folder contain the actual implementation part in form of C coding. All the requirements are covered in this folder according to the folder hierarchy
which is explained below:
* Inc - Contains all the header files of requirements done by each and individual contributors. All the porotype declaration, Macros definition and Global variable declaration are done here only.

* Src - This folder contain the corresponding C file for each and every problem statements done by the individual contributors. In this all the definition of the corresponding function are included.

* Test- This folder have all the individual test cases done by the contributor. The files contain all the test condition as given in the Test plan folder with boundary cases and corner test cases. In this we have used the a test framework known as unity test frame.

* Unity - This is a package which help to automate the checking of test cases. 

* Project main- Files contain the actual starting position from where the execution start begin.

* Makefile - This is the file which is responsible for integrating all the header, source, and test cases file into one so that all the files get executed successfully. This is where our linker and compiler work for creating the final executable file.