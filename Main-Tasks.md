# Project Tasks

This page outlines the main tasks involved in the development and deployment of ConsentGuardian!

## Development Tasks

### Task 1: Application Logic with LangChain and Python
- **Objective:** Leverage LangChain to integrate LLM capabilities within the Python codebase.
- **Key Actions:**
  - Integrate the LangChain library with Python.
  - Develop the algorithm for analyzing ToS documents.
  - Write Python functions to interact with the LLM for document assessment.

### Task 2: User Interface with Html, CSS and Javascript
- **Objective:** Create an intuitive user interface for ConsentGuardian using Streamlit.
- **Key Actions:**
  - Design a layout for document upload, analysis display, and results.
  - Implement interactive features for users to submit ToS documents.
  - Ensure the interface is user-friendly and accessible.

## Deployment Tasks

### Task 3: Dockerization of ConsentGuardian
- **Objective:** Containerize the ConsentGuardian application for consistent deployment.
- **Key Actions:**
  - Create Dockerfiles for both Flask backend and Streamlit frontend.
  - Develop a docker-compose.yml for orchestrating the multi-container setup.
  - Test the application deployment using Docker Compose.
  - Document the process in the project's README.

### Task 4: Application Deployment
- **Objective:** Deploy the ConsentGuardian application on AWS.
- **Key Actions:**
  - Deploy the flask app on an EC2 instance.
  - Configure S3 buckets for efficient document storage and access.
  - Set up Lambda functions for serverless operation if necessary.


