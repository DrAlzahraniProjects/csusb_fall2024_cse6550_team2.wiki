# **Software Requirements Specification (SRS)**  
for **CSE Academic Advisor Chatbot**

---

## **Prepared by**  
Group Name: [csusb_fall2024_cse6550_team2](#csusb_fall2024_cse6550_team2)

| S.No | Name           | Email                        | GitHub Username  |  
|------|----------------|------------------------------|------------------|  
| 1.   | Gummalla, Jahnavi | 008771978@coyote.csusb.edu | Jahnavi24csusb    |  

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
This **Software Requirements Specification (SRS)** outlines the objectives, functionalities, and technical requirements for the **Academic Chatbot Advisor**. Developed as part of the **CSE6550 course (Fall 2024)** at **California State University, San Bernardino (CSUSB)**, the project aims to create a virtual assistant powered by Natural Language Processing (NLP). The system automates responses to academic queries, such as course selection, GPA calculation, and graduation requirements, reducing the workload on human advisors. The chatbot will be accessible via web and mobile platforms to provide students with round-the-clock academic assistance.

---

### **2. Overall Description**

#### 2.1 Product Perspective  
The **Academic Chatbot Advisor** is a web-based and mobile-accessible tool that enhances the academic advisory process by automating answers to frequently asked questions. Integrated with CSUSB’s internal databases, the system delivers personalized academic advice to students, helping them manage academic progress more efficiently. Designed to handle high traffic during peak academic periods, such as course registration, the chatbot offers students real-time access to academic resources.

#### 2.2 Product Functions  
The chatbot provides several key functionalities, including answering academic FAQs, calculating GPA in real-time, and offering personalized course recommendations. Through these functions, the chatbot ensures students receive immediate support and guidance, enhancing the overall academic experience. Additionally, it reduces the dependency on human advisors for routine inquiries, allowing them to focus on more complex issues.

#### 2.3 User Classes and Characteristics  
The primary users of this system include **students**, **academic advisors**, and **administrators**. **Students** are the primary beneficiaries who will use the chatbot to obtain academic information. **Advisors** may review the chatbot’s recommendations to ensure consistency with academic policies. **Administrators** maintain the chatbot's functionality, ensuring its accuracy and integration with university systems.

#### 2.4 Assumptions and Dependencies  
The system assumes that students will use it on web browsers or mobile devices with an active internet connection. Integration with CSUSB’s internal databases is necessary to provide accurate, real-time academic information. The chatbot also relies on external NLP libraries for processing student queries effectively.

---

### **3. External Interface Requirements**

#### 3.1 User Interfaces  
The system provides a text-based conversational interface, accessible through web browsers and mobile devices. Students can input queries into the interface, and responses will appear in a natural language format. The interface is designed to be simple and intuitive, ensuring ease of use across all platforms.

#### 3.2 Software Interfaces  
The chatbot integrates with CSUSB’s student databases to retrieve academic records such as course enrollments, grades, and program requirements. The system uses secure APIs to communicate with the database, ensuring that all interactions are encrypted and protected.

#### 3.3 Hardware Interfaces  
The system must operate on servers capable of handling multiple connections, ensuring that the chatbot remains responsive during periods of high usage. No specialized hardware is required for students or faculty members to access the system.

#### 3.4 Communications Interfaces  
All data transmission between the user and the system is conducted over **HTTP/HTTPS** with **SSL encryption**. This ensures that sensitive academic data is securely transferred between the chatbot and backend systems.

---

### **4. System Features**

#### 4.1 Course Recommendation System  
The **Course Recommendation System** suggests courses based on the student's academic history. By comparing completed courses with degree requirements, the system provides personalized recommendations that align with the student’s academic goals. This system helps students make informed decisions during the course registration process.

#### 4.2 GPA Calculator  
The **GPA Calculator** allows students to calculate their current GPA based on real-time data. The system fetches the necessary grades from the university’s database and computes the GPA using the official grading scale. Students can also input hypothetical grades to predict potential GPA changes.

#### 4.3 FAQ Automation  
The chatbot automates responses to frequently asked questions (FAQs) concerning academic policies, course prerequisites, and university procedures. By drawing on a comprehensive database of FAQs, the chatbot provides immediate, accurate answers, reducing the need for human advisors to handle routine queries.

---

### **5. Non-functional Requirements**

#### 5.1 Performance Requirements  
The system must deliver responses within **2-3 seconds** to maintain an efficient user experience. During peak times, the chatbot must support up to **150 concurrent users** without any significant degradation in performance.

#### 5.2 Security Requirements  
Compliance with **FERPA** regulations is mandatory to protect student privacy. All student data must be encrypted during both storage and transmission. The system must implement authentication mechanisms to ensure that only authorized users can access personal academic records.

#### 5.3 Usability  
The chatbot’s user interface should be intuitive and require minimal training. It must also be accessible to students with disabilities by adhering to industry-standard accessibility guidelines. Clear error messages will help users correct any mistakes during their interaction with the chatbot.

#### 5.4 Availability  
The system must ensure **99.9% uptime**, especially during critical academic periods such as course registration and exams. Backup and recovery procedures will be implemented to minimize downtime in the event of a system failure.