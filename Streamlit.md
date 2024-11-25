1. [Installation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team2/wiki/Streamlit#installation)
2. [Configuration](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team2/wiki/Streamlit#configuration)
3. [Implementation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team2/wiki/Streamlit#implementation)
4. [Usage](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team2/wiki/Streamlit#usage)
5. [Troubleshooting](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team2/wiki/Streamlit#troubleshooting)

---

## **1. Installation**
### **Check if Docker is installed**
   - use this command in the terminal to check if docker exist and what version it is:
   ``` 
   docker --version
   ```
   - it should look something like this:

![image](https://github.com/user-attachments/assets/2f943dbf-7d13-41e6-a6fd-93c2795ab1e2)

if Docker is not installed, go to [Docker websites](https://www.docker.com/) and follow the instructions to download and install Docker.


---

## **2. Configuration**

### **requirement.txt **
 this file is required to import libraries so that when the Docker container is built it has all necesary dependences
 here is an example:
 
![image](https://github.com/user-attachments/assets/f2666ec2-e85f-4fde-b269-cb9ae059851d)
 

### **Inside the Dockerfile**
1. ** use python **
   - get python so that it is installed in the docker container:
   ``` dockerfile
   FROM python:3.10-slim
   ```
2. **Add Python Packages and Requirements**:
   - Copy `requirements.txt` into the container:
   ```dockerfile
   COPY requirements.txt /app/requirements.txt
   ```
   - Install Python packages from `requirements.txt`:
   ```dockerfile
   RUN mamba install --yes --file /app/requirements.txt && \
       mamba clean --all -f -y
   ```

3. **Streamlit Server**:
   - Set environment variables to run on the server:
   ```dockerfile
   ENV STREAMLIT_SERVER_BASEURLPATH=/team2
   ENV STREAMLIT_SERVER_PORT=5002
   ```

4. **Run Streamlit Application**:
   - Add this code to the `CMD` of the Dockerfile to ensure that  streamlit can run:
   ```dockerfile
   CMD ["streamlit", "run", "app.py", "--server.port=5002"]
   ```
   - Once it is running, you can access the application at:
     - `http://localhost:82/team2`
     - `http://127.0.0.1:5002/`
     - `http://localhost:5002/`
### ** Build and Run Docker **
   1. build container
   ```
   docker build -t team2_app .
   ```
   2. Run the containers
   ```
   docker run -d -p 5002:5002 -p 6002:6002 -e API_KEY=MISTRAL_API_KEY  team2_app
   ```
   3. Access the stream lit server
   Development : App - http://localhost:5002/team2/ Production : App - https://sec.cse.csusb.edu/team2/ 
### **CSS**

To include the CSS file for styling the website, add the following code in `app.py`:

```python
with open("assets/style.css") as f:
    st.markdown(f'<style>{f.read()}</style>', unsafe_allow_html=True)
```
This is where we placed the styling in order to stay organized

![image](https://github.com/user-attachments/assets/030ba6ca-bc1d-4e19-98b1-0ac85bccc3c5)

---


## **3. Implementation**

1. **Import**:
   To import Streamlit into `app.py`, use:
   ```python
   import Streamlit as st
   import time
   ```
   This gives access to Streamlit's library and enables time manipulation.

2. **Widgets**:
   - **Session States**: Allows persistent variable storage across reruns, used for tracking conversations between the AI and the user.
     ```python
     user_input = st.session_state['user_input']
     ```
     ![image](https://github.com/user-attachments/assets/a356b04e-3b42-4d5b-b761-a9e878ef504b)

   - **Markdown**: another way to display text
     ```python
     st.markdown(body, unsafe_allow_html=False)
     ```
 
  - **st.feednback **: We used to get feedback from the chatbot response, handle feedback is the function linked to the action
  ```python
  st.feedback(
     "thumbs",
      key=f"feedback_{index}", 
      on_change=handle_feedback,
      args=(index,)
      )
   ```
   
   ![image](https://github.com/user-attachments/assets/3c791387-ac33-4d3e-82c1-2abcf3ff9b25)


   - **Text Input**: For user input, use:
     ```python
     user_input = st.text_input("Your message:")
     ```
   - ![image](https://github.com/user-attachments/assets/1ddf9ad3-6ca9-4f29-b5e2-7f9d5937153b)

   - **Sidebar**: Create a sidebar for additional information that can be opened an closed. We used it to store the metric data for the chat bot.
     ```python
     st.sidebar.title("Metric Summary")
     st.sidebar.expander("Expand for more info")
     ```
    - **matrix**:
     ```python
     from sklearn.metrics import confusion_matrix, accuracy_score, precision_score, recall_score
     ```
![image](https://github.com/user-attachments/assets/c7417878-09ed-4b61-b6c6-62cca29a2147)

    - **Set Page Config**: Set a custom tab title of the users choice and by default the tab title is "app".
     ```python
     st.set_page_config(page_title="Academic Chatbot - Team2")
     ```
     ![image](https://github.com/user-attachments/assets/b16e6013-e625-4ea7-869e-da2b21a7d224)


---

## **4. Usage**

### **Running the Application**:
- Start the application using the commands specified in the readme.txt. Access the app through your web browser using the provided URLs. If you see this message then the server is running and streamlet is working.
```python
docker run -d -p 5002:5002 -p 6002:6002 -e API_KEY=MISTRAL_API_KEY  team2_app
```
![image](https://github.com/user-attachments/assets/371b078c-8a41-4158-a228-badc8b8eda16)

### **Interacting with the Chatbot**:
- Users can input their questions, receive responses, and navigate through various features of the application.


---

## **5. Troubleshooting**

### **Common Issues**:

1. **Docker Not Running**:  
   Ensure that Docker Desktop is open and running.

2. **Streamlit Errors**:  
   Check for errors in the terminal and on the stream lit port, when running the app. Look for missing dependencies, incorrect configurations in the `requirements.txt`, and errors in app.py.
   
   
   ![image](https://github.com/user-attachments/assets/327083ab-b39b-4406-8461-c07364c6a445)


3. **Access Issues**:  
   If you cannot access the application, verify the ports specified in the Dockerfile and ensure there are no conflicts with other applications.
   
   ![image](https://github.com/user-attachments/assets/4fa01a00-6bed-4bbd-b867-b1a1e71d3f9e)

   ![image](https://github.com/user-attachments/assets/b41544a0-f5c6-462a-89be-b27827a798a3)

4. **Debug Docker**
use the command below to get the lock of the docker to troubleshoot. It will give you detailed information about the application.
```terminal
docker logs <container-id>
```