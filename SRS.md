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

## **Contents**  
- [1. Introduction](#1-introduction)  
- [2. Overall Description](#2-overall-description)  
  - 2.1 Product Perspective  
  - 2.2 Product Functions  
  - 2.3 User Classes and Characteristics  
  - 2.4 Assumptions and Dependencies  
- [3. External Interface Requirements](#3-external-interface-requirements)  
  - 3.1 User Interfaces  
  - 3.2 Software Interfaces  
  - 3.3 Hardware Interfaces  
  - 3.4 Communications Interfaces  
- [4. System Features](#4-system-features)  
  - 4.1 Course Recommendation System  
  - 4.2 GPA Calculator  
  - 4.3 FAQ Automation  
- [5. Non-functional Requirements](#5-non-functional-requirements)  
  - 5.1 Performance Requirements  
  - 5.2 Security Requirements  
  - 5.3 Usability  
  - 5.4 Availability  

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
The system includes various essential features that allow it to deliver accurate and personalized academic guidance. These features include the **Course Recommendation System**, **GPA Calculator**, and **FAQ Automation**, which are integral to providing students with reliable academic support.

#### 4.1 Course Recommendation System  
The **Course Recommendation System** will analyze a student’s academic progress to provide personalized suggestions for future course enrollments. This feature will access the student’s transcript and compare completed courses with the degree requirements. By doing so, it will recommend courses that align with the student's current academic standing and long-term goals. This system will help students avoid unnecessary courses and ensure they remain on track for graduation.

#### 4.2 GPA Calculator  
The **GPA Calculator** will allow students to calculate their current GPA based on their most recent grades. The system will access the university’s database to fetch grade data in real-time and compute the GPA using the university’s official grading scale. Students will also have the option to input hypothetical grades to see how their GPA might change based on future performance. This feature will help students better understand their academic standing and make informed decisions about course selection and study habits.

#### 4.3 FAQ Automation  
The chatbot will maintain a comprehensive database of **Frequently Asked Questions (FAQs)**, providing students with instant answers to common academic queries. When students ask a question, the system will automatically pull the relevant information from this database and provide an accurate response. This automation reduces the need for human advisors to answer repetitive queries and ensures students receive immediate, reliable information.

---

### **5. Non-functional Requirements**  
The non-functional requirements define how the system performs, ensuring that it meets the necessary security, scalability, and usability standards. These requirements ensure that the chatbot functions effectively, even under heavy use.

#### 5.1 Performance Requirements  
The system must be capable of processing queries and delivering responses within **2-3 seconds**. During peak academic periods, such as course registration, the system must support **up to 150 concurrent users** without experiencing significant performance degradation. The architecture must facilitate efficient resource management to ensure a seamless user experience, even when usage spikes occur. Furthermore, the chatbot should be designed to automatically scale resources based on real-time demand, ensuring consistent performance across varying loads.

#### 5.2 Security Requirements  
The system must comply with the **Family Educational Rights and Privacy Act (FERPA)** to protect the privacy of student data. All data exchanged between the chatbot and the database must be encrypted both in transit and at rest. Additionally, the system must include user authentication measures to ensure only authorized students can access their academic records. Logging and monitoring of interactions will be implemented to quickly identify and respond to any security incidents. Regular security assessments will ensure that the system is resilient against potential threats.

#### 5.3 Usability  
The chatbot’s interface should be intuitive and easy to use, requiring minimal guidance or training for students and academic staff. The design must follow best practices for accessibility, ensuring that all students, including those with disabilities, can interact with the system effectively. The system must provide clear error messages and guidance in case of incorrect input or system errors, improving the overall user experience. Usability testing will be conducted to gather feedback and make iterative improvements to the interface.

#### 5.4 Availability  
The system must maintain an availability rate of **99.9%** during critical academic periods, such as registration and exam times. This will ensure that students can rely on the chatbot for assistance when they need it most. To achieve this, the system should include backup and recovery processes to minimize downtime in the event of a system failure. The system should also be regularly updated with security patches and performance improvements to ensure it remains reliable and secure.