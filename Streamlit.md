1. [Installation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team2/wiki/Streamlit#installation)
2. [Configuration](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team2/wiki/Streamlit#configuration)
3. [Implementation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team2/wiki/Streamlit#implementation)
4. [Usage](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team2/wiki/Streamlit#usage)
5. [Troubleshooting](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team2/wiki/Streamlit#troubleshooting)


---

## 1. Installation

### Check if Docker is Installed
Use this command in the terminal to check if Docker is installed and what version it is:
```bash
docker --version
```
The output should look something like this:

![image](https://github.com/user-attachments/assets/2f943dbf-7d13-41e6-a6fd-93c2795ab1e2)

If Docker is not installed, visit the [[Docker website](https://www.docker.com/)](https://www.docker.com/) and follow the instructions to download and install Docker.

---

## 2. Configuration

### `requirements.txt`
This file is required to import libraries so that when the Docker container is built, it includes all necessary dependencies.  
Here is an example:

![image](https://github.com/user-attachments/assets/f2666ec2-e85f-4fde-b269-cb9ae059851d)

### Inside the Dockerfile
1. **Use Python**:  
   Install Python in the Docker container:
   ```dockerfile
   FROM python:3.10-slim
   ```

2. **Add Python Packages and Requirements**:  
   Copy `requirements.txt` into the container and install the dependencies:
   ```dockerfile
   COPY requirements.txt /app/requirements.txt
   RUN mamba install --yes --file /app/requirements.txt && \
       mamba clean --all -f -y
   ```

3. **Streamlit Server**:  
   Set environment variables to configure the Streamlit server:
   ```dockerfile
   ENV STREAMLIT_SERVER_BASEURLPATH=/team2
   ENV STREAMLIT_SERVER_PORT=5002
   ```

4. **Run Streamlit Application**:  
   Add the following to the `CMD` section to run the application:
   ```dockerfile
   CMD ["streamlit", "run", "app.py", "--server.port=5002"]
   ```
   Access the application at:
   - `http://localhost:82/team2`
   - `http://127.0.0.1:5002/`
   - `http://localhost:5002/`

### Build and Run Docker
1. **Build the Docker Container**:
   ```bash
   docker build -t team2_app .
   ```

2. **Run the Docker Container**:
   ```bash
   docker run -d -p 5002:5002 -p 6002:6002 -e API_KEY=MISTRAL_API_KEY team2_app
   ```

3. **Access the Application**:  
   - Development: `http://localhost:5002/team2/`  
   - Production: `https://sec.cse.csusb.edu/team2/`

### CSS
To include the CSS file for styling, add the following code in `app.py`:
```python
with open("assets/style.css") as f:
    st.markdown(f'<style>{f.read()}</style>', unsafe_allow_html=True)
```
This helps keep the styling organized.

![image](https://github.com/user-attachments/assets/030ba6ca-bc1d-4e19-98b1-0ac85bccc3c5)

---

## 3. Implementation

1. **Import Modules**:  
   To import Streamlit into `app.py`, use:
   ```python
   import streamlit as st
   import time
   ```

2. **Widgets**:  
   - **Session States**:  
     Used for persistent variable storage across reruns.  
     ```python
     user_input = st.session_state['user_input']
     ```
     ![image](https://github.com/user-attachments/assets/a356b04e-3b42-4d5b-b761-a9e878ef504b)

   - **Markdown**:  
     Another way to display text:
     ```python
     st.markdown(body, unsafe_allow_html=False)
     ```

   - **Feedback Widget**:  
     Used to collect feedback from chatbot responses:
     ```python
     st.feedback(
         "thumbs",
         key=f"feedback_{index}",
         on_change=handle_feedback,
         args=(index,)
     )
     ```
     ![image](https://github.com/user-attachments/assets/3c791387-ac33-4d3e-82c1-2abcf3ff9b25)

   - **Text Input**:  
     For user input:
     ```python
     user_input = st.text_input("Your message:")
     ```
     ![image](https://github.com/user-attachments/assets/1ddf9ad3-6ca9-4f29-b5e2-7f9d5937153b)

   - **Sidebar**:  
     Create a sidebar for additional information:
     ```python
     st.sidebar.title("Metric Summary")
     st.sidebar.expander("Expand for more info")
     ```

   - **Metrics**:  
     Import metrics for evaluations:
     ```python
     from sklearn.metrics import confusion_matrix, accuracy_score, precision_score, recall_score
     ```
     ![image](https://github.com/user-attachments/assets/c7417878-09ed-4b61-b6c6-62cca29a2147)

   - **Page Configuration**:  
     Set a custom tab title:
     ```python
     st.set_page_config(page_title="Academic Chatbot - Team2")
     ```
     ![image](https://github.com/user-attachments/assets/b16e6013-e625-4ea7-869e-da2b21a7d224)

---

## 4. Usage

### Running the Application
Start the application using the Docker command:
```bash
docker run -d -p 5002:5002 -p 6002:6002 -e API_KEY=MISTRAL_API_KEY team2_app
```
If successful, access the app through your browser using the provided URLs:

![image](https://github.com/user-attachments/assets/371b078c-8a41-4158-a228-badc8b8eda16)

### Interacting with the Chatbot
Users can input questions, receive responses, and navigate the features of the application.

---

## 5. Troubleshooting

### Common Issues

1. **Docker Not Running**:  
   Ensure Docker Desktop is open and running.

2. **Streamlit Errors**:  
   Check the terminal for missing dependencies, incorrect configurations in `requirements.txt`, or errors in `app.py`.

   ![image](https://github.com/user-attachments/assets/327083ab-b39b-4406-8461-c07364c6a445)

3. **Access Issues**:  
   Verify the ports specified in the Dockerfile and ensure no conflicts with other applications.

   ![image](https://github.com/user-attachments/assets/4fa01a00-6bed-4bbd-b867-b1a1e71d3f9e)

4. **Debug Docker**:  
   Use the following command to troubleshoot the Docker container:
   ```bash
   docker logs <container-id>
   ```

--- 

This structure is clean and consistent for a GitHub wiki page.