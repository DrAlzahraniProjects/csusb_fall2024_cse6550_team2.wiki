[Introduction](#introduction)<br/>
[Architecture Diagram](#architecture-diagram)<br/>
[Configuration](#connfiguration)<br/>
[Implementation](#implementation)<br/>
[Usage](#usage)</br>



## Introduction:
* The CSE Academic Advisor chatbot assists students with course selection, prerequisites, academic planning, and graduation requirements.
* It integrates with university databases and provides relevant academic information using natural language processing (NLP).
* This document outlines the architecture, including the core components and their interactions.

### What Are Architecture Diagrams?
Architecture diagrams describe the structure and organization of a system and its components at a high level. They show how different parts of a system (modules, components, subsystems) are related and how they communicate with one another.

## Architecture Diagram:
Figma Link
```bash
https://www.figma.com/board/TpdZOpBvvsKrb4DgoMN9V4/academic-advisor-chatbot-model?node-id=0-1&node-type=canvas&t=KjRJyXehha04oVJn-0
```
<img width="688" alt="architecture final 3" src="https://github.com/user-attachments/assets/b391da81-0cf0-4e4e-bc36-cad05a31a463">



### Common Types of Architecture Diagrams:
Component Diagram: Describes the high-level architecture of a system by showing its major components and their relationships.<br/>
Deployment Diagram: Shows the physical or logical deployment of software artifacts on hardware nodes.<br/>
Data Flow Diagram (DFD): Shows the movement of data between system components or subsystems.<br/>
System Architecture Diagram: An overview of the entire system, detailing how subsystems or layers are organized and interact.<br/>

## Configuration:
Tool used: Plantuml
```bash
https://www.plantuml.com/plantuml/uml
```

## Implementation:
1. High-Level Architecture Diagram/component level:<br/>

Focus:
Components or modules of a system and their relationships<br/>

<img width="917" alt="image" src="https://github.com/user-attachments/assets/3c879b3a-8d54-4461-a4cc-aeacbbf67a76"><br/>

2. Data Flow Diagram: <br/>

Focus:
The Data Flow Diagram (DFD) shows how data flows between the different components of the system. <br/>

<img width="713" alt="image" src="https://github.com/user-attachments/assets/0bc4bfd8-3129-4358-b1a9-8de61053c6b7"> <br/>

3. Deployment diagram:<br/>

Focus: 
The deployment diagram outlines the infrastructure setup, highlighting where the chatbot and its components are hosted and deployed<br/>

<img width="668" alt="image" src="https://github.com/user-attachments/assets/823eca70-fe9d-4b63-8c36-2b33008a6111"></br>

4. System architecture diagram:<br/>

Focus: 
This System Architecture Diagram provides a high-level view of the entire architecture for the Academic Advisor Chatbot, detailing how different components interact and communicate.

<img width="956" alt="image" src="https://github.com/user-attachments/assets/7e1319be-a44c-4a5c-99d3-6f9b70fc3732"> <br/>

## Usage:<br/>
###  High level architecture diagram:
* To create a High-Level Architecture Diagram for the Academic Advisor Chatbot, we'll focus on illustrating the main components of the system and their interactions. 
* This will include core systems like the chatbot interface, NLP engine, academic database, citation generator, and user interaction systems.
###  Data Flow Diagram:
* The Data Flow Diagram (DFD) shows how data flows between the different components of the system
* This shows how the user's query flows through the chatbot system, interacts with various components, and how the feedback and statistics are stored
###  Deployment diagram:
* Deployment Level Architecture Diagram represents the physical deployment of the chatbot's components across various servers. It shows how each component communicates with the others over a network to fulfill user requests. 
* The diagram gives a clear understanding of how the system will be deployed in a real-world environment.
 
###  System architecture diagram:
* System Architecture Diagram gives a comprehensive view of the overall system design, showcasing the major components and how they interact with each other in terms of data flow and control. 
* In the Academic Advisor Chatbot, the diagram would highlight the user interaction, core subsystems (chatbot, NLP engine, databases), and external APIs or services involved in delivering functionality.

### Full System Architecture
1. **Front end Architecture Diagram** 

      <img width="632" height="400" alt="FrontEnd_Architecture_Diagram" src="https://github.com/user-attachments/assets/2445e209-2d08-4a33-907a-d0707f22fe17">

This diagram represents the Frontend Architecture for a Streamlit-based application that facilitates user interaction and communication with a backend for data processing and model inference. Here's a detailed breakdown of each block:

1. **User Block**:
Query: The user provides a query or input. For example, "Can you help me understand how machine learning algorithms work and suggest some key resources for beginners?".
Reasonable Prompt: The user query is translated into a prompt that is understandable by the system for further processing.
2. **Streamlit Frontend Block**:
Query Processing: The user's prompt is processed within the Streamlit frontend. This involves cleaning the input and preparing it for interaction with the backend API.
API Request: The processed query is sent to the backend via an API request. Streamlit acts as the interface that facilitates communication between the user and the backend.
3. **API Call to Backend Block**:
Data Processing: Once the query reaches the backend, it undergoes further processing, such as data extraction, validation, and formatting.
Model Inference: If the application involves a machine learning model, this step triggers the model inference, where the processed query is fed into the model to generate a response.
Response Handling: The backend prepares the response, which might include results from the model, data retrieval, or any additional processing, before sending it back to the frontend.
4. **Response in UI Block**:
Data Visualization: The response is returned to the frontend and visualized in a user-friendly manner. In this case, the Streamlit interface is responsible for rendering the output.
Real-Time Interaction: The system allows the user to interact with the results in real-time, enabling further queries or adjustments based on the results they receive.

2. **Back end Architecture Diagram**

![image](https://github.com/user-attachments/assets/d1a45c9a-b7b0-4470-93e9-896a3eca9ecd)

This diagram represents the Backend Architecture for a Dockerized application where Mamba manages package dependencies, Streamlit serves as the frontend, and Jupyter handles backend computation. It illustrates the data flow from user queries to backend processing and result display.

1. **User Queries**: 
  * The flow starts when a user interacts with the Streamlit frontend by submitting a query or providing input. For example, the user might ask Streamlit to display a data visualization or run a specific machine learning model.
  * The Streamlit frontend processes this request and prepares the data to be sent to the backend for further processing.
2. **API Call and Request **
  *  API Call: Streamlit sends an API request to the backend. This request contains the user’s input or query and is forwarded to Jupyter for processing.
  *  This communication is managed by an API that sends the input to the backend and awaits a response.
3.  **Docker and Jupyter Process the Request**
  *  The Docker container houses the entire environment, ensuring that Jupyter and Streamlit are running smoothly without compatibility issues. Docker also ensures consistency across different systems and hosts.
  *  Mamba manages the package dependencies inside the Docker container, ensuring all the necessary libraries (like machine learning libraries, data visualization tools, etc.) are available for Jupyter to process the query.
  *  Jupyter handles the backend computation. For instance, it may run a data analysis, train a machine learning model, or fetch data from a database. The results are then sent back to Streamlit through the same API.
4.  **Response Handling and Data Output**
  *  Data Flow: Jupyter processes the input based on the user’s request and sends the result back to the Streamlit frontend.
  *  Streamlit receives the processed data and formats it for display in the user interface.
5.  **Displaying Results in UI**

  *  Data Output: Streamlit takes the processed data and displays the results to the user in real-time, whether it’s a data visualization, prediction result, or a response from the backend.
  *  The user can then interact with the results, ask follow-up questions, or provide new inputs, restarting the flow.
