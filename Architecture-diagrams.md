# **Architecture Diagrams**

## **1. Introduction**  
The CSE Academic Advisor chatbot assists students with course selection, prerequisites, academic planning, and graduation requirements. It integrates with university databases and provides relevant academic information using natural language processing (NLP). This document outlines the architecture, including the core components and their interactions.

---

## **2. What Are Architecture Diagrams?**  
Architecture diagrams describe the structure and organization of a system and its components at a high level. They show how different parts of a system (modules, components, subsystems) are related and how they communicate with one another.

---

## **3. Architecture Diagram**  
**Figma Link:**  
[GitHub Codespaces](https://www.figma.com/board/TpdZOpBvvsKrb4DgoMN9V4/academic-advisor-chatbot-model?node-id=0-1&node-type=canvas&t=KjRJyXehha04oVJn-0)

---

## **4. Common Types of Architecture Diagrams:**  
- **Component Diagram**: Describes the high-level architecture of a system by showing its major components and their relationships.  
- **Deployment Diagram**: Shows the physical or logical deployment of software artifacts on hardware nodes.  
- **Data Flow Diagram (DFD)**: Shows the movement of data between system components or subsystems.  
- **System Architecture Diagram**: An overview of the entire system, detailing how subsystems or layers are organized and interact.

---

## **5. Full System Architecture**  

### **5.1 Frontend Architecture Diagram**  
![Frontend Architecture Diagram](FrontEnd_Architecture_Diagram)  
This diagram represents the Frontend Architecture for a Streamlit-based application that facilitates user interaction and communication with a backend for data processing and model inference. 

**Overview of Each Block:**  
- **User Block: Query**: The user provides a query or input. For example, "Can you help me understand how machine learning algorithms work and suggest some key resources for beginners?"  
- **Reasonable Prompt**: The user query is translated into a prompt that is understandable by the system for further processing.  

### **5.2 Streamlit Frontend Block**  
- **Query Processing**: The user's prompt is processed within the Streamlit frontend, involving cleaning the input and preparing it for interaction with the backend API.  
- **API Request**: The processed query is sent to the backend via an API request. Streamlit acts as the interface that facilitates communication between the user and the backend.  

### **5.3 API Call to Backend Block**  
- **Data Processing**: Once the query reaches the backend, it undergoes further processing, such as data extraction, validation, and formatting.  
- **Model Inference**: If applicable, this step triggers the model inference, where the processed query is fed into the model to generate a response.  
- **Response Handling**: The backend prepares the response, which might include results from the model, data retrieval, or any additional processing, before sending it back to the frontend.  

### **5.4 Response in UI Block**  
- **Data Visualization**: The response is returned to the frontend and visualized in a user-friendly manner.  
- **Real-Time Interaction**: The system allows the user to interact with the results in real-time, enabling further queries or adjustments based on the results they receive.  

---

## **6. Backend Architecture Diagram**  
![Backend Architecture Diagram](image)  
This diagram represents the Backend Architecture for a Dockerized application where Mamba manages package dependencies, Streamlit serves as the frontend, and Jupyter handles backend computation. 

**Overview of the Workflow:**  
- **User Queries**: The flow starts when a user interacts with the Streamlit frontend by submitting a query.  
- **API Call and Request**: Streamlit sends an API request to the backend, containing the user’s input or query and is forwarded to Jupyter for processing.  

### **6.1 Docker and Jupyter Process the Request**  
- The Docker container houses the entire environment, ensuring Jupyter and Streamlit run smoothly without compatibility issues.  
- Mamba manages the package dependencies inside Docker, ensuring all necessary libraries are available for Jupyter to process the query.  

### **6.2 Response Handling and Data Output**  
- **Data Flow**: Jupyter processes the input based on the user’s request and sends the result back to the Streamlit frontend.  
- **Displaying Results in UI**: Streamlit formats and displays the results to the user in real-time.