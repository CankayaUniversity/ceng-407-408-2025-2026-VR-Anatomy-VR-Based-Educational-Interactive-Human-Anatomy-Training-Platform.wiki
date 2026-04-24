# VR Anatomy – Testing & Validation

---

## 1. Introduction

### 1.1 Version Control

| Version No | Description of Changes | Date |
|---|---|---|
| 1.0 | First version of the test plan document | April 23, 2026 |

---

### 1.2 Overview

The current document describes the test plan, test design, and test cases related to the VR Anatomy
project. Testing is performed to verify the proper functioning of the system in the virtual reality
environment, especially the process of visualizing body organs, navigating through virtual space,
interacting with objects, AI-supported chatbot, and providing learning opportunities.

---

### 1.3 Scope

This document covers the functional testing of major features of the VR Anatomy application,
including the visualization of the anatomical model, selecting objects, navigating through scenes, menu
interaction, chatbot responses, and quizzes. It will also cover pass/fail criteria and test cases for
implemented modules.

---

### 1.4 Terminology

| Acronym | Definition |
|---|---|
| VR | Virtual Reality |
| FE | Free Explore |
| QZ | Quiz Module |
| CB | Chatbot |
| SN | Scene Navigation |
| MI | Menu Interaction |
| TC | Test Case |

---

## 2. Features to be Tested

This section lists and gives a brief description of all the major features to be tested.  For each major feature there will be a Test Design Specification added at the end of this document.

### 2.1 Free Explore (FE)
This feature enables users to interact with anatomical structure using VR controllers. When the user selects a structure, the system highlights it and may display related information.

### 2.2 Quiz Module (QZ)
This feature provides quiz-based interaction to reinforce anatomical knowledge. Users can answer questions and receive feedback based on their selections.

### 2.3 Chatbot (CB)
This feature allows users to communicate with an AI-based chatbot about anatomy using voice input and output. The chatbot is supported by an interactive avatar that provides visual feedback during interaction.

### 2.4 Scene Navigation (SN)
This feature enables movement between scenes or sections of the application. It ensures that transitions between modules are correctly handled.

### 2.5 Menu Interaction (MI)
This feature includes the main menu and in-application user interface interactions. It allows the user to start the experience, navigate between options, and access available learning modules.

---

## 3. Features Not to be Tested

•	The “Learning Mode” feature is currently under development and is not included in the testing process at this stage.

---

## 4. Item Pass/Fail Criteria

When the real output of the software is found to be the same as the predicted output mentioned in the test case, then the test case is said to have passed. When there is a difference between the expected and actual behavior of the software system, then the test case fails.

### 4.1 Exit Criteria

Testing is considered successful when all planned test cases are executed, at least 90% of the test cases pass, and no critical functional errors remain in the application. High-priority test cases must pass before final submission.

---

## 5. References

[1] 	VR Anatomy Literature Review, Version 1.0, 2026

[2] 	VR Anatomy Product Vision & Scope Document, Version 1.0, 2026

[3] 	VR Anatomy System Architecture & Design Decisions Document, Version 1.0, 2026

[4] 	VR Anatomy Implementation Details Document, Version 1.0, 2026

[5] 	VR Anatomy Project Report (CENG 407), 2026 

---

## 6. Test Design Specifications

### 6.1 Free Explore (FE)

#### 6.1.1 Subfeatures to be tested

##### 6.1.1.1 Highlighting selected region (FE.HL)
After the user selects a specific anatomical region, this subfeature allows the system to display the related anatomical view. The surrounding structures gradually become transparent, while the selected region is visually emphasized for detailed examination.

##### 6.1.1.2 Displaying structure information (FE.DI)
This subfeature shows the corresponding name after anatomical structure selection.

##### 6.1.1.3 Info Screen (FE.IS)
This subfeature displays an information screen that explains VR controller usage before the user begins exploration.

#### 6.1.2 Requirements
**R1:** The system shall display a focused anatomical view when a region is selected and visually emphasize the selected region while surrounding structures become transparent.

**R2:** The system shall display the name or related information of the selected anatomical structure.

**R3:** The system shall display an instructional information screen explaining VR controller usage before the exploration phase begins.

#### 6.1.3 Test Cases

| TC ID | Requirements | Priority | Scenario Description |
|---|---|---|---|
| FE.HL.01 | R1 | H | Select an anatomical region and verify that the system displays the focused view with surrounding structures becoming transparent |
| FE.HL.02 | R1 | M | Select different anatomical regions and verify that the correct region is emphasized each time |
| FE.DI.01 | R2 | H | Select an anatomical structure and verify that its name is displayed |
| FE.IS.01 | R3 | H | Enter Free Explore mode and verify that the instruction screen is displayed before interaction |
| FE.IS.02 | R3 | M | Proceed from the instruction screen and verify that exploration starts correctly |
| FE.IS.03 | R3 | L | Skip the instruction screen and verify system behavior |

---

### 6.2 Quiz Module (QZ)

#### 6.2.1 Subfeatures to be tested

##### 6.2.1.1 Quiz Introduction Screen (QZ.IN)
This subfeature displays an informational card before the quiz begins, providing details about the quiz flow and instructions to the user.

##### 6.2.1.2 Countdown Mechanism (QZ.CD)
This subfeature initiates a countdown before the quiz starts, allowing the user to prepare before answering questions.

##### 6.2.1.3 Answer Evaluation and Feedback (QZ.AF)
This subfeature evaluates the user’s answer and provides immediate visual feedback. Correct answers are highlighted in green, while incorrect answers are highlighted in red, followed by an informational card explaining the correct answer.

##### 6.2.1.4 Time Management (QZ.TM)
This subfeature tracks the time allocated for each question. If the user fails to answer within the given time, the question is marked as unanswered.

##### 6.2.1.5 Hint System (QZ.HS)
This subfeature provides a hint option if the user does not respond within a certain time, assisting the user in answering the question.

##### 6.2.1.6 Result Analysis (QZ.RA)
This subfeature generates an analysis of the user’s performance after the quiz is completed, based on their answers.

##### 6.2.1.7 Adaptive Question Difficulty (QZ.AD)
This subfeature dynamically adjusts the difficulty of questions. Initially, medium-level questions from different topics are presented. Based on the user's performance, subsequent questions are selected as easy or hard, depending on correctness.

#### 6.2.2 Requirements
**R4:** The system shall display an informational screen before the quiz begins, providing instructions and details about the quiz.

**R5:** The system shall initiate a countdown before the quiz starts.

**R6:** The system shall evaluate the user’s answer and provide immediate visual feedback indicating whether the answer is correct or incorrect.

**R7:** The system shall display an informational explanation for incorrect answers.

**R8:** The system shall limit the time allocated for each question.

**R9:** The system shall mark a question as unanswered if the user fails to respond within the given time.

**R10:** The system shall provide a hint option if the user does not answer within a specified time.

**R11:** The system shall generate a performance analysis based on the user’s answers after the quiz is completed.

**R12:** The system shall present initial questions at medium difficulty from different topics.

**R13:** The system shall adjust subsequent question difficulty based on the user’s previous answers.

#### 6.2.3 Test Cases

| TC ID | Requirements | Priority | Scenario Description |
|---|---|---|---|
| QZ.IN.01 | R4 | H | Start the quiz and verify that an informational screen is displayed before the quiz begins |
| QZ.CD.01 | R5 | H | Proceed from the introduction screen and verify that a countdown is displayed before the first question appears |
| QZ.AF.01 | R6 | H | Answer a question correctly and verify that the selected option is highlighted in green |
| QZ.AF.02 | R6,R7| H | Answer a question incorrectly and verify that the selected option is highlighted in red and an explanation card is displayed |
| QZ.AF.03 | R7 | M | Verify that the explanation card shown after an incorrect answer matches the correct answer and related information |
| QZ.TM.01 | R8 | H | Start a question and verify that the system applies a time limit for answering |
| QZ.TM.02 | R9 | H | Do not answer a question until the time expires and verify that the question is marked as unanswered |
| QZ.HS.01 | R10 | H | Wait for a certain period without answering and verify that the hint button appears |
| QZ.RA.01 | R11 | H | Complete the quiz and verify that a performance analysis screen is displayed based on the user’s answers |
| QZ.RA.02 | R11 | M | Complete the quiz with different answer patterns and verify that the analysis result changes accordingly |
| QZ.AD.01 | R12 | H | Start the quiz and verify that the initial questions are medium-level questions selected from different topics |
| QZ.AD.02 | R13 | H | Answer topic questions correctly and verify that the following questions become harder |
| QZ.AD.03 | R13 | H | Answer topic questions incorrectly and verify that the following questions become easier |

---

### 6.3 Chatbot (CB)

#### 6.3.1 Subfeatures to be tested

##### 6.3.1.1 Instruction Screen (CB.IS)
This subfeature displays an information screen before the chatbot interaction begins.

##### 6.3.1.2 Speech-to-Text Input (CB.ST)
This subfeature converts the user’s spoken input into text when the user presses the talk button, allowing voice-based interaction with the chatbot.

##### 6.3.1.3 Automatic Question Submission (CB.AS)
This subfeature automatically submits the user’s question when the spoken input ends with the command “cevapla,” enabling hands-free interaction.

##### 6.3.1.4 Manual Question Submission (CB.MS)
This subfeature allows the user to manually send the recognized text as a question by pressing the ask button if automatic submission is not triggered.

##### 6.3.1.5 AI-Based Response Generation (CB.AR)
This subfeature sends the user’s question to the AI-based Gemini model in the background and retrieves the generated response.

##### 6.3.1.6 Avatar-Supported Response Display (CB.AV)
This subfeature presents the chatbot response together with the avatar, providing a visual representation of the interaction.

##### 6.3.1.7 Audio Response Output (CB.AO)
This subfeature enables the avatar to explain the chatbot’s response through voice output when the user presses the listen button.

#### 6.3.2 Requirements
**R14:** The system shall display an instructional screen explaining the chatbot interface and button functionalities before the interaction begins.

**R15:** The system shall convert the user’s spoken input into text when the talk button is pressed.

**R16:** The system shall automatically submit the user’s question when the spoken input ends with the command “cevapla.”

**R17:** The system shall allow the user to manually submit the recognized text by pressing the ask button.

**R18:** The system shall send the user’s question to a Gemini-based AI model and retrieve a generated response.

**R19:** The system shall display the chatbot’s response together with the avatar.

**R20:** The system shall provide an audio output of the chatbot’s response when the listen button is pressed.

#### 6.3.3 Test Cases

| TC ID | Requirements | Priority | Scenario Description |
|---|---|---|---|
| CB.IS.01 | R14 | H | Enter the chatbot module and verify that an instructional screen explaining the interface and button functions is displayed before interaction begins |
| CB.ST.01 | R15 | H | Press the talk button, speak a question, and verify that the spoken input is converted into text |
| CB.ST.02 | R15 | M | Speak different anatomy-related questions and verify that the recognized text is displayed correctly |
| CB.AS.01 | R16 | H | Press the talk button, speak a question ending with “cevapla,” and verify that the system automatically submits the question |
| CB.AS.02 | R16 | M | Speak a question without ending it with “cevapla” and verify that the system does not automatically submit it |
| CB.MS.01 | R17 | H | Press the talk button, speak a question without saying “cevapla,” then press the ask button and verify that the question is submitted manually |
| CB.AR.01 | R18 | H | Submit an anatomy-related question and verify that the system sends it to the Gemini-based AI model and receives a response |
| CB.AR.02 | R18 | M | Submit multiple questions and verify that the system generates responses for each of them |
| CB.AV.01 | R19 | H | Submit a question and verify that the chatbot response is displayed together with the avatar |
| CB.AV.02 | R19 | M | Verify that the avatar remains visible during the response display |
| CB.AO.01 | R20 | H | Press the listen button after receiving a response and verify that the system provides audio output of the response |
| CB.AO.02 | R20 | H | Verify that the audio output matches the displayed chatbot response when the listen button is pressed |

---

### 6.4 Scene Navigation (SN)

#### 6.4.1 Subfeatures to be tested

##### 6.4.1.1 Scene Transition from Menu (SN.MT)
This subfeature allows the user to navigate from the main menu to the related scene by selecting the corresponding option.

##### 6.4.1.2 In-Scene Navigation (SN.IN)
This subfeature allows the user to move between different sections or scenes within the application through available navigation controls.

##### 6.4.1.3 Return to Menu (SN.RM)
This subfeature allows the user to return to the main menu from an active scene using the defined input or navigation option.

#### 6.4.2 Requirements
**R21:** The system shall allow the user to navigate from the main menu to the corresponding scene by selecting the related option.

**R22:** The system shall allow the user to navigate between different sections or scenes within the application using the available navigation controls.

**R23:** The system shall allow the user to return to the main menu from an active scene using the defined input or navigation option.

#### 6.4.3 Test Cases

| TC ID | Requirements | Priority | Scenario Description |
|---|---|---|---|
| SN.MT.01 | R21 | H | Verify that selecting an option from the main menu opens the correct scene |
| SN.IN.01 | R22 | H | Verify that the user can navigate between scenes or sections using available controls |
| SN.RM.01 | R23 | H | Verify that the user can return to the main menu from an active scene |
| SN.RM.02 | R23 | M | Verify that the main menu is loaded correctly after returning from different active scenes |

---

### 6.5 Menu Interaction (MI)

#### 6.5.1 Subfeatures to be tested

##### 6.5.1.1 Intro / Onboarding Screen (MI.IN)
This subfeature displays an introductory scene at the start of the application, which can be skipped by the user and is shown only once per session.

##### 6.5.1.2 Menu Display (MI.MD)
This subfeature ensures that the main menu is displayed correctly and all menu elements are visible and accessible to the user.

##### 6.5.1.3 Menu Option Selection (MI.OS)
This subfeature allows the user to select menu options using the VR controller and interact with the menu interface.

##### 6.5.1.4 Button Functionality (MI.BF)
This subfeature ensures that each menu button performs its intended action when selected by the user.

##### 6.5.1.5 Menu Flow Control (MI.FC)
This subfeature ensures that the user can navigate through the menu smoothly and access different parts of the application without errors.

#### 6.5.2 Requirements
**R24:** The system shall display an introductory scene when the application is launched and allow the user to either watch or skip it.

**R25:** The system shall display the main menu correctly with all menu elements visible and accessible to the user.

**R26:** The system shall allow the user to select menu options using the VR controller.

**R27:** The system shall perform the intended action of each menu button when selected by the user.

**R28:** The system shall allow the user to navigate through the menu smoothly and access different parts of the application without errors.

#### 6.5.3 Test Cases

| TC ID | Requirements | Priority | Scenario Description |
|---|---|---|---|
| MI.IN.01 | R24 | H | Verify that the introductory scene is displayed when the application starts |
| MI.IN.02 | R24 | H | Verify that the user can skip the introductory scene and access the main menu |
| MI.MD.01 | R25 | H | Verify that the main menu is displayed correctly |
| MI.OS.01 | R26 | H | Verify that the user can select menu options using the VR controller |
| MI.BF.01 | R27 | H | Verify that each menu button performs its intended action |
| MI.FC.01 | R28 | H | Verify that the user can navigate through the menu and access different parts of the application without errors |

---

## 7. Detailed Test Cases

### 7.1 FE.HL.01

| Field | Value |
|---|---|
| TC_ID | FE.HL.01 |
| Purpose | Verify that the selected anatomical region is displayed in a focused view and emphasized visually. |
| Requirements | R1 |
| Priority | High |
| Estimated Time Needed | 3 Minutes |
| Dependency | The Free Explore scene and anatomical models must be loaded correctly. |
| Setup | The application is running, and the user is in Free Explore mode. |
| Procedure | [A01] Enter Free Explore mode.<br>[A02] Select an anatomical region using the VR controller.<br>[V01] Observe the displayed anatomical view.<br>[V02] Check whether surrounding structures become transparent.<br>[V03] Verify that the selected region is visually emphasized. |
| Cleanup | Return to the initial state or deselect the region. |

---

### 7.2 FE.HL.02

| Field | Value |
|---|---|
| TC_ID | FE.HL.02 |
| Purpose | Verify that different anatomical regions are correctly emphasized when selected. |
| Requirements | R1 |
| Priority | Medium |
| Estimated Time Needed | 4 Minutes |
| Dependency | FE.HL.01 should pass. |
| Setup | User is in Free Explore mode. |
| Procedure | [A01] Select one anatomical region.<br>[A02] Observe the highlighted area.<br>[A03] Select a different anatomical region.<br>[V01] Verify that the newly selected region is emphasized.<br>[V02] Verify that the previous selection is no longer emphasized. |
| Cleanup | Reset the selection. |

---

### 7.3 FE.DI.01

| Field | Value |
|---|---|
| TC_ID | FE.DI.01 |
| Purpose | Verify that the name of the selected anatomical structure is displayed. |
| Requirements | R2 |
| Priority | High |
| Estimated Time Needed | 2 Minutes |
| Dependency | The anatomical selection system must be functional. |
| Setup | User is in Free Explore mode. |
| Procedure | [A01] Select an anatomical structure.<br>[V01] Observe the displayed information.<br>[V02] Verify that the name of the selected structure appears on the screen. |
| Cleanup | Deselect the structure. |

---

### 7.4 FE.IS.01

| Field | Value |
|---|---|
| TC_ID | FE.IS.01 |
| Purpose | Verify that the instruction screen is displayed before interaction begins. |
| Requirements | R3 |
| Priority | High |
| Estimated Time Needed | 2 Minutes |
| Dependency | Application must be able to enter Free Explore mode. |
| Setup | Application is at the main menu. |
| Procedure | [A01] Select Free Explore mode from the menu.<br>[V01] Observe whether the instruction screen appears.<br>[V02] Verify that controller usage information is displayed. |
| Cleanup | Proceed to the next screen. |

---

### 7.5 FE.IS.02

| Field | Value |
|---|---|
| TC_ID | FE.IS.02 |
| Purpose | Verify that the system correctly transitions to exploration after the instruction screen. |
| Requirements | R3 |
| Priority | Medium |
| Estimated Time Needed | 2 Minutes |
| Dependency | FE.IS.01 should pass. |
| Setup | Instruction screen is displayed. |
| Procedure | [A01] Continue from the instruction screen.<br>[V01] Observe whether the exploration mode starts.<br>[V02] Verify that the system becomes interactive. |
| Cleanup | Return to menu if needed. |

---

### 7.6 FE.IS.03

| Field | Value |
|---|---|
| TC_ID | FE.IS.03 |
| Purpose | Verify system behavior when the instruction screen is skipped. |
| Requirements | R3 |
| Priority | Low |
| Estimated Time Needed | 2 Minutes |
| Dependency | Instruction screen must support skipping. |
| Setup | Instruction screen is displayed. |
| Procedure | [A01] Skip the instruction screen.<br>[V01] Observe system behavior.<br>[V02] Verify that the exploration mode starts correctly. |
| Cleanup | Return to menu. |