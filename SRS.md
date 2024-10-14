# **Software Requirements Specification (SRS)**  
for **CSE Academic Advisor Chatbot**

---

## **Prepared by**  
Group Name: [csusb_fall2024_cse6550_team2](#csusb_fall2024_cse6550-team2)

| S.No | Name                   | Email                          | GitHub Username           |
|------|------------------------|-------------------------------|---------------------------|
| 1.   | Gummalla, Jahnavi       | 008771978@coyote.csusb.edu     | Jahnavi24csusb             |

Instructor: - [Dr. Nabeel Alzahrani](https://www.csusb.edu/profile/alzahran)  
Course: **CSE 6550: Software Engineering Concepts - Fall 2024**

---

### **Contents**  
- [1. Introduction](#1-introduction)  
- [2. Overall Description](#2-overall-description)  
  - 2.1 Product Perspective  
  - 2.2 Product Functions  
  - 2.3 User Classes and Characteristics  
  - 2.4 Assumptions and Dependencies
  - 2.5 Design and Implementation Constraints
  - 2.6 Required Tools and Technologies  
- [3. External Interface Requirements](#3-external-interface-requirements)  
  - 3.1 User Interfaces  
  - 3.2 Software Interfaces  
  - 3.3 Hardware Interfaces  
  - 3.4 Communications Interfaces  
- [4. System Features](#4-system-features)  
  - 4.1 Query Processing  
    - Description and Priority  
    - Stimulus/Response Sequences  
    - Functional Requirements  
  - 4.2 Feedback Mechanism  
    - Description and Priority  
    - Stimulus/Response Sequences  
    - Functional Requirements  
  - 4.3 Usage Statistics and Analytics  
    - Description and Priority  
    - Stimulus/Response Sequences  
    - Functional Requirements  
- [5. Non-functional Requirements](#5-non-functional-requirements)  
  - 5.1 Performance Requirements  
  - 5.2 Security Requirements  
  - 5.3 Usability  
  - 5.4 Availability  
- [Appendix A – Definitions and Acronyms](#appendix-a--definitions-and-acronyms)  
- [Appendix B – References](#appendix-b--references)

---

### **1. Introduction**  
This **Software Requirements Specification (SRS)** document outlines the objectives, functionalities, and technical requirements for the **Academic Chatbot Advisor**. Developed as part of the **CSE6550 course (Fall 2024)** at **California State University, San Bernardino (CSUSB)**, the project aims to create a virtual assistant powered by Natural Language Processing (NLP). The system automates responses to academic queries, such as course selection, GPA calculation, and graduation requirements, reducing the workload on human advisors. The chatbot will be accessible via web and mobile platforms to provide students with round-the-clock academic assistance.

#### 1.1 Document Purpose  
The purpose of this document is to specify the requirements for the Academic Chatbot Advisor to ensure all stakeholders have a clear understanding of the functionalities and constraints involved in its development. It will serve as a guide for the design, implementation, and testing of the chatbot, ensuring that the final product aligns with the expectations of users and university standards.

#### 1.2 Document Overview  
This document is structured to provide a comprehensive overview of the software requirements, beginning with an introduction to the project, followed by a detailed overall description, specific requirements, and non-functional requirements. The aim is to facilitate communication among developers, project managers, and stakeholders throughout the development lifecycle.

---

### **2. Overall Description**  
The **Academic Chatbot Advisor** is designed to enhance the academic advisory process by automating routine queries. It integrates with university systems, such as student databases, to provide real-time, personalized guidance to students. This chatbot can offer suggestions on course selection, track academic progress, and calculate GPA based on current grades. Students can access the system through both web and mobile interfaces, allowing for seamless usage. The chatbot will be built using a scalable architecture, ensuring it can handle high traffic during peak academic periods, such as course registration, providing efficient and timely support to students.

#### 2.1 Product Perspective  
The **Academic Chatbot Advisor** is a web-based and mobile-accessible tool designed to enhance the academic advisory process. It will allow students to input their academic inquiries and receive immediate, reliable answers powered by an intelligent backend. By automating responses, the chatbot will enable human advisors to focus on more complex student needs, thereby improving the overall efficiency of academic advising at the university.

#### 2.2 Product Functions  
The chatbot offers several essential functions: it answers frequently asked questions regarding academic policies, calculates GPA in real-time, and provides personalized course recommendations based on academic records. The chatbot will interact with students using natural language, making it easy for users to engage with the system. Furthermore, the chatbot will continuously learn from interactions to improve its responses over time, providing an increasingly efficient academic support system.

#### 2.3 User Classes and Characteristics  
The primary users of this system include **students**, **academic advisors**, and **administrators**. **Students** are the main users who will interact with the chatbot to receive academic guidance and support. **Advisors** can use the system to review the chatbot's recommendations and performance, ensuring they align with university standards. Lastly, **administrators** will be responsible for the system's upkeep, including configuring the chatbot, ensuring its accuracy, and maintaining its integration with university databases. Each user class has a specific role in interacting with or maintaining the system, ensuring its continued efficiency and accuracy.

#### 2.4 Assumptions and Dependencies  
The system assumes that students will access it through modern web browsers or mobile devices with an internet connection. It depends on reliable integration with **CSUSB’s internal student databases** to provide accurate and up-to-date academic information. Furthermore, the system assumes that users will have a stable internet connection and that the university’s database systems will provide real-time data access. Successful operation of the chatbot is contingent upon the availability and responsiveness of these external systems.

#### 2.5 Design and Implementation Constraints  
The system design and implementation face several constraints that must be adhered to during development and deployment:

1. **Compliance with FERPA**: The system must comply with the Family Educational Rights and Privacy Act (FERPA), which governs the privacy of student education records. All student data must be encrypted and securely handled.
2. **Cross-Platform Compatibility**: The system should work seamlessly across both web and mobile platforms, ensuring users have a consistent experience regardless of the device they use.
3. **Performance Requirements**: The chatbot must handle high user loads during peak academic periods, such as course registration or exam times. It must scale to handle up to 150 concurrent users.
4. **Database Integration**: The system must integrate with the university’s internal databases to provide real-time data access. Any downtime in the university’s databases could disrupt the chatbot's ability to deliver accurate responses.
5. **Technological Limitations**: The project is bound by the tools and technologies included in the syllabus, as described in the following section.

---

#### 2.6 Required Tools and Technologies  
The development of the Academic Chatbot Advisor requires the use of several essential tools and technologies. Each of these is critical to the successful completion of the project, as outlined in the syllabus:

1. **Visual Studio Code (IDE)**:  
   Visual Studio Code is the primary integrated development environment (IDE) used for writing, testing, and debugging code. It supports multiple programming languages and integrates well with version control systems like GitHub.

2. **Docker**:  
   Docker is used to containerize the development platform, ensuring consistent environments across different machines. The Docker image for the project includes essential files such as `app.py`, `Dockerfile`, `README.md`, and `requirements.txt`. These components allow the chatbot to run in an isolated environment, minimizing conflicts between dependencies.

3. **Mamba**:  
   Mamba is utilized to create and manage the virtual environment for the project. It allows the installation of the required Python packages while maintaining compatibility between libraries. Mamba is essential for managing dependencies efficiently in a lightweight environment.

4. **Jupyter**:  
   Jupyter is used for interactive development and testing, especially in the initial stages of chatbot creation. It helps in providing a manual for creating a chatbot, which is valuable for developers and new learners. Jupyter notebooks offer the ability to write code and text (such as markdown) in a structured format, which aids in documenting the development process.

5. **GitHub**:  
   GitHub is the version control system where all project elements are stored. It allows for collaboration, version management, and tracking changes across different team members. Each team has a dedicated repository for managing their chatbot code, as well as other project-related documentation.

6. **Python**:  
   Python is the primary programming language used for building the chatbot. It integrates easily with libraries such as Flask and Streamlit to create the backend and frontend of the chatbot. Python’s rich set of libraries for machine learning and NLP makes it ideal for this project.

7. **Streamlit**:  
   Streamlit is used to build the user interface of the chatbot. It provides an easy-to-use framework for creating interactive web applications and supports integration with Python libraries. Streamlit allows the chatbot to be deployed as a web application accessible to students.

8. **LangChain**:  
   LangChain is employed for the chatbot's language model processing. It enables the chatbot to understand and generate human-like text responses by leveraging pre-trained language models.

9. **FAISS**:  
   FAISS (Facebook AI Similarity Search) is used for efficient similarity search in large datasets. It helps in implementing the retrieval-augmented generation (RAG) architecture for the chatbot, ensuring fast and accurate query results.

10. **NeMo Curator and NeMo Guardrails**:  
    NeMo Curator is responsible for enhancing the chatbot's language processing capabilities, while NeMo Guardrails adds protective layers by preventing inappropriate responses and maintaining the chatbot's ethical boundaries.

11. **Milvus**:  
    Milvus is used as a vector database for managing and indexing large amounts of data generated by the chatbot. It enables fast and efficient data retrieval, optimizing the chatbot’s search functionality.

12. **Security Tools (DoS Protection, ZAP, and Burp Suite)**:  
    The project includes several security measures, including Denial of Service (DoS) protection. If a user asks more than 10 questions per minute, the chatbot will display an error message and restrict further interactions for 3 minutes. Vulnerability testing is performed using **Burp Suite Community Edition** and **Zed Attack Proxy (ZAP)** to detect and fix any security issues. **Docker Scout** is also employed to scan the Docker image for vulnerabilities and provide a report.

---

### **3. External Interface Requirements**  
The **Academic Chatbot Advisor** interacts with students through a user-friendly interface designed for web and mobile platforms. This section defines the user interface, the software and hardware interfaces, and the communication protocols used to ensure smooth and secure interactions between the chatbot, students, and the university’s databases.

#### 3.1 User Interfaces  
The user interface will be simple, intuitive, and accessible through web browsers and mobile devices. The interface will display input fields for students to enter their queries and a chat window where responses will be delivered in real-time. The design prioritizes usability and responsiveness, ensuring that students can easily navigate the system regardless of the device they use. The interface will include clear instructions and prompts to help guide students through various functionalities such as GPA calculation and course recommendations.

#### 3.2 Software Interfaces  
The chatbot requires integration with **CSUSB’s student databases**, which store critical information such as course enrollments, grades, and academic records. The system will communicate with the database via secure APIs to retrieve and process relevant academic data. Additionally, the backend system will use libraries such as **Flask**, **Streamlit**, and **NLP libraries (e.g., Spacy)** to interpret queries and return appropriate responses. The integration ensures that the chatbot’s responses are accurate and based on real-time data.

#### 3.3 Hardware Interfaces  
The system must operate on university-managed or cloud-based servers capable of handling multiple connections. The architecture must ensure that the chatbot can retrieve data efficiently from the university’s databases. Since the system is web-based, there are no specific hardware requirements for end users, allowing access from standard desktop and mobile devices.

#### 3.4 Communications Interfaces  
All communication between the chatbot and the backend servers will occur over secure **HTTP/HTTPS** protocols. The system will rely on **SSL encryption** to protect sensitive academic data in transit. Additionally, the chatbot must optimize request-response cycles to deliver timely responses to users. The efficient management of API calls between the chatbot and databases will be critical for maintaining real-time data accuracy.

---

### **4. System Features**  
The system includes several essential features that enable it to deliver accurate and personalized academic guidance. These features include **Query Processing**, **Feedback Mechanism**, and **Usage Statistics and Analytics**.

#### 4.1 Query Processing  

**Description and Priority**  
The **Query Processing** feature is a crucial component of the chatbot, allowing students to submit academic inquiries through a chat interface. This feature employs Natural Language Processing (NLP) techniques to interpret the user's intent and context. Its high priority is due to its central role in facilitating effective communication between students and the system.

**Stimulus/Response Sequences**  
1. The student submits a question in the chat box.
2. The chatbot processes the input using NLP algorithms.
3. The system retrieves relevant information from the database.
4. The chatbot provides an appropriate response in the chat window.

**Functional Requirements**  
- The system shall accept text input from users.
- The system shall analyze queries and return responses within **2-3 seconds**.
- The system shall support multiple simultaneous queries from different users.

#### 4.2 Feedback Mechanism  

**Description and Priority**  
The **Feedback Mechanism** allows students to rate the chatbot's responses using a thumbs-up/thumbs-down feature. This mechanism is essential for maintaining the quality of interactions and driving continuous improvement based on user feedback.

**Stimulus/Response Sequences**  
1. After receiving a response, the student can select a thumbs-up or thumbs-down.
2. The feedback is logged in the system for analysis and future enhancements.

**Functional Requirements**  
- The system shall provide options for users to give feedback on chatbot responses.
- The system shall store feedback for analysis and performance tracking.
- The system shall utilize feedback to refine response accuracy and relevance.

#### 4.3 Usage Statistics and Analytics  

**Description and Priority**  
The **Usage Statistics and Analytics** feature is designed to track various performance metrics of the chatbot. It captures data on user interactions, query volumes, and response times, which are critical for assessing the chatbot's effectiveness and identifying areas for improvement.

**Stimulus/Response Sequences**  
1. The system records each user interaction in a log.
2. The system aggregates this data for reporting and analysis.

**Functional Requirements**  
- The system shall log user interactions, including timestamps and query types.
- The system shall generate reports on user engagement and response times.
- The system shall analyze usage patterns to inform future development.

---

### **5. Non-functional Requirements**  
Non-functional requirements define the operational attributes of the system, ensuring it meets quality standards for performance, security, usability, and availability.

#### 5.1 Performance Requirements  
The system shall be designed to respond to user queries within **2-3 seconds** to ensure a smooth user experience. Additionally, it must support up to **150 concurrent users** without noticeable degradation in performance, particularly during peak times such as registration periods.

#### 5.2 Security Requirements  
The system must comply with the **Family Educational Rights and Privacy Act (FERPA)** to safeguard student information. All data transactions between the chatbot and university databases shall be encrypted, ensuring both data in transit and at rest are secure. Furthermore, user authentication measures must be in place to restrict access to authorized individuals only.

#### 5.3 Usability  
The chatbot's interface should be intuitive, requiring minimal training for users to navigate effectively. It must adhere to best practices for accessibility, ensuring all students, including those with disabilities, can utilize the system. Clear error messages should guide users in case of incorrect input or system failures, enhancing the overall user experience.

#### 5.4 Availability  
The system must maintain an availability rate of **99.9%**, particularly during critical academic periods. This requirement ensures that students can rely on the chatbot for assistance whenever needed. The system should include backup processes and regular maintenance to minimize downtime and enhance reliability.

---

## **Appendix A – Definitions and Acronyms**  
- **AI**: Artificial Intelligence  
- **API**: Application Programming Interface  
- **FR**: Functional Requirement  
- **NFR**: Non-functional Requirement  
- **NLP**: Natural Language Processing  
- **SRS**: Software Requirements Specification  
- **FERPA**: Family Educational Rights and Privacy Act  

---

## **Appendix B – References**  
- CSUSB [Website](https://www.csusb.edu)  
- IEEE SRS Standards [Link](https://ieeexplore.ieee.org/document/748830)  
- Relevant Academic Literature and Articles on NLP and Chatbots