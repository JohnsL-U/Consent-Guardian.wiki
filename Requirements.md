# Software Requirements Specification (SRS) for ConsentGuardian

## 1. Introduction

This SRS document outlines the software requirements for ConsentGuardian

## 2. Functional Requirements

### 2.1 User Interface

`FR1.1` **Document Submission**: Users must be able to submit ToS documents in various formats (PDF, HTML, TXT).

`FR1.2` **Analysis Results Display**: The system shall display the privacy and fairness scores, along with a summary of the analysis.

`FR1.3` **User Questions**: There should be functionality for users to ask custom questions to the LLM about the uploaded document.
### 2.2 Analysis Engine

`FR2.1` **Document Parsing**: The system shall extract text from submitted documents and preprocess it for analysis.

`FR2.2` **Criteria-Based Scoring**: The application must analyze the text and score the ToS based on predefined privacy and fairness criteria.

`FR2.3` **Summary Generation**: The system shall create a user-friendly summary of the ToS highlighting key points related to privacy and fairness.

`FR2.4` **Question Answering**: The system shall answer questions input by the user about the uploaded ToS document.

## 3. Non-Functional Requirements

### 3.1 Performance

`NFR1.1` **Response Time**: The system shall provide analysis results within a reasonable time frame, not exceeding 60 seconds.

`NFR1.2` **Scalability**: The system must be able to scale to support a number of concurrent users.

### 3.2 Usability

`NFR3.1` **Internationalization**: The system should support English.

`NFR3.2` **Documentation**: Comprehensive user documentation shall be provided.



---

