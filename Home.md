# **Welcome to the Academic Chatbot Advisor Project Wiki**  

This repository, **csusb_fall2024_cse6550_team2**, is dedicated to the development of an **Academic Chatbot Advisor** for students at **California State University, San Bernardino (CSUSB)**. This project leverages modern technologies, including **Natural Language Processing (NLP)** and **Artificial Intelligence (AI)**, to build a virtual assistant that helps students navigate their academic journey efficiently.

1. [Background](#background)<br/>
2. [Objectives](#objectives)<br/>
3. [Scope](#scope)<br/>
4. [Project Overview](#project-overview)<br/>
5. [Key Features](#key-features)<br/>
6. [Technologies Used](#technologies-used)<br/>
7. [Development Phases](#development-phases)<br/>
8. [Contributing](#contributing)<br/>
9. [Useful Links](#useful-links)<br/>
10. [Setup](#setup))<br/>


---

##  **Background**
The **Academic Chatbot Advisor** project is being developed as part of the team’s collaborative work in the repository [csusb_fall2024_cse6550_team2]. The primary purpose of this chatbot is to serve as a virtual academic advisor for students at California State University, San Bernardino (CSUSB). It leverages Natural Language Processing (NLP) and machine learning to provide real-time academic assistance to students, helping them navigate their academic journey with ease and precision.

University students often face challenges related to course selection, program requirements, and general academic planning. Traditional academic advising, while useful, can be time-consuming, especially during peak periods like course registration or before graduation. The Academic Chatbot Advisor aims to bridge this gap by offering immediate, reliable responses to common student inquiries.

---
## **Objectives**
The primary objective of the Academic Chatbot Advisor project is to build a conversational AI system that assists students with personalized academic guidance. The key goals include:

1. **Instant Academic Advice**: Providing students with real-time, 24/7 access to information on course requirements, scheduling, graduation requirements, and general academic policies.
   
2. **Personalized Assistance**: The chatbot should be able to pull from student-specific academic records and offer tailored advice on what courses to take based on the student’s academic progress and goals.

3. **Automation of Common Queries**: Reducing the manual workload on academic advisors by answering frequently asked questions (FAQs) automatically.

4. **Integration with University Systems**: The chatbot will integrate with the university’s academic databases, allowing it to pull information on courses, grades, and student profiles to generate accurate responses.

5. **Enhanced User Experience**: Offering a user-friendly interface accessible from both web and mobile platforms.


---

## **Scope**
The scope of the Academic Chatbot Advisor project includes the development, testing, and deployment of a functional AI chatbot capable of handling student academic queries. Specifically, the project will cover:

- **Chatbot Capabilities**: The chatbot will answer questions regarding course selection, academic planning, graduation requirements, and more.
- **NLP and AI Implementation**: The chatbot will use NLP to understand and process user input in a conversational style, simulating a real academic advisor.
- **Database Integration**: The chatbot will access academic databases and student records securely to provide personalized guidance based on the user’s academic history and standing.
- **User Interface (UI)**: The chatbot will have a web-based interface that allows students to interact through a user-friendly chat window, with plans for possible integration into the university’s mobile app in future updates.
- **User Authentication**: Students will log in using their university credentials (e.g., Single Sign-On), ensuring secure access to personalized data.
- **Feedback Mechanism**: A rating system (e.g., thumbs up/down) will be implemented for students to provide feedback on the quality of the advice received, allowing for continuous improvement of the system.

The project will evolve over multiple phases, starting with a basic chatbot capable of handling FAQs and progressing towards a fully integrated academic advisory system. Future enhancements may include predictive analytics for course planning and personalized academic suggestions based on long-term career goals.

---

## Project Overview

The Academic Chatbot Advisor is an AI-driven system designed to assist students by answering questions related to:
- Course selection and prerequisites
- Academic planning and scheduling
- Graduation requirements
- General university policies and FAQs

The chatbot provides **24/7 academic assistance**, helping students make informed decisions about their academic progress.

---

## Key Features
- **Natural Language Processing (NLP)**: Enables the chatbot to understand and respond to student queries in a conversational manner.
- **Personalized Assistance**: Tailored recommendations based on student academic records and history.
- **GPA Calculation**: Provides real-time GPA calculations based on student grades.
- **Integration with University Systems**: Securely accesses academic databases to offer personalized advice.

---

## **Technologies Used**
- **Backend**: Python
- **NLP Frameworks**: NLTK, Spacy
- **Frontend**: HTML, CSS, JavaScript
- **Database**: SQL/NoSQL for student data management
- **Deployment**: Docker, Cloud services for scalability

---

## **Development Phases**
1. **Phase 1**: Basic chatbot implementation for handling FAQs.
2. **Phase 2**: Integration with student databases for personalized academic advice.
3. **Phase 3**: Advanced NLP features for complex academic queries and suggestions.

---

## **Contributing**
We welcome contributions from all team members. Please refer to the [Contribution Guidelines](#) to learn more about how to participate in this project.

- **Step 1**: Clone the repository.
- **Step 2**: Create your own branch.
- **Step 3**: Submit a pull request after testing your code.

---

## **Useful Links**
- [Project Repository](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team2)
- [Project Discussions](#)
- [Documentation](#)
- [Introduction](introduction)
- [10 Github features](10-Github-features)
- [Architecture diagrams](Architecture-diagrams)
- [BSCE](BSCE)
- [DoS](DoS)
- [Jupyter](Jupyter)
- [Mamba](Mamba)
- [System design-low fidelity](System-design--low‐fidelity)
- [Scout](Scout)


---


## Setup

To set up the **CSE Academic Advisor Chatbot** on your local machine, follow the steps below:

### Step 1: Clone the Repository

First, clone the GitHub repository to your local machine using the command below:

```
git clone https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team2.git
```

### Step 2: Navigate to the Project Directory

Once the repository is cloned, navigate to the project directory:

```
cd csusb_fall2024_cse6550_team2
```

### Step 3: Update the Local Repository

Ensure your local repository is up-to-date by running:

```
git pull origin main
```

### Step 4: Build the Docker Image

Make sure Docker is installed and running on your machine. Build the Docker image using the following command:

```
docker build -t team2-app .
```

### Step 5: Run the Docker Container

**Windows** - Make sure Docker Desktop application is open in your local machine

Run the Docker container to start the application. Use the command below:

```
docker run -p 80:80 -p 5002:5002 -p 6002:6002 team2-app
```

You can access the application at:
http://localhost/team2 or http://127.0.0.1:5002/ or http://localhost:5002/







For further details on the project goals, architecture, or technical stack, feel free to explore the other wiki pages or reach out through the [discussion board](#).




