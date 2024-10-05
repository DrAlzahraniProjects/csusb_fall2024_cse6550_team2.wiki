[Introduction](#introduction)<br/>
[Configuration](#connfiguration)<br/>
[Implementation](#implementation)<br/>
[Usage](#usage)</br>



## Introduction:
* The CSE Academic Advisor chatbot assists students with course selection, prerequisites, academic planning, and graduation requirements.
* It integrates with university databases and provides relevant academic information using natural language processing (NLP).
* This document outlines the architecture, including the core components and their interactions.

### What Are Architecture Diagrams?
Architecture diagrams describe the structure and organization of a system and its components at a high level. They show how different parts of a system (modules, components, subsystems) are related and how they communicate with one another.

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
1. Front end Architecture Diagram 

<img width="632" alt="FrontEnd_Architecture_Diagram" src="https://github.com/user-attachments/assets/2445e209-2d08-4a33-907a-d0707f22fe17">
