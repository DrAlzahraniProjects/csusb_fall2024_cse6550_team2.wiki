[Introduction](#Introduction)<br/>
[Definitions, Acronyms and Abbreviations](#definitions-acronyms-and-abbreviations)<br/>
[Functional Requirements](#functional-requirements)<br/>
[Non-Functional Requirements](#non-functional-requirements)<br/>
[External Interface Requirements](#external-interface-requirements)<br/>
[System Overview Diagram](#system-overview-diagram)<br/>
[Backend Architecture Diagram](#backend-architecture-diagram)<br/>
[Data Flow Diagram](#data-flow-diagram)<br/>
[Frontend Architecture Diagram](#frontend-architecture-diagram)<br/>
[Deployment Diagram](#deployment-diagram)<br/>
[NGINX and Proxy Setup Diagram](#nginx-and-proxy-setup-diagram)<br/>
[Main Chatbot UI Layout](#main-chatbot-ui-layout)<br/>
[Sidebar Design](#sidebar-design)<br/>
[Feedback and Rating Interface](#feedback-and-rating-interface)<br/>


### **Software Requirements Specification (SRS) for Academic Chatbot Advisor**

---
## Prepared By 
 <html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:w="urn:schemas-microsoft-com:office:word"
xmlns:m="http://schemas.microsoft.com/office/2004/12/omml"
xmlns="http://www.w3.org/TR/REC-html40"><head></head>
1 | Fnu, Farheen | 008428167@coyote.csusb.edu
-- | -- | --
2 | Kantumuchu, Ajayaman | 008745081@coyote.csusb.edu
3 | Kandikatla, Prasanth | 008480414@coyote.csusb.edu
4 | Godugu, Arun | 008744938@coyote.csusb.edu
5 | Hernandez, Jesse | 006904242@coyote.csusb.edu
6 | Karamchedu, Shreya | 008765504@coyote.csusb.edu
7 | Ketha, Shishir | 008745094@coyote.csusb.edu
8 | Gurram, Vishnu | 008744977@coyote.csusb.edu
9 | Erigela, Sandhya | 008460966@coyote.csusb.edu
10 | Kanneti, Vedakshari | 008473017@coyote.csusb.edu
11 | Gummalla, Jahnavi | 008771978@coyote.csusb.edu
12 | Kabyo, Siyamul | 008154348@coyote.csusb.edu
13 | Gorrepati, Abhishek | 008769027@coyote.csusb.edu
14 | Jakkampudi, Sujana | 008424761@coyote.csusb.edu
15 | Hernandez, Jason | 006904216@coyote.csusb.edu
16 | Kassab, Joseph | 008456845@coyote.csusb.edu

</html>

## **Introduction**

##### **1.1 Background**
The **Academic Chatbot Advisor** project is being developed as part of the course **CSE6550 (Fall 2024)** at **California State University, San Bernardino (CSUSB)**. The project aims to create a virtual assistant using **Natural Language Processing (NLP)** and **Artificial Intelligence (AI)** to assist students in their academic journey. The chatbot is designed to handle routine academic queries, automate responses to frequently asked questions, and provide personalized academic advice based on a student's academic record.

With increasing student numbers and the growing demand for timely academic support, this chatbot will offer 24/7 assistance to reduce the workload on academic advisors and provide students with immediate guidance.

##### **1.2 Objectives**
The objectives of the Academic Chatbot Advisor are as follows:
- **Automated Academic Support**: Provide instant responses to common student queries related to courses, graduation requirements, GPA calculation, and academic policies.
- **Personalized Recommendations**: Tailor advice based on each student’s academic records, helping them choose courses that align with their graduation plan.
- **Integration with University Systems**: Seamless integration with university databases to fetch real-time information for students.
- **Enhanced User Experience**: Develop a user-friendly interface that allows students to interact easily, either via text or voice, available across multiple platforms (web and mobile).
- **Data Security and Privacy**: Ensure the protection of student data in compliance with the **Family Educational Rights and Privacy Act (FERPA)**.

##### ** Scope**
The scope of the project includes:
- **Core Chatbot Features**: Basic functionality of answering FAQs related to course offerings, academic policies, and university-related information.
- **Academic Guidance**: The ability to provide personalized academic advice based on the student's current status, completed courses, and future goals.
- **Database Integration**: The chatbot will integrate with the university’s internal systems, allowing real-time access to student information such as course enrollments, grades, and GPA.
- **Scalability**: The system is designed to handle multiple users simultaneously, especially during peak times such as registration and exams.
- **Phase-wise Development**:
  - **Phase 1**: Basic chatbot implementation for general academic FAQs.
  - **Phase 2**: Integration with university databases for personalized assistance.
  - **Phase 3**: Improvement in natural language understanding and response generation for more complex academic queries.

##### **1.4 Product Overview**
The **Academic Chatbot Advisor** will serve as an accessible virtual assistant to guide students throughout their academic journey. It will help them track their academic progress, choose courses, and calculate their GPA, ensuring they stay on track for graduation. The system will provide real-time, accurate responses, reducing the dependency on human advisors for basic queries.



# Definitions, Acronyms, and Abbreviations

* SRS: Software Requirements Specification
* AI: Artificial Intelligence
* FR: Functional Requirement
* NFR: Non-functional Requirement
* RAG (Retrieval-Augmented Generation): A chatbot architecture that retrieves external information to generate answers.
* Docker: A tool for creating and running containers to deploy applications.
* UI: User Interface.
* NLP: Natural Language Processing, a field of AI that deals with the interaction between computers and human languages.
* API: Application Programming Interface, a set of functions and procedures for building software.
* DoS: Denial of Service
* BSCE: Burp Suite Community Edition
* ZAP: Zed Attack Proxy 


# Functional Requirements

The chat Bot displays a box where the user is able enter a series of questions or statements. In the current version the bot can respond to:
* "hi" with "Hello! How can I support you with your academic goals today?"
* "hello" with "Hi there! What academic assistance do you need right now?"
* "bye" with "Goodbye! Don’t hesitate to return if you have more questions."
* "what can you do" with "I can assist you with academic advising, research topics, and provide study tips. How can I help you?"
* "help" with "Absolutely! What specific academic challenges are you facing?"

If any other question or statement is entered the bot will respond with "I'm sorry, I don't have an answer for that right now."

## Metrics Tracking
Metrics tracking is essential for evaluating the chatbot’s performance and identifying areas for improvement.

### Installation
Users will install a dedicated metrics tracking tool (e.g., Prometheus or a custom-built module) integrated into the chatbot system. A step-by-step guide will walk through the setup, explaining how to connect the chatbot to the metrics dashboard. The user experience is focused on making sure the installation is seamless and requires minimal technical effort, particularly for non-developers.

### Configuration
Configuration involves setting up the metrics that need to be tracked—e.g., correct answers, incorrect answers, user engagement, etc. Users can choose which metrics to enable via a UI panel, allowing non-technical administrators to configure without touching the code. The experience is designed to be intuitive, allowing users to adjust thresholds and customize the analytics according to their preferences.

### Implementation
This section will detail how the metrics are integrated into the chatbot at a code level, with hooks into specific actions like responses and user interactions. For developers, this section provides example code snippets, showing how to inject the tracking feature into the Python codebase, focusing on Streamlit and LangChain integration. The user experience here focuses on understanding how these features influence the backend, helping technical team members contribute to this feature.

### Usage
This section explains how users can access and interpret the metrics. It walks through the dashboard UI, showing where metrics such as response time and accuracy are displayed. For an administrator, the experience involves monitoring real-time chatbot performance and generating periodic reports. The experience emphasizes simplicity in accessing and understanding the data, with insights like “Most Common Queries” visualized through charts.

### Troubleshooting
Common user problems such as metrics not recording correctly or dashboard visualization issues are covered. For example, users may encounter situations where engagement data is missing—troubleshooting steps include checking server logs, verifying installation of tracking modules, and ensuring network connectivity. The focus is on guiding users to resolve issues quickly and effectively, ensuring minimal disruption to chatbot performance.

## Conversation History
The chatbot’s ability to maintain a conversation history enhances user engagement by providing context and continuity during sessions.

### Installation
The conversation history module is set up as part of the chatbot’s backend, using a database (e.g., MongoDB or Firebase) to store user interactions. For non-technical users, a pre-built script will simplify the installation, offering minimal setup steps. The user experience is tailored to allow an easy setup without requiring deep technical knowledge.

### Configuration
Users can configure the length of stored history and set limits for data retention to ensure privacy. This section will guide users through setting up conversation history rules (e.g., keeping history for 30 days or until the user logs out). The experience focuses on providing flexibility, letting administrators adjust retention settings through a simple UI.

### Implementation
For developers, this section explains how conversation logs are stored and accessed at a technical level, showing code examples for integrating logs with database systems. The goal is to help developers build, expand, and troubleshoot the history feature as needed, focusing on Streamlit integration and log management. The user experience here is more technical but emphasizes understanding how changes impact the chatbot’s flow.

### Usage
This section is designed for users to learn how to view their conversation history during and after a session. For instance, they can scroll through previous queries without losing their place in the conversation. Additionally, this section provides guidance on exporting history logs for further analysis, particularly for academic and research purposes. The experience is smooth, with features that allow users to seamlessly switch between current and past interactions.

### Troubleshooting
Common issues like missing history logs or incorrect session storage are addressed here. For example, if a user’s previous conversation is not displaying correctly, the guide walks them through verifying database connections, checking for network disruptions, and ensuring proper configuration. The focus is on quick fixes that allow users to regain access to their conversation history without requiring deep technical support.

## Rating System
The rating system allows users to provide feedback on the chatbot’s responses, improving overall accuracy and user satisfaction.

### Installation
Installation of the rating system involves embedding UI components (e.g., thumbs-up/thumbs-down icons) into the chatbot interface. The guide will walk the user through adding this to their Python/Streamlit interface, offering a streamlined script for non-technical users. The experience is centered on simplicity—ensuring that users can install the system without needing to write complex code.

### Configuration
Users can configure how the ratings are recorded and processed, such as linking to metrics tracking for deeper insights. For non-technical users, this section explains how to adjust feedback thresholds via the chatbot’s settings page. The experience ensures flexibility, letting users customize how feedback impacts chatbot behavior or accuracy reporting.

### Implementation
This section will provide developers with insight into how the rating system integrates into the chatbot logic, including hooks that update chatbot behavior based on ratings. Code snippets explain how to track and store ratings for later analysis, focusing on integration with metrics tracking systems. The experience is geared towards developers but ensures clear explanations for how feedback loops work.

### Usage
Users will be guided on how to rate chatbot responses, with real-time feedback loops displayed in the interface (e.g., icons changing after clicking). Administrators will learn how to view and interpret rating data, and use it to adjust the chatbot’s training. The user experience ensures that feedback collection is intuitive and non-intrusive to the conversation flow.

### Troubleshooting
If users experience issues like ratings not being stored or incorrect data appearing in reports, this section will provide steps to resolve them. The guide includes troubleshooting server-side storage issues, UI glitches, and incorrect configuration settings. The focus is on helping users and administrators quickly resolve feedback-related issues, ensuring minimal disruption to user interactions.

# Non-Functional Requirements

### Performance
- The chatbot must respond to user queries within 2-3 seconds.
- The system must efficiently handle up to 150 concurrent users, ensuring no degradation in performance during peak academic periods.

### Security
- Implement a **DoS protection policy**: If a user asks more than 10 questions per minute, display an error message: “You’ve reached the limit of 10 questions per minute because the server has limited resources. Please try again in 3 minutes.”
- Use **Burp Suite Community Edition (BSCE)** to identify and fix any web application vulnerabilities, and generate a report.
- Conduct security tests using **Zed Attack Proxy (ZAP)** to identify and fix vulnerabilities, and generate a report.
- Use **Docker Scout** to scan Docker images for vulnerabilities, fix any issues, and provide a report.
- Adhere to **OWASP** guidelines to prevent common vulnerabilities like SQL Injection and Cross-Site Scripting (XSS).
- Encrypt user data (such as student records and academic information) both at rest and in transit.

### Usability
- The chatbot interface must be intuitive and user-friendly, requiring no prior training for students or faculty to use it.
- It should provide clear and concise prompts or suggestions to guide users through common academic queries, such as checking class schedules or requirements.
- **Multi-Platform Support:** The chatbot must work seamlessly across various devices, including desktops, smartphones, and tablets, ensuring a consistent user experience across platforms.
- **Error Handling:** If the chatbot encounters an issue or cannot process a request, it should provide helpful suggestions or rephrase instructions to the user instead of simply showing an error.

### Reliability and Availability
- Ensure 99.9% availability during critical academic periods like course registration and advising sessions.
- Implement a backup and recovery process to minimize downtime in case of system failures or maintenance.
- Enable auto-scaling to accommodate peak traffic during registration and exam periods.

### Maintainability
- Ensure the codebase is well-documented with **Python docstrings** and in-line comments to facilitate future development.
- Regularly apply software patches, security updates, and dependency checks to keep the chatbot secure and up-to-date.
- Use continuous integration and automated testing to prevent the introduction of bugs or vulnerabilities during updates.
