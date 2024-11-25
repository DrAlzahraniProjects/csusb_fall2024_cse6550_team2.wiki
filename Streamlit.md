
---
# Streamlit 

This guide provides a detailed walkthrough for containerizing a Streamlit-based chatbot application using Docker. The chatbot, powered by an LLM (Large Language Model), assists users in interacting with a software engineering textbook. Containerizing ensures consistency, portability, and ease of deployment across various environments.

---

## **Table of Contents**
1. [Installation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team2/wiki/Streamlit#installation)
2. [Configuration](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team2/wiki/Streamlit#configuration)
3. [Implementation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team2/wiki/Streamlit#implementation)
4. [Usage](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team2/wiki/Streamlit#usage)
5. [Troubleshooting](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team2/wiki/Streamlit#troubleshooting)

---

## **1. Installation**

### Overview
To containerize the Streamlit application, start by ensuring the development environment is properly configured, with Docker as the foundational tool.

### **Step 1: Verify Docker Installation**
1. Open a terminal and check if Docker is installed:
   ```bash
   docker --version
   ```
   - If installed, the terminal will display the Docker version.
   - **Figure 1**: Docker version confirmation  
     ![Figure 1](https://github.com/user-attachments/assets/2f943dbf-7d13-41e6-a6fd-93c2795ab1e2)

2. If Docker isn’t installed, download and install it from [[Docker Desktop](https://www.docker.com/)](https://www.docker.com/).

3. Verify the installation by running a test command:
   ```bash
   docker run hello-world
   ```
   - This command pulls and runs a test container to confirm Docker is functional.
   - **Figure 2**: Docker "hello-world" test output  
     ![Figure 2](https://github.com/user-attachments/assets/c7417878-09ed-4b61-b6c6-62cca29a2147)

---

## **2. Configuration**

### Overview
This section covers creating and organizing necessary files for a successful Dockerized Streamlit application, such as the `requirements.txt` file and custom styling.

### **Step 1: Create `requirements.txt`**
1. The `requirements.txt` file lists all Python dependencies required for your application. It ensures consistent installation of libraries across environments.
   - **Figure 3**: Example `requirements.txt`  
     ![Figure 3](https://github.com/user-attachments/assets/f2666ec2-e85f-4fde-b269-cb9ae059851d)

### **Step 2: Add Custom CSS**
1. Purpose of Custom CSS:
Including custom CSS allows you to enhance the user interface, improving usability and providing a visually appealing experience for your Streamlit application. This can be particularly useful for aligning the chatbot's style with the overall theme of your project.

2. Instructions:

- Place the CSS file in the assets folder to maintain an organized structure.
- Add the following code snippet in your app.py to load the CSS:
     ```python
     with open("assets/style.css") as f:
         st.markdown(f'<style>{f.read()}</style>', unsafe_allow_html=True)
     ```
3. Example: If the custom CSS includes styling for headers and buttons, you might see the following in your style.css file:
```css
h1 {
    color: #4CAF50;
    text-align: center;
}
button {
    background-color: #4CAF50;
    color: white;
}
```
4. **Figure 4**: Organized file structure with CSS  
     ![Figure 4](https://github.com/user-attachments/assets/030ba6ca-bc1d-4e19-98b1-0ac85bccc3c5)

---

## **3. Implementation**

### Overview
Integrate Streamlit widgets and essential functionalities to build an interactive chatbot interface.

### **Step 1: Add Widgets**
#### Widget 1: Session State
Persistent variables across reruns.
```python
user_input = st.session_state['user_input']
```
- **Figure 5**: Session state example  
  ![Figure 5](https://github.com/user-attachments/assets/a356b04e-3b42-4d5b-b761-a9e878ef504b)

#### Widget 2: User Input
Creates a text box for user input.
```python
# Handle user input in chat
if prompt := st.chat_input("Message Team2 academic chatbot"):
   process_input(prompt)
```
- **Figure 6**: Input usage example  
  ![Figure 6](https://github.com/user-attachments/assets/1ddf9ad3-6ca9-4f29-b5e2-7f9d5937153b)

#### Widget 3: Markdown
Display formatted text using Markdown syntax.
```python
st.markdown(body, unsafe_allow_html=False)
```

#### Widget 4: Feedback Widget
Collect user feedback interactively.
```python
st.feedback("thumbs", key=f"feedback_{index}", on_change=handle_feedback, args=(index,))
```
- **Figure 7**: Feedback widget example  
  ![Figure 7](https://github.com/user-attachments/assets/3c791387-ac33-4d3e-82c1-2abcf3ff9b25)

#### Widget 5: Page Configuration
Set a custom title for the app's browser tab.
```python
st.set_page_config(page_title="Academic Chatbot - Team2")
```
- **Figure 8**: Page configuration example  
  ![Figure 8](https://github.com/user-attachments/assets/b16e6013-e625-4ea7-869e-da2b21a7d224)

---

## **4. Usage**

### **Step 1: Run the Application**
Start the application with the following Docker command:
```bash
docker run -d -p 5002:5002 -p 6002:6002 -e API_KEY=MISTRAL_API_KEY team2_app
```
- API_KEY=MISTRAL_API_KEY:
Replace MISTRAL_API_KEY with your actual API key, provided by the team or organization.
Example command after substitution:
- Port Numbers:
   - Ensure the ports 5002 and 6002 are open and available on your system to avoid conflicts with other applications.
- If successful, the application will be accessible through the browser at the provided URL.
- **Figure 9**: Running application example  
  ![Figure 9](https://github.com/user-attachments/assets/371b078c-8a41-4158-a228-badc8b8eda16)

---

## **5. Troubleshooting**

### Common Issues and Solutions

#### Issue 1: Docker Not Running
- Ensure Docker Desktop is active.

#### Issue 2: Streamlit Errors
- Check the terminal for:
  - Missing dependencies.
  - Errors in `requirements.txt` or `app.py`.
- **Figure 10**: Streamlit error example  
  ![Figure 10](https://github.com/user-attachments/assets/327083ab-b39b-4406-8461-c07364c6a445)

#### Issue 3: Access Issues
- Ensure port mappings in the Dockerfile match the ones in your Docker run command.
- **Figure 11**: Port configuration mismatch  
  ![Figure 11](https://github.com/user-attachments/assets/4fa01a00-6bed-4bbd-b867-b1a1e71d3f9e)

#### Issue 4: Debugging Docker
- View detailed logs for the Docker container:
  ```bash
  docker logs <container-id>
  ```

- **Figure 12**: Port Verification  
  ![Figure 12](https://github.com/user-attachments/assets/b41544a0-f5c6-462a-89be-b27827a798a3)

---

## **Conclusion**
By following this guide, you have successfully containerized a Streamlit chatbot application. You’ve learned how to:
1. Install dependencies.
2. Configure Docker for deployment.
3. Implement interactive features in Streamlit.
4. Troubleshoot common issues.

Containerization ensures consistency and portability, making your chatbot ready for both local testing and production deployment.

---

