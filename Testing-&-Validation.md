# 1. Introduction

## 1.1 Version Control

| Version No | Description of Changes | Date |
|---|---|---|
| 1.0 | First version of the test plan document | April 23, 2026 |

---

## 1.2 Overview

The current document describes the test plan, test design, and test cases related to the VR Anatomy
project. Testing is performed to verify the proper functioning of the system in the virtual reality
environment, especially the process of visualizing body organs, navigating through virtual space,
interacting with objects, AI-supported chatbot, and providing learning opportunities.

---

## 1.3 Scope

This document covers the functional testing of major features of the VR Anatomy application,
including the visualization of the anatomical model, selecting objects, navigating through scenes, menu
interaction, chatbot responses, and quizzes. It will also cover pass/fail criteria and test cases for
implemented modules.

---

## 1.4 Terminology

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

# 2. Features to be Tested

This section lists and gives a brief description of all the major features to be tested.  For each major feature there will be a Test Design Specification added at the end of this document.

## 2.1 Free Explore (FE)
This feature enables users to interact with anatomical structure using VR controllers. When the user selects a structure, the system highlights it and may display related information.

## 2.2 Quiz Module (QZ)
This feature provides quiz-based interaction to reinforce anatomical knowledge. Users can answer questions and receive feedback based on their selections.

## 2.3 Chatbot (CB)
This feature allows users to communicate with an AI-based chatbot about anatomy using voice input and output. The chatbot is supported by an interactive avatar that provides visual feedback during interaction.

## 2.4 Scene Navigation (SN)
This feature enables movement between scenes or sections of the application. It ensures that transitions between modules are correctly handled.

## 2.5 Menu Interaction (MI)
This feature includes the main menu and in-application user interface interactions. It allows the user to start the experience, navigate between options, and access available learning modules.

---

# 3. Features Not to be Tested

•	The “Learning Mode” feature is currently under development and is not included in the testing process at this stage.

---

# 4. Item Pass/Fail Criteria

When the real output of the software is found to be the same as the predicted output mentioned in the test case, then the test case is said to have passed. When there is a difference between the expected and actual behavior of the software system, then the test case fails.

## 4.1 Exit Criteria

Testing is considered successful when all planned test cases are executed, at least 90% of the test cases pass, and no critical functional errors remain in the application. High-priority test cases must pass before final submission.

---

# 5. References

[1] 	VR Anatomy Literature Review, Version 1.0, 2026

[2] 	VR Anatomy Product Vision & Scope Document, Version 1.0, 2026

[3] 	VR Anatomy System Architecture & Design Decisions Document, Version 1.0, 2026

[4] 	VR Anatomy Implementation Details Document, Version 1.0, 2026

[5] 	VR Anatomy Project Report (CENG 407), 2026 

---

# 6. Test Design Specifications

## 6.1 Free Explore (FE)

### 6.1.1 Subfeatures to be tested

#### 6.1.1.1 Highlighting selected region (FE.HL)
After the user selects a specific anatomical region, this subfeature allows the system to display the related anatomical view. The surrounding structures gradually become transparent, while the selected region is visually emphasized for detailed examination.

#### 6.1.1.2 Displaying structure information (FE.DI)
This subfeature shows the corresponding name after anatomical structure selection.

#### 6.1.1.3 Info Screen (FE.IS)
This subfeature displays an information screen that explains VR controller usage before the user begins exploration.

### 6.1.2 Requirements
**R1:** The system shall display a focused anatomical view when a region is selected and visually emphasize the selected region while surrounding structures become transparent.

**R2:** The system shall display the name or related information of the selected anatomical structure.

**R3:** The system shall display an instructional information screen explaining VR controller usage before the exploration phase begins.

### 6.1.3 Test Cases

| TC ID | Requirements | Priority | Scenario Description |
|---|---|---|---|
| FE.HL.01 | R1 | H | Select an anatomical region and verify that the system displays the focused view with surrounding structures becoming transparent |
| FE.HL.02 | R1 | M | Select different anatomical regions and verify that the correct region is emphasized each time |
| FE.DI.01 | R2 | H | Select an anatomical structure and verify that its name is displayed |
| FE.IS.01 | R3 | H | Enter Free Explore mode and verify that the instruction screen is displayed before interaction |
| FE.IS.02 | R3 | M | Proceed from the instruction screen and verify that exploration starts correctly |
| FE.IS.03 | R3 | L | Skip the instruction screen and verify system behavior |

---

## 6.2 Quiz Module (QZ)

### 6.2.1 Subfeatures to be tested

#### 6.2.1.1 Quiz Introduction Screen (QZ.IN)
This subfeature displays an informational card before the quiz begins, providing details about the quiz flow and instructions to the user.

#### 6.2.1.2 Countdown Mechanism (QZ.CD)
This subfeature initiates a countdown before the quiz starts, allowing the user to prepare before answering questions.

#### 6.2.1.3 Answer Evaluation and Feedback (QZ.AF)
This subfeature evaluates the user’s answer and provides immediate visual feedback. Correct answers are highlighted in green, while incorrect answers are highlighted in red, followed by an informational card explaining the correct answer.

#### 6.2.1.4 Time Management (QZ.TM)
This subfeature tracks the time allocated for each question. If the user fails to answer within the given time, the question is marked as unanswered.

#### 6.2.1.5 Hint System (QZ.HS)
This subfeature provides a hint option if the user does not respond within a certain time, assisting the user in answering the question.

#### 6.2.1.6 Result Analysis (QZ.RA)
This subfeature generates an analysis of the user’s performance after the quiz is completed, based on their answers.

#### 6.2.1.7 Adaptive Question Difficulty (QZ.AD)
This subfeature dynamically adjusts the difficulty of questions. Initially, medium-level questions from different topics are presented. Based on the user's performance, subsequent questions are selected as easy or hard, depending on correctness.

### 6.2.2 Requirements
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

### 6.2.3 Test Cases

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

## 6.3 Chatbot (CB)

### 6.3.1 Subfeatures to be tested

#### 6.3.1.1 Instruction Screen (CB.IS)
This subfeature displays an information screen before the chatbot interaction begins.

#### 6.3.1.2 Speech-to-Text Input (CB.ST)
This subfeature converts the user’s spoken input into text when the user presses the talk button, allowing voice-based interaction with the chatbot.

#### 6.3.1.3 Automatic Question Submission (CB.AS)
This subfeature automatically submits the user’s question when the spoken input ends with the command “cevapla,” enabling hands-free interaction.

#### 6.3.1.4 Manual Question Submission (CB.MS)
This subfeature allows the user to manually send the recognized text as a question by pressing the ask button if automatic submission is not triggered.

#### 6.3.1.5 AI-Based Response Generation (CB.AR)
This subfeature sends the user’s question to the AI-based Gemini model in the background and retrieves the generated response.

#### 6.3.1.6 Avatar-Supported Response Display (CB.AV)
This subfeature presents the chatbot response together with the avatar, providing a visual representation of the interaction.

#### 6.3.1.7 Audio Response Output (CB.AO)
This subfeature enables the avatar to explain the chatbot’s response through voice output when the user presses the listen button.

### 6.3.2 Requirements
**R14:** The system shall display an instructional screen explaining the chatbot interface and button functionalities before the interaction begins.

**R15:** The system shall convert the user’s spoken input into text when the talk button is pressed.

**R16:** The system shall automatically submit the user’s question when the spoken input ends with the command “cevapla.”

**R17:** The system shall allow the user to manually submit the recognized text by pressing the ask button.

**R18:** The system shall send the user’s question to a Gemini-based AI model and retrieve a generated response.

**R19:** The system shall display the chatbot’s response together with the avatar.

**R20:** The system shall provide an audio output of the chatbot’s response when the listen button is pressed.

### 6.3.3 Test Cases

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

## 6.4 Scene Navigation (SN)

### 6.4.1 Subfeatures to be tested

#### 6.4.1.1 Scene Transition from Menu (SN.MT)
This subfeature allows the user to navigate from the main menu to the related scene by selecting the corresponding option.

#### 6.4.1.2 In-Scene Navigation (SN.IN)
This subfeature allows the user to move between different sections or scenes within the application through available navigation controls.

#### 6.4.1.3 Return to Menu (SN.RM)
This subfeature allows the user to return to the main menu from an active scene using the defined input or navigation option.

### 6.4.2 Requirements
**R21:** The system shall allow the user to navigate from the main menu to the corresponding scene by selecting the related option.

**R22:** The system shall allow the user to navigate between different sections or scenes within the application using the available navigation controls.

**R23:** The system shall allow the user to return to the main menu from an active scene using the defined input or navigation option.

### 6.4.3 Test Cases

| TC ID | Requirements | Priority | Scenario Description |
|---|---|---|---|
| SN.MT.01 | R21 | H | Verify that selecting an option from the main menu opens the correct scene |
| SN.IN.01 | R22 | H | Verify that the user can navigate between scenes or sections using available controls |
| SN.RM.01 | R23 | H | Verify that the user can return to the main menu from an active scene |
| SN.RM.02 | R23 | M | Verify that the main menu is loaded correctly after returning from different active scenes |

---

## 6.5 Menu Interaction (MI)

### 6.5.1 Subfeatures to be tested

#### 6.5.1.1 Intro / Onboarding Screen (MI.IN)
This subfeature displays an introductory scene at the start of the application, which can be skipped by the user and is shown only once per session.

#### 6.5.1.2 Menu Display (MI.MD)
This subfeature ensures that the main menu is displayed correctly and all menu elements are visible and accessible to the user.

#### 6.5.1.3 Menu Option Selection (MI.OS)
This subfeature allows the user to select menu options using the VR controller and interact with the menu interface.

#### 6.5.1.4 Button Functionality (MI.BF)
This subfeature ensures that each menu button performs its intended action when selected by the user.

#### 6.5.1.5 Menu Flow Control (MI.FC)
This subfeature ensures that the user can navigate through the menu smoothly and access different parts of the application without errors.

### 6.5.2 Requirements
**R24:** The system shall display an introductory scene when the application is launched and allow the user to either watch or skip it.

**R25:** The system shall display the main menu correctly with all menu elements visible and accessible to the user.

**R26:** The system shall allow the user to select menu options using the VR controller.

**R27:** The system shall perform the intended action of each menu button when selected by the user.

**R28:** The system shall allow the user to navigate through the menu smoothly and access different parts of the application without errors.

### 6.5.3 Test Cases

| TC ID | Requirements | Priority | Scenario Description |
|---|---|---|---|
| MI.IN.01 | R24 | H | Verify that the introductory scene is displayed when the application starts |
| MI.IN.02 | R24 | H | Verify that the user can skip the introductory scene and access the main menu |
| MI.MD.01 | R25 | H | Verify that the main menu is displayed correctly |
| MI.OS.01 | R26 | H | Verify that the user can select menu options using the VR controller |
| MI.BF.01 | R27 | H | Verify that each menu button performs its intended action |
| MI.FC.01 | R28 | H | Verify that the user can navigate through the menu and access different parts of the application without errors |

---

# 7. Detailed Test Cases

## 7.1 FE.HL.01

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

## 7.2 FE.HL.02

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

## 7.3 FE.DI.01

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

## 7.4 FE.IS.01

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

## 7.5 FE.IS.02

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

## 7.6 FE.IS.03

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

---

## 7.7 QZ.IN.01

| Field | Value |
|---|---|
| TC_ID | QZ.IN.01 |
| Purpose | Verify that an informational screen is displayed before the quiz begins. |
| Requirements | R4 |
| Priority | High |
| Estimated Time Needed | 2 Minutes |
| Dependency | The quiz module should be accessible from the menu. |
| Setup | The application is running and the user is on the menu screen. |
| Procedure | [A01] Open the quiz module from the menu.<br>[V01] Observe whether an informational screen appears before the quiz starts.<br>[V02] Verify that the screen provides quiz-related instructions and information. |
| Cleanup | Proceed to the next screen. |

---

## 7.8 QZ.CD.01


| Field | Value |
|---|---|
| TC_ID | QZ.CD.01 |
| Purpose | Verify that a countdown is displayed before the first question appears. |
| Requirements | R5 |
| Priority | High |
| Estimated Time Needed | 1 Minute |
| Dependency | QZ.IN.01 should pass. |
| Setup | The informational screen is displayed. |
| Procedure | [A01] Continue from the informational screen.<br>[V01] Observe whether a countdown starts before the first question appears.<br>[V02] Verify that the first question is displayed immediately after the countdown ends. |
| Cleanup | Continue the quiz. |

---

## 7.9 QZ.AF.01

| Field | Value |
|---|---|
| TC_ID | QZ.AF.01 |
| Purpose | Verify that the selected option is highlighted in green when the user answers correctly. |
| Requirements | R6 |
| Priority | High |
| Estimated Time Needed | 3 Minutes |
| Dependency | The quiz question and answer options should be displayed correctly. |
| Setup | A quiz question is active on the screen. |
| Procedure | [A01] Read the displayed quiz question.<br>[A02] Select the correct answer option.<br>[V01] Observe the selected option after answering.<br>[V02] Verify that the selected option is highlighted in green. |
| Cleanup | Proceed to the next question. |


---

## 7.10 QZ.AF.02

| Field | Value |
|---|---|
| TC_ID | QZ.AF.02 |
| Purpose | Verify that the selected option is highlighted in red and an explanation card is displayed when the user answers incorrectly. |
| Requirements | R6, R7 |
| Priority | High |
| Estimated Time Needed | 3 Minutes |
| Dependency | The quiz question and answer options should be displayed correctly. |
| Setup | A quiz question is active on the screen. |
| Procedure | [A01] Read the displayed quiz question.<br>[A02] Select an incorrect answer option.<br>[V01] Observe the selected option after answering.<br>[V02] Verify that the selected option is highlighted in red.<br>[V03] Verify that an explanation card is displayed after the incorrect answer. |
| Cleanup | Close the explanation card and continue the quiz. |

---

## 7.11 QZ.AF.03

| Field | Value |
|---|---|
| TC_ID | QZ.AF.03 |
| Purpose | Verify that the explanation card shown after an incorrect answer matches the correct answer and related information. |
| Requirements | R7 |
| Priority | Medium |
| Estimated Time Needed | 3 Minutes |
| Dependency | QZ.AF.02 should pass. |
| Setup | An explanation card is displayed after an incorrect answer. |
| Procedure | [A01] Answer a question incorrectly.<br>[V01] Observe the explanation card displayed on the screen.<br>[V02] Verify that the explanation card includes the correct answer.<br>[V03] Verify that the explanation content is related to the question. |
| Cleanup | Close the explanation card. |

---

## 7.12 QZ.TM.01

| Field | Value |
|---|---|
| TC_ID | QZ.TM.01 |
| Purpose | Verify that the system applies a time limit for answering each question. |
| Requirements | R8 |
| Priority | High |
| Estimated Time Needed | 1 Minute |
| Dependency | A quiz question should be active on the screen. |
| Setup | The quiz has started and a question is displayed. |
| Procedure | [A01] Start a quiz question.<br>[V01] Observe the question screen.<br>[V02] Verify that the system displays or applies a time limit for answering. |
| Cleanup | Proceed to the next question or return to the quiz flow. |

---

## 7.13 QZ.TM.02

| Field | Value |
|---|---|
| TC_ID | QZ.TM.02 |
| Purpose | Verify that a question is marked as unanswered when the time expires. |
| Requirements | R9 |
| Priority | High |
| Estimated Time Needed | 1 Minute |
| Dependency | QZ.TM.01 should pass. |
| Setup | A timed quiz question is displayed. |
| Procedure | [A01] Start the question and do not select any answer.<br>[A02] Wait until the time expires.<br>[V01] Observe the result after the timer ends.<br>[V02] Verify that the question is marked as unanswered. |
| Cleanup | Proceed to the next question. |

---

## 7.14 QZ.HS.01

| Field | Value |
|---|---|
| TC_ID | QZ.HS.01 |
| Purpose | Verify that the hint button appears after a certain period without answering. |
| Requirements | R10 |
| Priority | High |
| Estimated Time Needed | 1 Minute |
| Dependency | A quiz question should remain unanswered for a certain duration. |
| Setup | A quiz question is displayed on the screen. |
| Procedure | [A01] Start a quiz question.<br>[A02] Do not answer the question for a certain period.<br>[V01] Observe the screen while waiting.<br>[V02] Verify that the hint button appears after the required waiting time. |
| Cleanup | Continue the quiz. |

---

## 7.15 QZ.RA.01

| Field | Value |
|---|---|
| TC_ID | QZ.RA.01 |
| Purpose | Verify that a performance analysis screen is displayed based on the user’s answers after the quiz is completed. |
| Requirements | R11 |
| Priority | High |
| Estimated Time Needed | 5 Minutes |
| Dependency | The quiz should be completed. |
| Setup | The user is at the final stage of the quiz. |
| Procedure | [A01] Complete all quiz questions.<br>[V01] Observe the screen shown after the quiz ends.<br>[V02] Verify that a performance analysis screen is displayed.<br>[V03] Verify that the analysis is based on the user’s answers. |
| Cleanup | Return to the menu. |


---

## 7.16 QZ.RA.02

| Field | Value |
|---|---|
| TC_ID | QZ.RA.02 |
| Purpose | Verify that the analysis result changes according to different answer patterns. |
| Requirements | R11 |
| Priority | Medium |
| Estimated Time Needed | 5 Minutes |
| Dependency | QZ.RA.01 should pass. |
| Setup | The quiz can be repeated with different answer patterns. |
| Procedure | [A01] Complete the quiz with mostly correct answers.<br>[V01] Observe the analysis result.<br>[A02] Restart the quiz.<br>[A03] Complete the quiz with mostly incorrect or unanswered questions.<br>[V02] Observe the new analysis result.<br>[V03] Verify that the analysis result changes according to the user’s performance. |
| Cleanup | Return to the menu. |

---

## 7.17 QZ.AD.01

| Field | Value |
|---|---|
| TC_ID | QZ.AD.01 |
| Purpose | Verify that the initial questions are medium-level questions selected from different topics. |
| Requirements | R12 |
| Priority | High |
| Estimated Time Needed | 3 Minutes |
| Dependency | The adaptive quiz system should be active. |
| Setup | The quiz has not started yet. |
| Procedure | [A01] Start the quiz.<br>[V01] Observe the first questions presented by the system.<br>[V02] Verify that the initial questions are medium-level.<br>[V03] Verify that these questions are selected from different topics. |
| Cleanup | Continue the quiz. |

---

## 7.18 QZ.AD.02

| Field | Value |
|---|---|
| TC_ID | QZ.AD.02 |
| Purpose | Verify that the following questions become harder when the user answers correctly. |
| Requirements | R13 |
| Priority | High |
| Estimated Time Needed | 3 Minutes |
| Dependency | QZ.AD.01 should pass. |
| Setup | The quiz is running with adaptive difficulty enabled. |
| Procedure | [A01] Start the quiz.<br>[A02] Answer the initial topic questions correctly.<br>[V01] Observe the difficulty level of the following questions.<br>[V02] Verify that the next questions become harder after correct answers. |
| Cleanup | Continue or finish the quiz. |

---

## 7.19 QZ.AD.03

| Field | Value |
|---|---|
| TC_ID | QZ.AD.03 |
| Purpose | Verify that the following questions become easier when the user answers incorrectly. |
| Requirements | R13 |
| Priority | High |
| Estimated Time Needed | 3 Minutes |
| Dependency | QZ.AD.01 should pass. |
| Setup | The quiz is running with adaptive difficulty enabled. |
| Procedure | [A01] Start the quiz.<br>[A02] Answer the initial topic questions incorrectly.<br>[V01] Observe the difficulty level of the following questions.<br>[V02] Verify that the next questions become easier after incorrect answers. |
| Cleanup | Continue or finish the quiz. |

---

## 7.20 CB.IS.01

| Field | Value |
|---|---|
| TC_ID | CB.IS.01 |
| Purpose | Verify that an instructional screen is displayed before chatbot interaction begins. |
| Requirements | R14 |
| Priority | High |
| Estimated Time Needed | 2 Minutes |
| Dependency | The chatbot module should be accessible. |
| Setup | The application is running and the user is at the main menu. |
| Procedure | [A01] Enter the chatbot module.<br>[V01] Observe whether the instructional screen appears.<br>[V02] Verify that the screen includes explanations about buttons and interaction. |
| Cleanup | Proceed to the chatbot interface. |

---

## 7.21 CB.ST.01

| Field | Value |
|---|---|
| TC_ID | CB.ST.01 |
| Purpose | Verify that spoken input is converted into text using speech-to-text. |
| Requirements | R15 |
| Priority | High |
| Estimated Time Needed | 3 Minutes |
| Dependency | CB.IS.01 should pass. |
| Setup | The chatbot interface is open. |
| Procedure | [A01] Press the talk button.<br>[A02] Speak a question clearly.<br>[V01] Observe the recognized text.<br>[V02] Verify that the spoken input is converted into text correctly. |
| Cleanup | Clear input field if necessary. |

---

## 7.22 CB.ST.02

| Field | Value |
|---|---|
| TC_ID | CB.ST.02 |
| Purpose | Verify that different spoken inputs are correctly converted into text. |
| Requirements | R15 |
| Priority | Medium |
| Estimated Time Needed | 3 Minutes |
| Dependency | CB.ST.01 should pass. |
| Setup | The chatbot interface is open and the talk button is functional. |
| Procedure | [A01] Press the talk button.<br>[A02] Speak an anatomy-related question.<br>[V01] Observe the recognized text.<br>[A03] Repeat the process with a different question.<br>[V02] Verify that the new spoken input is correctly converted into text.<br>[V03] Compare the spoken input with the displayed text for accuracy. |
| Cleanup | Clear input field if necessary. |

---

## 7.23 CB.AS.01

| Field | Value |
|---|---|
| TC_ID | CB.AS.01 |
| Purpose | Verify that the system automatically submits the question when “cevapla” is used. |
| Requirements | R16 |
| Priority | High |
| Estimated Time Needed | 3 Minutes |
| Dependency | CB.ST.01 should pass. |
| Setup | The chatbot interface is active. |
| Procedure | [A01] Press the talk button.<br>[A02] Speak a question ending with “cevapla.”<br>[V01] Observe whether the system automatically submits the question.<br>[V02] Verify that the response is generated without pressing the ask button. |
| Cleanup | Wait for response completion. |

---

## 7.24 CB.AS.02

| Field | Value |
|---|---|
| TC_ID | CB.AS.02 |
| Purpose | Verify that the system does not automatically submit the question when the “cevapla” command is not used. |
| Requirements | R16 |
| Priority | Medium |
| Estimated Time Needed | 3 Minutes |
| Dependency | CB.ST.01 should pass. |
| Setup | The chatbot interface is open and the talk button is functional. |
| Procedure | [A01] Press the talk button.<br>[A02] Speak a question without ending it with “cevapla.”<br>[V01] Observe whether the recognized text appears.<br>[V02] Verify that the system does not automatically submit the question.<br>[V03] Verify that the user can still manually submit the question using the ask button. |
| Cleanup | Clear the input field if necessary. |

---

## 7.25 CB.MS.01

| Field | Value |
|---|---|
| TC_ID | CB.MS.01 |
| Purpose | Verify that the user can manually submit a question. |
| Requirements | R17 |
| Priority | High |
| Estimated Time Needed | 3 Minutes |
| Dependency | CB.ST.01 should pass. |
| Setup | The chatbot interface is open. |
| Procedure | [A01] Press the talk button.<br>[A02] Speak a question without saying “cevapla.”<br>[A03] Press the ask button.<br>[V01] Observe whether the question is submitted.<br>[V02] Verify that the system processes the question correctly. |
| Cleanup | Wait for response. |

---

## 7.26 CB.AR.01

| Field | Value |
|---|---|
| TC_ID | CB.AR.01 |
| Purpose | Verify that the system retrieves a response from the Gemini-based AI model. |
| Requirements | R18 |
| Priority | High |
| Estimated Time Needed | 4 Minutes |
| Dependency | CB.MS.01 or CB.AS.01 should pass. |
| Setup | The chatbot interface is active and connected. |
| Procedure | [A01] Submit an anatomy-related question.<br>[V01] Observe whether a response is generated.<br>[V02] Verify that the system retrieves the response from the AI model.<br>[V03] Verify that the response is relevant to the question. |
| Cleanup | None. |

---

## 7.27 CB.AR.02

| Field | Value |
|---|---|
| TC_ID | CB.AR.02 |
| Purpose | Verify that the system generates responses for multiple submitted questions. |
| Requirements | R18 |
| Priority | Medium |
| Estimated Time Needed | 3 Minutes |
| Dependency | CB.AR.01 should pass. |
| Setup | The chatbot interface is active and connected to the AI model. |
| Procedure | [A01] Submit an anatomy-related question.<br>[V01] Observe the generated response.<br>[A02] Submit a different question.<br>[V02] Observe the new response.<br>[A03] Submit additional questions consecutively.<br>[V03] Verify that each question receives a corresponding response.<br>[V04] Verify that the responses are updated correctly for each input. |
| Cleanup | None. |

---

## 7.28 CB.AV.01

| Field | Value |
|---|---|
| TC_ID | CB.AV.01 |
| Purpose | Verify that the chatbot response is displayed together with the avatar. |
| Requirements | R19 |
| Priority | High |
| Estimated Time Needed | 2 Minutes |
| Dependency | CB.AR.01 should pass. |
| Setup | A chatbot response is available. |
| Procedure | [A01] Submit a question.<br>[V01] Observe the chatbot response.<br>[V02] Verify that the avatar is displayed along with the response.<br>[V03] Verify that the avatar remains visible during interaction. |
| Cleanup | None. |

---

## 7.29 CB.AV.02

| Field | Value |
|---|---|
| TC_ID | CB.AV.02 |
| Purpose | Verify that the avatar remains visible during the response display. |
| Requirements | R19 |
| Priority | Medium |
| Estimated Time Needed | 2 Minutes |
| Dependency | CB.AV.01 should pass. |
| Setup | The chatbot interface is open and a response is available. |
| Procedure | [A01] Submit a question to the chatbot.<br>[V01] Observe the response area during the system response.<br>[V02] Verify that the avatar remains visible while the response is displayed.<br>[V03] Verify that the avatar is not hidden or removed during the interaction. |
| Cleanup | None. |

---

## 7.30 CB.AO.01

| Field | Value |
|---|---|
| TC_ID | CB.AO.01 |
| Purpose | Verify that the system provides audio output of the chatbot response. |
| Requirements | R20 |
| Priority | High |
| Estimated Time Needed | 3 Minutes |
| Dependency | CB.AR.01 should pass. |
| Setup | A chatbot response is displayed. |
| Procedure | [A01] Press the listen button.<br>[V01] Observe whether audio output starts.<br>[V02] Verify that the response is spoken clearly. |
| Cleanup | Stop audio playback if needed. |

---

## 7.31 CB.AO.02

| Field | Value |
|---|---|
| TC_ID | CB.AO.02 |
| Purpose | Verify that the audio output matches the displayed chatbot response. |
| Requirements | R20 |
| Priority | High |
| Estimated Time Needed | 3 Minutes |
| Dependency | CB.AO.01 should pass. |
| Setup | A chatbot response is available. |
| Procedure | [A01] Press the listen button.<br>[V01] Listen to the audio output.<br>[V02] Compare the spoken output with the displayed text.<br>[V03] Verify that both outputs match. |
| Cleanup | None. |

---

## 7.32 SN.MT.01

| Field | Value |
|---|---|
| TC_ID | SN.MT.01 |
| Purpose | Verify that selecting an option from the main menu opens the correct scene. |
| Requirements | R21 |
| Priority | High |
| Estimated Time Needed | 2 Minutes |
| Dependency | Menu Interaction test cases should pass. |
| Setup | The application is running and the main menu is displayed. |
| Procedure | [A01] Open the main menu.<br>[A02] Select a menu option using the VR controller.<br>[V01] Observe whether the selected scene is loaded.<br>[V02] Verify that the loaded scene corresponds to the selected menu option.<br>[V03] Verify that the scene is displayed without missing elements or errors. |
| Cleanup | Return to the main menu. |

---

## 7.33 SN.IN.01

| Field | Value |
|---|---|
| TC_ID | SN.IN.01 |
| Purpose | Verify that the user can navigate between scenes or sections using available controls. |
| Requirements | R22 |
| Priority | High |
| Estimated Time Needed | 3 Minutes |
| Dependency | SN.MT.01 should pass. |
| Setup | The user is inside an active scene with navigation controls available. |
| Procedure | [A01] Start from an active scene.<br>[A02] Use the available navigation control (button/interaction).<br>[A03] Trigger a transition to another section or scene.<br>[V01] Observe whether the new scene or section is loaded.<br>[V02] Verify that the navigation control responds correctly.<br>[V03] Verify that the system remains interactive after navigation. |
| Cleanup | Return to the main menu. |

---

## 7.34 SN.RM.01

| Field | Value |
|---|---|
| TC_ID | SN.RM.01 |
| Purpose | Verify that the user can return to the main menu from an active scene. |
| Requirements | R23 |
| Priority | High |
| Estimated Time Needed | 2 Minutes |
| Dependency | SN.MT.01 should pass. |
| Setup | The user is inside an active scene. |
| Procedure | [A01] While in an active scene, press the return-to-menu input or button.<br>[V01] Observe whether the main menu is loaded.<br>[V02] Verify that the application returns to the main menu without errors.<br>[V03] Verify that the menu is fully functional after returning. |
| Cleanup | None. |

---

## 7.35 SN.RM.02

| Field | Value |
|---|---|
| TC_ID | SN.RM.02 |
| Purpose | Verify that the main menu is loaded correctly after returning from different active scenes. |
| Requirements | R23 |
| Priority | Medium |
| Estimated Time Needed | 3 Minutes |
| Dependency | SN.RM.01 should pass. |
| Setup | The application contains multiple scenes. |
| Procedure | [A01] Navigate to a scene from the main menu.<br>[A02] Return to the main menu.<br>[A03] Navigate to a different scene.<br>[A04] Return to the main menu again.<br>[V01] Observe whether the main menu loads correctly each time.<br>[V02] Verify that no visual or functional errors occur.<br>[V03] Verify that the menu remains usable after multiple returns. |
| Cleanup | Return to the main menu or close the application. |

---

## 7.36 MI.IN.01

| Field | Value |
|---|---|
| TC_ID | MI.IN.01 |
| Purpose | Verify that the introductory scene is displayed when the application starts. |
| Requirements | R24 |
| Priority | High |
| Estimated Time Needed | 2 Minutes |
| Dependency | The application should start successfully. |
| Setup | The application is closed before the test begins. |
| Procedure | [A01] Launch the application.<br>[V01] Observe whether the introductory scene appears at the start of the application.<br>[V02] Verify that the introductory content is displayed correctly. |
| Cleanup | Close the application or proceed to the next screen. |

---

## 7.37 MI.IN.02

| Field | Value |
|---|---|
| TC_ID | MI.IN.02 |
| Purpose | Verify that the user can skip the introductory scene and access the main menu. |
| Requirements | R24 |
| Priority | High |
| Estimated Time Needed | 2 Minutes |
| Dependency | MI.IN.01 should pass. |
| Setup | The application has just been launched and the introductory scene is displayed. |
| Procedure | [A01] Launch the application.<br>[A02] Wait until the introductory scene appears.<br>[A03] Select the skip option.<br>[V01] Observe whether the introductory scene is closed.<br>[V02] Verify that the main menu is displayed correctly after skipping. |
| Cleanup | Return to the initial menu state. |

---

## 7.38 MI.MD.01

| Field | Value |
|---|---|
| TC_ID | MI.MD.01 |
| Purpose | Verify that the main menu is displayed correctly. |
| Requirements | R25 |
| Priority | High |
| Estimated Time Needed | 2 Minutes |
| Dependency | The application should be running correctly. |
| Setup | The user is on the main menu. |
| Procedure | [A01] Open the main menu.<br>[V01] Observe the menu layout.<br>[V02] Verify that all menu elements are visible.<br>[V03] Verify that the menu is readable and accessible in the VR environment. |
| Cleanup | None. |

---

## 7.39 MI.OS.01

| Field | Value |
|---|---|
| TC_ID | MI.OS.01 |
| Purpose | Verify that the user can select menu options using the VR controller. |
| Requirements | R26 |
| Priority | High |
| Estimated Time Needed | 2 Minutes |
| Dependency | MI.MD.01 should pass. |
| Setup | The main menu is displayed and the VR controller is active. |
| Procedure | [A01] Point to a menu option using the VR controller.<br>[A02] Press the selection input on the controller.<br>[V01] Observe whether the selected menu option responds to the input.<br>[V02] Verify that the system accepts the selection correctly. |
| Cleanup | Return to the main menu if another scene is opened. |

---

## 7.40 MI.BF.01

| Field | Value |
|---|---|
| TC_ID | MI.BF.01 |
| Purpose | Verify that each menu button performs its intended action. |
| Requirements | R27 |
| Priority | High |
| Estimated Time Needed | 4 Minutes |
| Dependency | MI.OS.01 should pass. |
| Setup | The user is on the main menu and all menu buttons are accessible. |
| Procedure | [A01] Select the first menu button.<br>[V01] Verify that the corresponding function is executed correctly.<br>[A02] Return to the main menu if necessary.<br>[A03] Select another menu button.<br>[V02] Verify that the second button performs its intended action.<br>[A04] Repeat the same process for the remaining menu buttons. |
| Cleanup | Return to the main menu. |

---

## 7.41 MI.FC.01

| Field | Value |
|---|---|
| TC_ID | MI.FC.01 |
| Purpose | Verify that the user can navigate through the menu and access different parts of the application without errors. |
| Requirements | R28 |
| Priority | High |
| Estimated Time Needed | 4 Minutes |
| Dependency | MI.BF.01 should pass. |
| Setup | The application is running and the main menu is displayed. |
| Procedure | [A01] Open the main menu.<br>[A02] Select one menu option and navigate to the related section.<br>[A03] Return to the main menu.<br>[A04] Select another menu option.<br>[V01] Observe whether the user can move through the menu flow without interruption.<br>[V02] Verify that different parts of the application can be accessed without errors.<br>[V03] Verify that returning to and using the menu again does not cause any issue. |
| Cleanup | Return to the main menu or close the application. |
